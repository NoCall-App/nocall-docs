# Safety tools

> Original page: [nocall.io/en/documentation/safety-tools](https://nocall.io/en/documentation/safety-tools) · API · Pro · Updated 2026-10-28

**Coverage:** Checks wording and visible links only. The sender, attachments and website contents are not verified.

**[Open the tool on nocall.io](https://nocall.io/en/safety-tools)**

## Purpose

Check numbers, messages and links

## Requirements

Anyone can read these guides, no account needed. Some tools require Pro, as indicated in each guide.

Text to check

## How to use it

1. Phishing email checker · Check if a text message is a scam · Check a link or website · Phone number formats · Calling codes
2. In Email, paste the message text; in Link, its address. Press Check and review the signals and actual domain. It does not open links or authenticate senders.
3. Enter the full number with its international code. For a national number, first check the edition country or country selector.

## Synthetic example

> [!NOTE]
> Invented example, not a real lookup. Do not call or open its links.

**Synthetic example**

```
https://delivery.example/notice
```

## Interpret the result

Warning signs to review

No obvious warning signs found

## Limitations

> [!WARNING]
> Checked on this device. Your text is not uploaded or saved.

Checks wording and visible links only. The sender, attachments and website contents are not verified.

Formats and supported calling codes only. They do not prove a number’s location, owner or active status. Some codes are shared.

## Troubleshooting

Maximum 2000 characters. Nothing was checked; shorten the text to continue.

Enter one complete HTTP or HTTPS link, or a domain name.

## Use with the API

> [!WARNING]
> Needs an API key and credits. Each completed call costs 1 credit, even when there is no data. An active Pro account includes 20 credits per UTC calendar month, shared by every API route and spent first; unused monthly credits do not roll over. Credits bought on your account page work without Pro and never expire.

> [!NOTE]
> Errors are never charged: 401 invalid\_api\_key (missing or invalid key), 403 pro\_required (no Pro credits and no purchased credits), 422 invalid input, 429 quota\_exceeded (no credits left), rate\_limit\_exceeded or ai\_busy (the AI of sms-check is at capacity), 503 tool\_warming (the data is still being prepared) or tool or provider unavailable. After a 429 or 503, retry once the seconds in the Retry-After header have passed.

The same rule engine on a pasted email or message: attention, signals, hosts and link flags. Never a safe verdict.

Send the JSON body to the tool's own route, or to POST /v2/tools with the tool field added. Both routes return the same result.

**Endpoint**

```
POST https://api.nocall.io/v2/safety-tools
POST https://api.nocall.io/v2/tools  {"tool":"safety-tools","text":"URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login","mode":"email","country":"ES"}
```

### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| text | string (1–2000) | Yes | Email or message text to inspect. |
| mode | "email" \| "message" | Yes | Whether the text is an email or a message. |
| country | string (enum, 55) | No (default: "ES") | Country whose SMS rule set is used. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/safety-tools' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"text":"URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login","mode":"email","country":"ES"}'
```

```python
import json
import os
import urllib.request
import uuid

api_key = os.environ.get('NOCALL_API_KEY')
if not api_key:
    raise SystemExit('Set NOCALL_API_KEY')

request = urllib.request.Request(
    'https://api.nocall.io/v2/safety-tools',
    method='POST',
    data=json.dumps({'text': 'URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login', 'mode': 'email', 'country': 'ES'}).encode(),
    headers={
        'Authorization': 'Bearer ' + api_key,
        'Content-Type': 'application/json',
        'Idempotency-Key': str(uuid.uuid4()),
    },
)
with urllib.request.urlopen(request, timeout=30) as response:
    result = json.load(response)
print(result['data']['result'], result['meta']['unitsCharged'])
```

```javascript
import { randomUUID } from 'node:crypto';

const requestId = randomUUID();
const apiKey = process.env.NOCALL_API_KEY;
if (!apiKey) throw new Error('Set NOCALL_API_KEY');

const response = await fetch('https://api.nocall.io/v2/safety-tools', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ text: 'URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login', mode: 'email', country: 'ES' }),
});
const result = await response.json();
if (!response.ok) throw new Error(result.error?.code ?? 'request_failed');
console.log(result.data.result, result.meta.unitsCharged);
```

**Example response (200)**

This is the documented example from the API reference. Lookups use a fictional number, and aggregates and AI answers show the shape of the result, not live data.

```json
{
  "data": {
    "tool": "safety-tools",
    "result": {
      "attention": true,
      "signals": [
        "suspicious_domain",
        "urgency",
        "brand_impersonation"
      ],
      "hosts": [
        "bbva-seguro.com"
      ],
      "linkFlags": []
    }
  },
  "meta": {
    "requestId": "req_example",
    "unitsCharged": 1,
    "usage": {
      "periodStart": "2026-10-01",
      "unitLimit": 20,
      "unitsUsed": 3,
      "unitsRemaining": 17
    }
  }
}
```

### Result fields (data.result)

| Field | Type | Description |
| --- | --- | --- |
| attention | boolean | Whether the content deserves a closer look. |
| signals | array\<string (enum, 10)> | Rule signals that matched. |
| hosts | array\<string> | Host names found in the text. |
| linkFlags | array\<"http" \| "userinfo" \| "internationalHost" \| "ipAddress" \| "nonStandardPort"> | Structural warnings about the link: http, userinfo, international host, IP address or non-standard port. |

- [API reference](../api/api.md)

## Related guides

- [Check a link](check-a-link.md)
- [What is smishing?](../sms-messages/what-is-smishing.md)
- [Phone number formats](../calls-numbers/phone-number-formats.md)
- [International codes](../directories/international-codes.md)
