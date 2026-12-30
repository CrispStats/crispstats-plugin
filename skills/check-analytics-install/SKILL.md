---
name: check-analytics-install
description: Find out why CrispStats shows no visits, too few or doubled visits, missing events or revenue without a source, and fix it. Use when tracking needs checking after an install or a deploy, or when the numbers look wrong.
---

# Check a CrispStats install

Find the cause before you change anything. Say what you checked, propose the fix, and make it only after the user agrees. What the user says comes before these steps.

1. Call `check_installation` for the site. Start with its `problems`; each one has a `fix`. It looks at the last 60 minutes unless you pass `minutes`.
2. Match what the user sees:

| What the user sees | Check | Usual fix |
| --- | --- | --- |
| No visits ever | Is the tag in the HTML of the live page? Is `data-site` the `siteKey` from `get_install_guide`? | Deploy, or correct the key |
| No visits, tag present | Is the live host in `data-domains`? Is `type="module"` on the tag? Did the user exclude their own browser or address in the site's settings? Does a Content-Security-Policy block it? | Add the host to the tag and to the site's hostnames; use a classic script; test from another browser or network; allow the script's origin in `script-src` and `connect-src` |
| Only localhost or a preview was opened | Both are left out on purpose | Open the live domain in a normal browser |
| Visits stopped | A tool answers that the workspace is paused, `list_workspaces` shows `paused: true`, or `get_site` shows a paused site | Code cannot fix this. An owner of the workspace can see the reason in the CrispStats dashboard |
| Every visitor looks the same | `visitorAddressForwarded` is false in the `proxy` part of the answer | Set `x-forwarded-for` to the visitor's address in the proxy |
| Every visit counts twice | The script tag and the package `@crispstats/tracker` are both in the project | Keep one |
| Page changes are missing | `data-manual` without calls to `crispstats.pageview()`, or an app that routes with `/#/` addresses | Remove `data-manual` or add the calls; add `data-hash` for `/#/` addresses only |
| An event is missing | Is it in `list_events`? Does the call run before the script has loaded, or on a path in `data-exclude`? Is its name over 120 characters? | Call it after the action has succeeded; for early calls, add the queue from the track-conversion-events skill |
| Revenue without a source | `list_payments` shows "Unknown" as the source | Use the set-up-revenue-attribution skill |

3. To see the reason for each event, add `data-debug` to the tag and read the browser console, for example "crispstats: pageview not sent (domain not allowed)". The reason "debug mode" means that nothing blocks it. The attribute stops all counting: ask before it goes live, and remove it after.
4. The collector answers 202 to every event, also to one it drops. Trust `check_installation` and `get_realtime` instead.
5. Some ad blockers stop scripts from another domain. The proxy from `get_install_guide` helps. Two tools never count exactly alike.
6. To change the site's settings, call `update_site` without `confirm`, show the preview, and repeat it with `confirm: true` and an `idempotencyKey` only after a yes. If the connection may only read, ask the user to connect again and choose Read and write.
7. Fix one cause, let the user deploy, then run `check_installation` again. If the cause is still unknown, list what is ruled out.
