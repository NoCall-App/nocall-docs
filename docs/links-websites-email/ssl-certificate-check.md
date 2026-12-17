# SSL certificate check

> Original page: [nocall.io/en/documentation/ssl-certificate-check](https://nocall.io/en/documentation/ssl-certificate-check) · API · Pro · Updated 2026-10-28

**Coverage:** Works with any public website. We read the certificate the website presents on port 443 (HTTPS) to a visitor who asks for that domain, and check it against the certificate authorities that Node.js trusts (Mozilla’s list, which browsers broadly share). Websites that only answer on other ports, or that don’t use HTTPS, show as unreachable.

**[Open the tool on nocall.io](https://nocall.io/en/ssl-certificate-check)**

## Purpose

Check a website’s SSL/TLS certificate: whether browsers trust it, whether it covers the domain, who issued it, when it was issued and when it expires. A valid certificate doesn’t mean a website is safe.

## Requirements

> [!WARNING]
> Tool plan: Pro

Anyone can read these guides, no account needed. Some tools require Pro, as indicated in each guide.

The padlock in the address bar only means the connection is encrypted. Paste a link or a website’s name to see the certificate behind it: whether it’s trusted and in date, whether it was issued for that domain, which authority issued it and how recently. We make one secure connection to the website to read it, and send nothing.

## How to use it

1. Copy the link or type the website’s name (for example, example.com). Only the domain is used.
2. Press “Check the certificate”. Our server makes one secure connection to the website on port 443, reads the certificate it presents and closes the connection.
3. Read whether the certificate is trusted, whether it names the domain and its dates. A recent certificate is normal (they’re renewed every few months), but on a website you’ve never heard of it can mean the site was just set up.

## Synthetic example

> [!NOTE]
> Invented example, not a real lookup. Do not call or open its links.

**Synthetic example**

```
https://www.example.com/login
```

## Interpret the result

We couldn’t read a certificate: The website didn’t complete a secure connection on port 443 (the reason is below). It may not use HTTPS, it may be down, or its name may not lead anywhere. Don’t type passwords or card details on a website that doesn’t open over HTTPS.

The certificate has problems: Browsers would show a warning for this website. Don’t type passwords or card details on it, and don’t click past the warning. A real shop or bank fixes this quickly.

We found no certificate problems: The certificate is trusted, in date and issued for this domain, so the connection is encrypted. That doesn’t mean the website is safe or genuine: scam websites get valid certificates for free in minutes. Check who is behind the website before you pay.

No secure connection on port 443: the website may not use HTTPS, it may be down, or its name may not lead to a public address.

The certificate has expired. Browsers show a full-page warning, and a real business renews it before that happens.

The certificate isn’t valid yet: its start date is in the future. Browsers show a warning.

The certificate is self-signed: no certificate authority vouches for it, so browsers don’t trust it.

The certificate doesn’t lead to an authority browsers trust (an unknown or private authority, or a missing intermediate certificate).

The certificate was issued for other names, not for this domain. Browsers show a warning.

The certificate was issued less than 14 days ago. That’s typical of a website that has just been set up, as many scam websites are, but also of the regular renewal every certificate gets.

The certificate expires in less than 14 days. It’s usually renewed automatically, and on its own it isn’t a bad sign.

## Limitations

> [!WARNING]
> The certificate is trusted, in date and issued for this domain, so the connection is encrypted. That doesn’t mean the website is safe or genuine: scam websites get valid certificates for free in minutes. Check who is behind the website before you pay.

Only the domain is used: NoCall’s server looks up its address, refuses private and local addresses, and makes one secure connection to read the certificate, without requesting any page. We don’t store the domain: we only note that a check was made and the result.

## Troubleshooting

That doesn’t look like a public website. Try something like example.com, or paste the whole link.

The domain doesn’t lead to any address (it doesn’t exist, or DNS didn’t answer).

The domain points to a private or local address, so we didn’t connect to it.

The website didn’t answer within 5 seconds.

The website refused the connection on port 443.

Port 443 answered, but no secure connection could be set up.

You’ve run a lot of checks in a short time. Wait a while and try again.

## Use with the API

> [!WARNING]
> Needs an API key and credits. Each completed call costs 1 credit, even when there is no data. An active Pro account includes 20 credits per UTC calendar month, shared by every API route and spent first; unused monthly credits do not roll over. Credits bought on your account page work without Pro and never expire.

> [!NOTE]
> Errors are never charged: 401 invalid\_api\_key (missing or invalid key), 403 pro\_required (no Pro credits and no purchased credits), 422 invalid input, 429 quota\_exceeded (no credits left), rate\_limit\_exceeded or ai\_busy (the AI of sms-check is at capacity), 503 tool\_warming (the data is still being prepared) or tool or provider unavailable. After a 429 or 503, retry once the seconds in the Retry-After header have passed.

The TLS certificate a website presents on port 443: whether the chain is trusted, whether it names the domain, who issued it, when it was issued and when it expires, and the TLS version. One handshake to a public address the API resolved itself; nothing is sent. An unreachable site is a result with reachable false. Never a safe verdict: scam sites have valid certificates too.

Send the JSON body to the tool's own route, or to POST /v2/tools with the tool field added. Both routes return the same result.

**Endpoint**

```
POST https://api.nocall.io/v2/ssl-check
POST https://api.nocall.io/v2/tools  {"tool":"ssl-check","url":"https://www.example.com/login","country":"ES"}
```

### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| url | string (1–2000) | Yes | A link, a host name or an email address, 1–2000 characters. Only its domain is looked up and the link is never opened; website-legit also reads the link as pasted with the country’s link rules, as link-check does. IP addresses, single labels and special-use names (.local, .internal, .test…) are a 422. |
| country | string (enum, 55) | No (default: "ES") | Two-letter country code, for example ES or US. Accepted as in every website tool, but it does not change the result. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/ssl-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"url":"https://www.example.com/login","country":"ES"}'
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
    'https://api.nocall.io/v2/ssl-check',
    method='POST',
    data=json.dumps({'url': 'https://www.example.com/login', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/ssl-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ url: 'https://www.example.com/login', country: 'ES' }),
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
    "tool": "ssl-check",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "reachable": true,
      "unreachableReason": null,
      "ip": "93.184.215.14",
      "protocol": "TLSv1.3",
      "valid": true,
      "authorizationError": null,
      "hostnameMatch": true,
      "selfSigned": false,
      "subject": "example.com",
      "san": [
        "example.com",
        "*.example.com"
      ],
      "sanCount": 2,
      "issuerOrganization": "Example Trust Ltd",
      "issuerCommonName": "Example Trust TLS CA 1",
      "validFrom": "2026-09-15",
      "validTo": "2026-12-14",
      "ageDays": 43,
      "daysLeft": 47,
      "signals": [],
      "attention": false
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
| domain | string | The domain in Unicode. |
| domainAscii | string | The same domain in ASCII (punycode), as DNS sees it. |
| reachable | boolean | Whether a TLS handshake on port 443 completed. false: see unreachableReason; every certificate field is then null. |
| unreachableReason | "dns\_failed" \| "private\_address" \| "timeout" \| "connection\_failed" \| "tls\_failed" \| null | dns\_failed, private\_address, timeout, connection\_failed or tls\_failed; null when reachable. |
| ip | string \| null | The address connected to (the first public address the domain resolved to); null when DNS failed or an address was refused. |
| protocol | string \| null | The negotiated TLS version: TLSv1.3, TLSv1.2, TLSv1.1 or TLSv1. |
| valid | boolean \| null | Whether the chain is trusted and in its validity period. The host name is checked separately (hostnameMatch). |
| authorizationError | string \| null | The chain verification code when valid is false, such as CERT\_HAS\_EXPIRED or DEPTH\_ZERO\_SELF\_SIGNED\_CERT; null when valid or unreachable. |
| hostnameMatch | boolean \| null | Whether the certificate names the domain (subject alternative names, wildcards included). |
| selfSigned | boolean \| null | Whether the certificate is signed by its own key. |
| subject | string \| null | The subject common name (CN). |
| san | array\<string> | The DNS subject alternative names, lower case: the first 50. |
| sanCount | integer | All the DNS subject alternative names, including those past the first 50. |
| issuerOrganization | string \| null | The issuer’s organization: the certificate authority. |
| issuerCommonName | string \| null | The issuer’s common name: the CA certificate that signed it. |
| validFrom | string \| null | First day (UTC) the certificate is valid. |
| validTo | string \| null | Last day (UTC) the certificate is valid. |
| ageDays | integer \| null | Whole days since validFrom; null when unreachable or not yet valid. |
| daysLeft | integer \| null | Whole days until validTo; negative once expired. |
| signals | array\<"unreachable" \| "expired" \| "not\_yet\_valid" \| "self\_signed" \| "untrusted\_chain" \| "hostname\_mismatch" \| "issued\_recently" \| "expires\_soon"> | unreachable, expired, not\_yet\_valid, self\_signed, untrusted\_chain, hostname\_mismatch, issued\_recently or expires\_soon. |
| attention | boolean | Whether any signal other than issued\_recently and expires\_soon is present. Never a safe verdict: a valid certificate does not make a website legitimate. |

- [API reference](../api/api.md)

## Frequently asked questions

**Does a valid certificate mean the website is safe?**

No. It only means the connection between you and the website is encrypted and that the certificate was issued for that domain. Anyone can get one for free in minutes, scammers included, so most scam websites have a valid certificate and a padlock.

**Then why check it?**

Because a bad certificate is a clear warning: if it’s expired, self-signed or issued for another name, browsers warn you, and a real shop or bank fixes that quickly. And a certificate issued a few days ago, on a website that claims to have been around for years, is worth a second look.

**Why was the certificate issued so recently?**

Most certificates last 90 days or less and are renewed automatically, so a recent date is normal. It only matters together with other signs, such as a domain registered a few days ago.

**What does “not trusted” mean?**

The certificate doesn’t lead to a certificate authority that browsers recognise: it may be self-signed, issued by a private authority, or the website may be missing part of its chain. The code in brackets is the technical reason.

**Do you open the website?**

No. We only make the secure connection and read the certificate the website presents. No page is requested, nothing is sent and the connection is closed straight away.

**Is the website I check stored?**

No. The domain is used once for the check and isn’t stored. We only note that a check was made and the result, for example expired or no problems.

## Related guides

- [Is this website legit?](is-this-website-legit.md)
- [IP address lookup](ip-address-lookup.md)
- [Check a link](check-a-link.md)
