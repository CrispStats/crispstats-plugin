# Browser code for CrispStats events

The script tag adds the function `crispstats` to `window`. Add the two files below only when the project needs them.

## Types, for a TypeScript project

Save this as `crispstats.d.ts` where the project's TypeScript settings include it.

```ts
// Types for window.crispstats, the global the tracking script adds.
interface CrispStatsGlobal {
  /** A custom event: crispstats("signup", { plan: "pro" }). */
  (name: string, props?: Record<string, unknown> | null): void;
  /** Ties this visitor to your own user id, for this page only. */
  identify(userId: string, traits?: Record<string, unknown> | null): void;
  /** Revenue in minor units (cents) with an ISO 4217 currency: revenue(4900, "USD"). */
  revenue(amount: number, currency: string, props?: Record<string, unknown> | null): void;
  /** Counts a pageview: the current URL, or the one given. */
  pageview(url?: string): void;
  /** The anonymous visitor id for this browser today, for payment metadata. */
  id(): Promise<string | undefined>;
  /** The script version; undefined on the queue stub. */
  v?: string;
}

interface Window {
  crispstats?: CrispStatsGlobal;
}
```

## A queue, for calls that run before the script has loaded

The script loads after the page. A call that runs earlier, such as one on the page people reach after signing up, needs a queue. The script replays the queued calls in order.

```ts
// Queues crispstats() calls made before the script loads. The script replays them in order.
if (typeof window != "undefined") {
  const host = window as unknown as { crispstats?: unknown };
  if (typeof host.crispstats != "function") {
    const q: (unknown[] & { m?: string })[] = [];
    const queue = (m?: string) => (...args: unknown[]): void => {
      q.push(Object.assign(args, { m }));
    };
    host.crispstats = Object.assign(queue(), {
      q,
      identify: queue("identify"),
      revenue: queue("revenue"),
      pageview: queue("pageview"),
    });
  }
}
```

Where it goes. If the file exists already, for example for error tracking, add the queue at its top and keep the rest:

| Framework | Place |
| --- | --- |
| Next.js | `instrumentation-client.ts` at the project root, or in `src/` if the project uses it |
| React with Vite | A file imported on the first line of `src/main.tsx` |
| Nuxt | A client plugin, `plugins/crispstats.client.ts`, inside `defineNuxtPlugin` |
| SvelteKit | `src/hooks.client.ts` |

The function `id` is not in the queue, because it returns a value. Read it in a click handler, with `await window.crispstats?.["id"]?.()`.
