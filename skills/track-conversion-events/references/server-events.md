# Send a CrispStats event from a server

Use this for actions no browser sees: a payment webhook, a renewal, a background job. It is one HTTP request; there is nothing to install.

## Before you write code

- The server needs a secret API key. The user creates it in CrispStats under API and MCP, API keys, with the permission "Goals and events: write", and stores it in the server's own secret settings. Never ask for the key, print it or write it into a file.
- Use the site's public key, the `siteKey` in the answer of `get_install_guide`.
- To join the event to a visit, read the visitor id in the browser when the user signs up or starts a checkout, send it to the server and store it with the record:

```js
const visitorId = await window.crispstats?.id?.();
```

It is undefined when the script is blocked, on localhost and with `data-debug`. The action must work without it.

## The request

```ts
// Server only. Never import this in browser code.
export async function sendCrispStatsEvent(event: {
  name: string;
  props?: Record<string, string | number | boolean | null>;
  visitorId?: string;
  userId?: string;
}): Promise<void> {
  try {
    const response = await fetch("https://in.crispstats.com/e", {
      method: "POST",
      headers: {
        authorization: `Bearer ${process.env.CRISPSTATS_API_KEY}`,
        "content-type": "application/json",
      },
      body: JSON.stringify({
        k: "THE_SITE_PUBLIC_KEY",
        t: "event",
        n: event.name,
        u: "",
        p: event.props,
        vid: event.visitorId,
        i: event.userId,
      }),
      signal: AbortSignal.timeout(5000),
    });
    if (response.status !== 202) console.warn("CrispStats rejected the event", response.status);
  } catch {
    // No answer within five seconds. The webhook or job goes on without it.
    console.warn("CrispStats could not be reached");
  }
}
```

| Field | Meaning |
| --- | --- |
| `k` | The site's public key |
| `t` | `event` |
| `n` | The event's name, up to 120 characters |
| `u` | The related page address, or an empty string |
| `p` | Flat properties |
| `vid` | The visitor id from the browser. While that visit is still open, the event joins it and takes its source. Later it is stored for the same visitor, with the source Direct |
| `i` | The user's own id, only if the project identifies users. Without `vid`, it groups the events of one user |

The function never throws, so a failed request cannot break the webhook or job that calls it. Send each action once: a webhook that is delivered twice must not send two events.

## The answer

| Status | Meaning |
| --- | --- |
| 202 | Accepted. A paused site also answers 202 and stores nothing |
| 400 | A field is wrong. The body names it |
| 401 | The key is unknown, expired or revoked |
| 403 | The key lacks the permission, or is not for this site |
| 429, 503 | Too many requests, or the key could not be checked just now. Try again later |

If every request answers 202 and no event appears in `list_events`, check that the authorization header is really sent. Without it the request is treated as a browser event and filtered out as a bot.
