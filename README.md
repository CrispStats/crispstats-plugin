# CrispStats

Add privacy-first web analytics to a website or web app, then ask about it in plain words. It is made for Claude, Claude Code and Cursor.

## What you can ask

- "Add analytics to this app and check that it works."
- "Track signups and purchases as conversions."
- "Which traffic sources brought the most revenue this month?"
- "Why is my site not showing any visits?"

## What is in it

One connector to your CrispStats account, and six skills:

| Skill | What it does |
| --- | --- |
| `set-up-crispstats` | Adds your website and finds the next step |
| `install-website-analytics` | Puts the script in your project and checks that visits arrive |
| `track-conversion-events` | Sends signups, orders and other actions as events, from the browser or your server |
| `set-up-revenue-attribution` | Links payments to the visits and campaigns that led to them |
| `check-analytics-install` | Finds out why visits, events or revenue sources are missing |
| `read-website-analytics` | Answers questions about traffic, conversions and revenue, and writes a growth report |

You do not have to type their names. Ask for what you want.

## What you need

A CrispStats account. The trial is 14 days and needs no card. Paid plans start at $5 a month; there is no free plan. If you do not pick a plan after the trial, your sites and their data are deleted 7 days after it ends. The plugin itself is free.

You sign in through your browser. There is no key to paste.

## Install

**Claude Code** (2.1.275 or later):

```
/plugin install crispstats --marketplace CrispStats/crispstats-plugin
```

Then run `/mcp`, choose crispstats and sign in. To get a new version later, run `claude plugin update crispstats@crispstats`.

**Cursor**: open Customize, choose "From GitHub Repository" and enter `https://github.com/CrispStats/crispstats-plugin`. Install crispstats, then open its server and sign in.

**Grok Bot** can use the connector without the skills: add a custom connector with the address `https://crispstats.com/api/mcp` and sign in.

To look around without an account, connect to `https://crispstats.com/api/mcp?demo` instead. It answers with sample data and cannot change anything.

## Data and permissions

- The plugin holds text, our logo and one connector address. It has no hooks, no scripts and no local server.
- The connector, https://crispstats.com/api/mcp, receives what the assistant asks it: site ids, date ranges, filters, the settings you want to change, and the names of the framework, host and payment provider in your project. If you ask it to invite a teammate or record a payment, it also receives what that needs, such as an email address. It does not receive your source code.
- Requests from the plugin carry a fixed label, `claude-plugin` or `cursor-plugin`. It names the plugin and says nothing about you.
- When you sign in, you choose Read only or Read and write. Read and write covers everything your role allows in CrispStats, including deleting sites and managing people. The skills tell the assistant to show you each change first and to save it only after you agree.
- The assistant edits files in your project to add the tracking code. Review the changes before you deploy.
- The script it adds sends visits from your live website to https://in.crispstats.com, which is our service. It sets no cookies, and IP addresses are not stored.
- If you ask for events from your server, the code it writes there sends them to the same address with a CrispStats key that you create and store yourself. The plugin never reads that key.

## Remove it

Uninstall the plugin in your app. Then open API and MCP, Connected apps in CrispStats and select Disconnect.

Removing the plugin does not take the script out of your website and does not delete your data. To stop tracking, delete the script tag and the proxy file, then deploy. To delete the data, delete the site in its settings.

## Help

- Help: https://crispstats.com/contact or support@crispstats.com
- Documentation: https://docs.crispstats.com/ai/connect-ai-assistants
- Report a security problem: security@crispstats.com
- Privacy policy: https://crispstats.com/legal/privacy
- Terms of service: https://crispstats.com/legal/terms

The plugin is open source under the MIT licence.
