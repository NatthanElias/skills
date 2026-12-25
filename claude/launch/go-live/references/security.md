# Security checks

## Secrets and dependencies

- No keys, tokens or personal addresses in the files, or anywhere in the Git history.
- Exact dependency versions from the lockfile, and a clean audit.
- Repository visibility is what the user believes it is.
- With each setting or secret missing, the app refuses to work instead of opening up. Read the default value, because the name of the setting proves nothing.

## Input

- The size limit applies while reading the body, before all of it is in memory.
- Each field has a strict format. Emails reject control characters and a leading `=`, `+`, `-` or `@`, which spreadsheets run as formulas.
- Queries are parameterised, and nothing from the URL reaches the page as HTML.
- State-changing requests from other sites are refused.
- The answer is the same whether or not an email is on the list.

## Abuse

- A limit at the edge stops floods before they spend the quota. Check the sum: requests allowed per address, times a day, stays under the daily quota.
- A second limit inside the app is tighter on writes. Group IPv6 by its first 64 bits.
- Unknown addresses are answered without running code.
- When the database or the quota fails, the visitor gets a clean error and the page stays up.
- Text that strangers control, such as a source tag, cannot flood the reports.

## Browser and transport

- `http` redirects to `https`, old TLS versions are refused, and HSTS is on.
- The content security policy allows only the site's own scripts, by hash. Prove it by injecting a script and watching it fail.
- `nosniff`, framing and referrer headers are set, on pages and on error answers.

## Data and mail

- Logs hold no personal data, including inside error records.
- SPF, DKIM and DMARC are published for the domain.
