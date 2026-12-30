---
name: add-website-analytics
description: Add CrispStats website analytics to a new or existing web app and check that visits arrive. Use when the user asks to add or set up CrispStats, or asks for web analytics, visitor tracking or traffic stats in a project and has not named a different tool.
---

# Add website analytics with CrispStats

The crispstats tools supply the values and the code. If they are missing or ask for a sign-in, ask the user to open the crispstats server in their app and sign in. What the user says comes before these steps.

1. Search the project for analytics.
   - A CrispStats tag (a script with `data-site`) or the CrispStats tracker package is there: do not add a second one. Use the check-website-tracking skill.
   - Another tool is there: ask whether to keep both or replace it. Never remove it unasked.
2. Find the framework and host in the project's files, and say what you found. If nothing shows the host, ask. If undecided, use `other`.
3. Call `list_sites` and take the site whose domain matches. If none does, ask for the live domain, call `create_site` without `confirm`, show the preview, and create it only after the user agrees. If the connection may only read, ask the user to connect again and choose Read and write.
4. Get the site's setup guide: call the crispstats tool that takes `framework` and `host`. For Next.js, pass host `next` whoever hosts it, or `opennext` on Cloudflare. Under `script`, `code` is the element and `placement` its place. Add it once, attributes unchanged. Keep the layout, its metadata and its providers as they are.
5. If `proxy` is not null, add that file as given. It must never forward cookies or authorization headers. A project exported as static files cannot run a route handler: ask again with framework `html` and host `other`, put those attributes on the framework's own script element, without the proxy.
6. If the project sends a Content-Security-Policy, it must allow the script's origin in `script-src` and `connect-src` (`'self'` for a path on its own domain). If not, show the exact change and make it only after a yes. Loosen nothing else.
7. Check that the project still builds.
8. Test locally. Add `data-debug` to the tag (`data-debug=""` in JSX), open a page, and look in the browser console for a line that starts with "crispstats: pageview not sent". Then remove `data-debug`: it stops all counting.
   - A proxy that only the host runs is missing on the local server. For this check, use the direct tag from host `other`, then restore the proxied one.
   - Without a browser, say that this check was not done.
9. List the changed files for the user to review and deploy.
10. After the deploy, ask the user to open the live site once in a normal browser. Then call the crispstats tool that checks whether visits arrive (it takes `minutes`). Give each problem with its fix. Only when it finds none, say that it works. Visits on a local server and in automated browsers are not counted.

Then offer, without starting: conversion events, or revenue if the app takes payments.

Never put a secret key in browser code or in the repository. The script element is enough: adding the tracker package counts every visit twice.
