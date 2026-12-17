# IP address lookup

> Original page: [nocall.io/en/documentation/ip-address-lookup](https://nocall.io/en/documentation/ip-address-lookup) · API · Pro · Updated 2026-10-28

**Coverage:** Works with any public IPv4 or IPv6 address. The record comes from the regional internet registry that manages the block (AFRINIC, APNIC, ARIN, LACNIC or RIPE NCC), the reverse DNS name from public DNS, the Tor check from the Tor Project’s official list of exit nodes, and the data-centre check from a list of cloud and hosting networks (AWS, Google Cloud, Azure, OVH, Hetzner…). Some consumer VPNs and smaller hosting providers aren’t on it.

**[Open the tool on nocall.io](https://nocall.io/en/ip-lookup)**

## Purpose

Look up any IP address: the network and organization it’s registered to, the registry’s country, its reverse DNS name and whether it’s a Tor exit or a cloud or hosting network. We never contact the address.

## Requirements

> [!WARNING]
> Tool plan: Pro

Anyone can read these guides, no account needed. Some tools require Pro, as indicated in each guide.

Found an IP address in an email’s headers, a server log or a sign-in alert? Type it here to see who it’s registered to. We ask the regional internet registry that manages it, read its reverse DNS name and check whether it belongs to the Tor network or to a cloud or hosting provider. We never connect to the address.

## How to use it

1. Copy the IP address (IPv4, such as 193.0.6.139, or IPv6) and paste it, without a port or a /24.
2. Press “Look up the IP”. We ask the regional internet registry for the block’s record, read its reverse DNS name and check the Tor and hosting lists.
3. Read who the network is registered to and what kind of network it is. Remember that the country is where the block is registered, not where the device is.

## Synthetic example

> [!NOTE]
> Invented example, not a real lookup. Do not call or open its links.

**Synthetic example**

```
193.0.6.139
```

## Interpret the result

No sign of Tor or a data centre: This address doesn’t belong to the Tor network or to a known cloud or hosting provider. That fits an ordinary home, mobile or business connection, but it isn’t proof: many consumer VPNs run on ordinary networks.

It belongs to a cloud or hosting network: This address is in a data centre’s network. It’s probably a server, a VPN or a proxy rather than someone’s home or mobile connection.

It’s a Tor exit: This address is in the Tor Project’s list of exit nodes. Traffic from it comes from the Tor network, so it says nothing about who the user is or where they are.

It’s a private or reserved address: This isn’t an internet address: it’s private, local or reserved (for example, a home router’s 192.168.x.x). We didn’t look anything up, because no registry has a public record for it.

It’s a Tor exit node: whoever is behind it is using the Tor network to hide their own connection.

It belongs to a cloud or hosting provider (AWS, Google Cloud, Azure, OVH, Hetzner…): probably a server, a VPN or a proxy, not a person’s own connection.

It has no reverse DNS name. That’s common for home and mobile connections, and isn’t a bad sign on its own.

It’s a private, local or reserved address, which the internet never sees. We didn’t look anything up.

Where the block is registered, not where the device is.

## Limitations

> [!WARNING]
> This address doesn’t belong to the Tor network or to a known cloud or hosting provider. That fits an ordinary home, mobile or business connection, but it isn’t proof: many consumer VPNs run on ordinary networks.

The address is sent to NoCall’s server, which asks the registry for its record and DNS for its name. We never connect to the address itself: no ping and no port scan. We don’t store the address: we only note that a check was made and the kind of network.

## Troubleshooting

That doesn’t look like an IP address. Type one IPv4 or IPv6 address, such as 193.0.6.139, without a port or a /24.

The registry didn’t answer in time, so we left its record out.

You’ve run a lot of checks in a short time. Wait a while and try again.

## Use with the API

> [!WARNING]
> Needs an API key and credits. Each completed call costs 1 credit, even when there is no data. An active Pro account includes 20 credits per UTC calendar month, shared by every API route and spent first; unused monthly credits do not roll over. Credits bought on your account page work without Pro and never expire.

> [!NOTE]
> Errors are never charged: 401 invalid\_api\_key (missing or invalid key), 403 pro\_required (no Pro credits and no purchased credits), 422 invalid input, 429 quota\_exceeded (no credits left), rate\_limit\_exceeded or ai\_busy (the AI of sms-check is at capacity), 503 tool\_warming (the data is still being prepared) or tool or provider unavailable. After a 429 or 503, retry once the seconds in the Retry-After header have passed.

Who an IPv4 or IPv6 address is registered to, from its Regional Internet Registry’s RDAP record (network name, handle, range, country, registrant organization, RIR), with its reverse DNS name and whether it is a Tor exit or a cloud or hosting network. The address is never contacted; private and reserved addresses are answered without any lookup. A source that does not answer leaves its fields null.

Send the JSON body to the tool's own route, or to POST /v2/tools with the tool field added. Both routes return the same result.

**Endpoint**

```
POST https://api.nocall.io/v2/ip-lookup
POST https://api.nocall.io/v2/tools  {"tool":"ip-lookup","ip":"193.0.6.139"}
```

### Parameters

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| ip | string (1–64) | Yes | One IPv4 or IPv6 address, 1–64 characters (an IPv6 address may be in brackets). Host names, ports, prefixes such as /24, zone ids such as %eth0 and IPv4 addresses with leading zeros are a 422 with the code invalid\_ip. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/ip-lookup' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"ip":"193.0.6.139"}'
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
    'https://api.nocall.io/v2/ip-lookup',
    method='POST',
    data=json.dumps({'ip': '193.0.6.139'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/ip-lookup', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ ip: '193.0.6.139' }),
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
    "tool": "ip-lookup",
    "result": {
      "ip": "193.0.6.139",
      "version": 4,
      "public": true,
      "reverseDns": "www.ripe.net",
      "country": "NL",
      "network": {
        "handle": "193.0.0.0 - 193.0.7.255",
        "name": "RIPE-NCC",
        "type": "ASSIGNED PA",
        "startAddress": "193.0.0.0",
        "endAddress": "193.0.7.255",
        "cidrs": [
          "193.0.0.0/21"
        ],
        "organization": "Reseaux IP Europeens Network Coordination Centre (RIPE NCC)",
        "registered": "2003-03-17",
        "updated": "2026-03-19",
        "rir": "ripe"
      },
      "tor": false,
      "hosting": null,
      "hint": "none",
      "signals": [],
      "attention": false,
      "checks": {
        "rdap": "ok",
        "reverseDns": "ok",
        "tor": "ok"
      }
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
| ip | string | The address in canonical form: IPv6 compressed and lower case, an IPv4-mapped IPv6 address as its IPv4. |
| version | 4 \| 6 | 4 or 6. |
| public | boolean | false for a private, loopback, link-local, CGNAT, documentation or other reserved address; nothing is looked up for it. |
| reverseDns | string \| null | The reverse DNS (PTR) name, lower case; null when there is none, when DNS did not answer within 2 s, or for a private address. |
| country | string \| null | ISO 3166-1 alpha-2 country the registry records for the block: where it is registered, not where the device is. null when the registry publishes none (ARIN never does), did not answer, or for a private address. |
| network | object \| null | The RDAP record of the block: handle, name, type, startAddress, endAddress, cidrs (at most 8), organization (an organization only, never a person’s name), registered, updated and rir. null when the registry has none or did not answer. |
| tor | boolean \| null | Whether the address is in the Tor Project’s bulk exit list; null when the list could not be read, or for a private address. |
| hosting | object \| null | The cloud or hosting network the address belongs to (asn and provider), from an offline table (AWS, Google Cloud, Azure, OVH, Hetzner…); null when it is not in the table. |
| hint | "tor" \| "hosting" \| "none" \| "private" | tor, hosting, none or private: the one-word summary, as in the my-ip check. |
| signals | array\<"tor\_exit" \| "hosting\_network" \| "no\_reverse\_dns" \| "private\_address"> | tor\_exit, hosting\_network, no\_reverse\_dns or private\_address. |
| attention | boolean | Whether the signals include tor\_exit or hosting\_network. A missing reverse DNS name alone does not set it. |
| checks | object | Whether each source answered: rdap, reverseDns and tor are ok, not\_found, unavailable or skipped (tor is never not\_found). A source that does not answer leaves its fields null and does not fail the tool. |

- [API reference](../api/api.md)

## Frequently asked questions

**Does it tell me where the person is?**

No. The country is the one the registry records for the whole block of addresses, which is usually where the company that holds it is registered. A device using that address can be in another city or another country, especially on mobile data, a VPN or a company network. ARIN, which manages North American addresses, doesn’t publish a country at all.

**Can I find out who someone is from their IP?**

Not from public records. They name the network’s owner, such as an internet provider, a company or a hosting provider, never the customer using the address. Only the provider knows which customer had it at a given time, and it only hands that over to the police or a court.

**What does a cloud or hosting network mean?**

The address belongs to a data centre (AWS, Google Cloud, Azure, OVH, Hetzner…). People rarely connect from one, so it usually means a server, a VPN or a proxy. Genuine services use them too, so it’s a hint, not proof of anything bad.

**Why is there no reverse DNS name?**

Many networks don’t give a name to every address, especially home and mobile connections. A missing name isn’t a bad sign on its own.

**Do you look up my own IP?**

No. This page never checks your connection by itself: it only looks up the address you type. To see your own public IP, use the tool that shows it, in the related tools below.

**Is the IP I check stored?**

No. It’s used once for the lookup and isn’t stored. We only note that a check was made and the kind of network: ordinary, data centre, Tor or private.

## Related guides

- [SSL certificate check](ssl-certificate-check.md)
- [Is this website legit?](is-this-website-legit.md)
- [Is this email real?](is-this-email-real.md)
