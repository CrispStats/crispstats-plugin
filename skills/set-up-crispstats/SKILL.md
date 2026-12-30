---
name: set-up-crispstats
description: Set up CrispStats for the first time, from signing in and adding the website to its first recorded visit. Use right after the plugin is added, or when the user wants to start with CrispStats and has not said which step they need.
---

# Set up CrispStats

CrispStats is web analytics for websites and web apps. This skill finds what is still missing and does only that. What the user says comes before these steps.

1. Call `list_sites`. If the crispstats tools are missing or ask for a sign-in, ask the user to open the crispstats server in their app and sign in. They can create an account in the same browser window. Wait for that; do not guess any numbers.
2. If there are sites, pick the one that matches the project or the user's words. If none clearly matches, ask which one they mean.
3. If there is no site for this project, ask for the domain it is or will be live on. Then call `create_site` with that domain and without `confirm`, and show the preview. It uses UTC and US dollars unless you pass `timezone` and `currency`, so ask when the user works in others. Create the site only after they agree.
   - With several workspaces, take the id from `list_workspaces` and ask which one gets the site.
   - If `create_site` is missing, or answers that the connection may only read, ask the user to connect again and choose Read and write.
   - If the answer says their role cannot add a site, say that an owner or admin of the workspace can.
   - If it says the site limit is reached, say so with the numbers it gives, and stop.
4. `list_sites` also says for each site whether its first visit has been recorded. Go on with what fits:
   - A code project is open and has no CrispStats tag: use the add-website-analytics skill.
   - The website is not a code project here (WordPress, Webflow, Framer, Shopify, a tag manager): call the crispstats tool that gives the setup guide for a `framework` and a `host`, with that platform as `framework`. Give the user the code and the place to paste it.
   - The tag is already in the project, but no visit has been recorded: use the check-website-tracking skill.
   - Visits have been recorded: offer one report, and use the read-website-analytics skill for it.
5. End with one sentence on where things stand and one next step. Good next steps are tracking signups, or linking payments to the visits that led to them.

Every tool that changes something answers with a preview first. Call it again with `confirm: true` and an `idempotencyKey` only after the user agrees.
