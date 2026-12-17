# Spam numbers

> Original page: [nocall.io/en/documentation/spam-numbers](https://nocall.io/en/documentation/spam-numbers) · API · Pro · Updated 2026-10-28

**Coverage:** Areas come from the official numbering plan of each edition’s country. Spain lists a province for every landline range; many other countries list their area codes and cities. Mobile numbers have no area in any country, and a few countries do not publish a plan we can read yet: there we only show the type of line.

**[Open the tool on nocall.io](https://nocall.io/en/spam-numbers)**

## Purpose

Open the directory for your edition, choose a category and open an entry to read its data. Counts describe data available in NoCall, not every call in the country. Missing data does not prove a number is safe.

## Requirements

Anyone can read these guides, no account needed. Some tools require Pro, as indicated in each guide.

## How to use it

1. Select the country edition, open the category or row you need and review the available details.
2. Categories
3. Most-reported numbers

## Synthetic example

> [!NOTE]
> Invented example, not a real lookup. Do not call or open its links.

**Synthetic example**

```
+44 1632 960123
```

## Interpret the result

This number is not in our database. Be the first to report.

This number has reports of unwanted calls

## Limitations

> [!WARNING]
> Information based on community reports and automated analysis. It may contain errors or be out of date, and is not legal advice or a verified accusation against the number's owner.

## Troubleshooting

The security check or API connection did not respond in time. Try again in a few seconds.

Read the available fields alongside their limitations. An empty result does not prove safety or identify a person.

## Use with the API

> [!WARNING]
> Needs an API key and credits. Each completed call costs 1 credit, even when there is no data. An active Pro account includes 20 credits per UTC calendar month, shared by every API route and spent first; unused monthly credits do not roll over. Credits bought on your account page work without Pro and never expire.

> [!NOTE]
> Errors are never charged: 401 invalid\_api\_key (missing or invalid key), 403 pro\_required (no Pro credits and no purchased credits), 422 invalid input, 429 quota\_exceeded (no credits left), rate\_limit\_exceeded or ai\_busy (the AI of sms-check is at capacity), 503 tool\_warming (the data is still being prepared) or tool or provider unavailable. After a 429 or 503, retry once the seconds in the Retry-After header have passed.

Public spam statistics for a country, or one category's publicly listed numbers, paginated. page × limit is capped at 100,000 rows, like the public directory. A cold cache is 503 tool\_warming.

Send the JSON body to the tool's own route, or to POST /v2/tools with the tool field added. Both routes return the same result.

**Endpoint**

```
POST https://api.nocall.io/v2/spam-directory
POST https://api.nocall.io/v2/tools  {"tool":"spam-directory","country":"US","category":"SCAM","page":1,"limit":20}
```

### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| country | string (enum, 56) | No (default: "ES") | Two-letter country code, for example ES or US, used for national input and for the country's data. |
| category | "TELEMARKETING" \| "SCAM" \| "DEBT" \| "HARASSMENT" \| "SURVEY" \| "SPAM" | No | Spam category. Without it, the country summary is returned and page and limit are ignored. page × limit can be at most 100,000. |
| page | integer (1–10000) | No (default: 1) | Page number, starting at 1. |
| limit | integer (1–50) | No (default: 20) | Results per page. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/spam-directory' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"country":"US","category":"SCAM","page":1,"limit":20}'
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
    'https://api.nocall.io/v2/spam-directory',
    method='POST',
    data=json.dumps({'country': 'US', 'category': 'SCAM', 'page': 1, 'limit': 20}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/spam-directory', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ country: 'US', category: 'SCAM', page: 1, limit: 20 }),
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
    "tool": "spam-directory",
    "result": {
      "view": "category",
      "category": "SCAM",
      "total": 2,
      "page": 1,
      "limit": 20,
      "hasMore": false,
      "rows": [
        {
          "phoneNumber": "+15555550123",
          "category": "SCAM",
          "reportCount": 4
        },
        {
          "phoneNumber": "+15555550142",
          "category": "SCAM",
          "reportCount": 2
        }
      ]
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
| view | "summary" \| "category" | "summary" without a category; "category" with one. |
| totals | object | Totals of blocked numbers, reports and comments. |
| categories | array\<object> | Number of reports per category. |
| topReported | array\<object> | The 20 most reported numbers (summary view), each with its last report date in ISO 8601 UTC, or null. |
| category | "TELEMARKETING" \| "SCAM" \| "DEBT" \| "HARASSMENT" \| "SURVEY" \| "SPAM" | The category shown (category view). |
| total | integer | Total number of matching rows. |
| page | integer | Current page. |
| limit | integer | Rows per page. |
| hasMore | boolean | Whether more rows remain after this page. |
| rows | array\<object> | Publicly listed numbers of the category on this page, each with its category and approved report count (category view). |

- [API reference](../api/api.md)

## Related guides

- [Who is calling me?](../calls-numbers/who-is-calling-me.md)
- [Phone risk](../calls-numbers/phone-risk.md)
