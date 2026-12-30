---
name: install-website-analytics
description: Install CrispStats website analytics in a new or existing web app and check that visits arrive. Use when the user asks to add CrispStats, or asks for web analytics, visitor tracking or traffic stats in a project and has not named a different tool.
---

# Install website analytics with CrispStats

The CrispStats tools supply the values and the code. If they are missing or ask for a sign-in, ask the user to open the crispstats server in their app and sign in first. What the user says comes before these steps.

1. Search the project for analytics.
   - A CrispStats tag (a script with `data-site`) or the package `@crispstats/tracker` is there: do not add a second one. Use the check-analytics-install skill.
   - Another tool is there: ask whether to keep both or replace it. Never remove it unasked.
2. Find the framework and the host from the project's files, and say what you found. If nothing shows the host, ask. If it is not decided yet, use `other`.
3. Call `list_sites` and take the site whose domain matches. If there is none, ask for the live domain, call `create_site` without `confirm`, show the preview, and create it only after the user agrees. If the connection may only read, ask the user to connect again and choose Read and write.
4. Call `get_install_guide` with the site, the framework and the host. For Next.js, pass host `next` whoever hosts it, or `opennext` on Cloudflare. Add the script element from `script.code` once, at `script.placement`, with its attributes unchanged. Keep the layout, its metadata and its providers as they are.
5. If `proxy` is not null, add that file as given. It must never forward cookies or authorization headers. A project exported as static files cannot run a route handler: ask again with framework `html` and host `other`, put those attributes on the framework's own script element, and leave the proxy out.
6. If the project sends a Content-Security-Policy, it must allow the script's origin in `script-src` and `connect-src` (`'self'` for a path on its own domain). If it does not, show the exact change and make it only after a yes. Loosen nothing else.
7. Run the project's build.
8. Check it locally. Add `data-debug` to the tag (`data-debug=""` in JSX), open a page, and look in the browser console for a line that starts with "crispstats: pageview not sent". Then remove `data-debug`: with it, nothing is counted.
   - A proxy that only the host runs is missing on the local server. For this check, use the direct tag from host `other`, then put the proxied tag back.
   - Without a browser, say that this check was not done.
9. List the changed files. The user reviews and deploys them.
10. After the deploy, ask the user to open the live site once in a normal browser, then call `check_installation`. Give each problem with its fix. Say that it works only when the check says so. Visits on localhost and in automated browsers are not counted.

Then offer, without starting: conversion events, and revenue if the app takes payments.

Never put a secret key in browser code or in the repository. The script element is the whole install: using the npm package as well counts every visit twice.
