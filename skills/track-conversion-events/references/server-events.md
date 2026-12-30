# Send a CrispStats event from a server

Use this for actions no browser sees: a payment webhook, a renewal, a background job. It is one HTTP request, written with what the project already uses for requests. No package is needed.

## Before you write code

- The server needs a secret API key. The user creates it in CrispStats under API and MCP, API keys, with the permission "Goals and events: write", and stores it in the server's own secret settings. Never ask for the key, print it or write it into a file. The code reads it by name from those settings, on the server only.
- Call the crispstats tool that gives the setup guide, with framework `html` and host `other`. Its `siteKey` is the site's public key. The `src` in its script code starts with the collector's address: take the scheme and the host, without the path.
- To join the event to a visit, read the visitor id in the browser when the user signs up or starts a checkout, send it to the server and store it with the record:

```js
const visitorId = await window.crispstats?.["id"]?.();
```

It is undefined when the script is blocked, on a local server and with `data-debug`. The action must work without it.

## The request

Send a POST request to the path `/e` at the collector's address, with two headers:

- `authorization`: the word Bearer, a space, and the secret key.
- `content-type`: `application/json`.

The body is JSON:

```json
{
  "k": "the site's public key",
  "t": "event",
  "n": "subscription renewed",
  "u": "",
  "p": { "plan": "pro" },
  "vid": "the visitor id, if there is one",
  "i": "the user's own id, if the project identifies users"
}
```

| Field | Meaning |
| --- | --- |
| `k` | The site's public key |
| `t` | Always `event` |
| `n` | The event's name, up to 120 characters |
| `u` | The related page address, or an empty string. Always send it |
| `p` | Flat properties. Leave it out when there are none |
| `vid` | The visitor id from the browser. While that visit is still open, the event joins it and takes its source. Later it is stored for the same visitor, with the source Direct. Leave it out when it is unknown |
| `i` | The user's own id, only if the project identifies users. Without `vid`, it groups the events of one user. Leave it out otherwise |

Write it as one small function, for example `sendCrispStatsEvent`, that follows these rules:

- It is in a file that only the server loads.
- It gives up after five seconds.
- It never throws. It catches every error and logs a short warning without the key, so a failed request cannot break the webhook or job that calls it.
- It logs a warning with the status when the answer is not 202.
- It is called once for each action: a webhook that is delivered twice must not send two events.

## The answer

| Status | Meaning |
| --- | --- |
| 202 | Accepted. A paused site also answers 202 and stores nothing |
| 400 | A field is wrong. The body names it |
| 401 | The key is unknown, expired or revoked |
| 403 | The key lacks the permission, or is not for this site |
| 429, 503 | Too many requests, or the key could not be checked just now. Try again later |

If every request answers 202 and no event appears in `list_events`, check that the authorization header is really sent. Without it the request is treated as a browser event and filtered out as a bot.
