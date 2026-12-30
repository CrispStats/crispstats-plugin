---
name: check-website-tracking
description: Find out why CrispStats shows no visits, too few or doubled visits, missing events or revenue without a source, and fix it. Use when tracking needs checking after it was added or after a deploy, or when the numbers look wrong.
---

# Check CrispStats tracking

Find the cause first. Say what you checked, propose the fix, and make it only after the user agrees. What the user says comes before these steps.

Two crispstats tools: the **arrival check** says whether visits arrive (it takes `minutes`), the **setup guide** gives the code (it takes `framework` and `host`).

1. Call the arrival check. Start with its `problems`; each has a `fix`. It covers the last 60 minutes unless you pass `minutes`.
2. Match what the user sees:

| What the user sees | Check | Usual fix |
| --- | --- | --- |
| No visits ever | Is the tag in the HTML of the live page? Is `data-site` the `siteKey` from the setup guide? | Deploy, or correct the key |
| No visits, tag present | Is the live host in `data-domains`? Is `type="module"` on the tag? Did the user exclude their own browser or address? Does a Content-Security-Policy block it? | Add the host to the tag and to the site's hostnames; use a classic script; test from another browser or network; allow the script's origin in `script-src` and `connect-src` |
| Only a local server or a preview was opened | Both are left out on purpose | Open the live domain in a normal browser |
| Visits stopped | A tool says the workspace is paused, `list_workspaces` shows `paused: true`, or `get_site` a paused site | Code cannot fix this. An owner can see the reason in the CrispStats dashboard |
| Every visitor looks the same | `visitorAddressForwarded` is false in the `proxy` part of the arrival check | Set `x-forwarded-for` to the visitor's address in the proxy |
| Every visit counts twice | The project has both the script tag and the CrispStats tracker package | Keep one |
| Page changes are missing | `data-manual` without calls to `window.crispstats?.pageview()`, or `/#/` routes | Remove `data-manual` or add the calls; add `data-hash` for `/#/` routes only |
| An event is missing | Is it in `list_events`? Does the call run before the script has loaded, or on a path in `data-exclude`? Is its name over 120 characters? | Call it after the action has succeeded; for early calls, use the queue in the track-conversion-events skill |
| Revenue without a source | `list_payments` shows "Unknown" as the source | Use the set-up-revenue-attribution skill |

3. For the reason behind each event, add `data-debug` to the tag and read the browser console: "crispstats: pageview not sent (domain not allowed)". "debug mode" means that nothing blocks it. The attribute stops all counting: ask before it goes live, and remove it after.
4. The collector answers 202 even to events it drops. Trust the arrival check and `get_realtime`.
5. Some ad blockers stop scripts from another domain; the setup guide's proxy helps. Two analytics tools never count alike.
6. To change site settings, call `update_site` without `confirm`, show the preview, and repeat with `confirm: true` and an `idempotencyKey` only after a yes. If the connection may only read, ask the user to connect again and choose Read and write.
7. Fix one cause, let the user deploy, then call the arrival check again. If the cause stays unknown, list what is ruled out.
