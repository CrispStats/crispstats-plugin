---
name: track-conversion-events
description: Track signups, orders, form sends and other key actions as CrispStats events and goals, from the browser or from a server. Use when the user wants conversion tracking, custom events, a goal or a funnel in a project that uses CrispStats.
---

# Track conversion events with CrispStats

What the user says comes before these steps.

1. Check that the CrispStats script is in the project. If not, use the add-website-analytics skill first.
2. Read the code and propose one to five actions that matter, such as a finished signup, a started checkout or a sent contact form. Give each a name and the file it belongs in. Let the user choose.
3. Name each event in lower case and never change the name. Put what varies in properties: `signup` with `{ plan: "pro" }`. Limits: 120 characters for a name, 60 for a property key, 40 properties, flat values only. Never send names, e-mail addresses or what someone typed into a form.
4. Send it where the action has succeeded, not where a button is pressed:
   - In the browser: `window.crispstats?.("signup", { plan })`.
   - A plain link or button: `data-cs-event="demo cta"` and `data-cs-prop-place="hero"` on the element. This counts the click itself.
   - On the server, for webhooks and jobs: read [how to send an event from a server](references/server-events.md).
   Count each action in one place only, browser or server.
5. A call that runs before the script has loaded is lost, for example on the page people land on after signing up. [The browser code](references/browser-code.md) has a small queue for that, and the TypeScript types.
6. Do not send a payment as an event when a payment provider is or will be connected. Use the set-up-revenue-attribution skill.
7. `window.crispstats?.identify(userId)`, with the project's own user id, ties visits to an account. Add it only if the user wants it, and say that the data then becomes personal data under GDPR.
8. Show an event as a conversion with `create_goal`, and a sequence of steps with `create_funnel`. The match for an event is `{ "kind": "event", "event": "signup" }`, for a page `{ "kind": "page", "pathPattern": "/welcome" }`. Look at `list_goals` or `list_funnels` first: names are unique on a site. Call without `confirm`, show the preview, and create it after the user agrees. If the connection may only read, ask the user to connect again and choose Read and write.
9. Verify. Locally, with `data-debug` on the tag, the console names each event it would send. After the deploy, ask the user to do the action once on the live site, then call `list_events`.
