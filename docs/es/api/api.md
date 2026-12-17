# Referencia de la API

> Página original: [nocall.io/es/documentacion/api](https://nocall.io/es/documentacion/api) · Beta · Actualizado 2026-10-28

**[Abrir la herramienta en nocall.io](https://nocall.io/es/cuenta#api)**

## Autenticación

> [!WARNING]
> Necesitas créditos: los 20 al mes que incluye una cuenta Pro activa o créditos comprados en tu cuenta. Una cuenta sin ninguno de los dos recibe 403 pro\_required.

> [!NOTE]
> Esta clave se muestra una sola vez. Guárdala de forma segura en tu servidor.

En tu cuenta, crea una API key y copia el valor que se muestra una sola vez. Configura NOCALL\_API\_KEY como secreto en tu servidor. Usa HTTPS; nunca incluyas la clave en código del navegador, repositorios, capturas o logs.

Envía la clave completa en Authorization: Bearer, con un espacio después de Bearer. No uses X-API-Key ni pongas la clave en la URL.

En /v1/data/\* + /v2/\*, una clave válida sustituye la prueba de ByteGuard del navegador. Se siguen comprobando la caducidad, revocación, suscripción, créditos y límites. No autoriza otras rutas. openapi.json y products son públicos.

```http
Authorization: Bearer <NOCALL_API_KEY>
```

- [Crear API key](https://nocall.io/es/cuenta#api)

## Tu primera consulta

Las 46 tools están disponibles en la API: llama a POST /v2/\<tool-id>, o a POST /v2/tools con el campo tool en el cuerpo. Cada tool tiene su propio cuerpo JSON, documentado en su guía. data.result contiene el resultado de la tool. Usa los identificadores de la tabla.

Para cada operación nueva, genera una Idempotency-Key nueva. Conserva esa misma clave únicamente para reintentar la misma operación con los mismos datos.

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/tools' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"tool":"who-calls","phone":"+12025550123","country":"US"}'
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
    'https://api.nocall.io/v2/tools',
    method='POST',
    data=json.dumps({'tool': 'who-calls', 'phone': '+12025550123', 'country': 'US'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/tools', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ tool: 'who-calls', phone: '+12025550123', country: 'US' }),
});
const result = await response.json();
if (!response.ok) throw new Error(result.error?.code ?? 'request_failed');
console.log(result.data.result, result.meta.unitsCharged);
```

## API v2 · tools

Las 46 tools están disponibles en la API: llama a POST /v2/\<tool-id>, o a POST /v2/tools con el campo tool en el cuerpo. Cada tool tiene su propio cuerpo JSON, documentado en su guía. data.result contiene el resultado de la tool. Usa los identificadores de la tabla.

| tool | Para qué sirve | POST | Ejemplo ficticio |
| --- | --- | --- | --- |
| who-calls | ¿Quién me llama? | /v2/who-calls | {"phone":"+12025550123","country":"US"} |
| phone-exposure | ¿Se ha filtrado mi número? | /v2/phone-exposure | {"phone":"+12025550123","country":"US"} |
| phone-intelligence | Inteligencia telefónica | /v2/phone-intelligence | {"phone":"+12025550123","country":"US"} |
| phone-risk | Riesgo telefónico | /v2/phone-risk | {"phone":"+12025550123","country":"US"} |
| carrier-lookup | Consultar operador | /v2/carrier-lookup | {"phone":"+12025550123","country":"US"} |
| verified-business | Búsqueda inversa de empresa verificada | /v2/verified-business | {"phone":"+12025550123","country":"US"} |
| phone-formats | Formatos de teléfono | /v2/phone-formats | {"phone":"+34912345678","country":"ES"} |
| callback-cost | ¿Cuánto cuesta devolver esta llamada? | /v2/callback-cost | {"phone":"806123456","country":"ES"} |
| prefix-origin | ¿De dónde es este prefijo? | /v2/prefix-origin | {"phone":"910","country":"ES"} |
| number-validator | Validador y formateador de números de teléfono | /v2/number-validator | {"phone":"+12025550123","country":"US"} |
| line-type | ¿Es un móvil o un fijo? | /v2/line-type | {"phone":"+34600111222","country":"ES"} |
| premium-rate | ¿Es un número de tarificación adicional? | /v2/premium-rate | {"phone":"806","country":"ES"} |
| wangiri | Comprobador de wangiri: ¿esta llamada perdida es una estafa? | /v2/wangiri | {"phone":"+216","country":"ES"} |
| commercial-400 | ¿Es legal esta llamada comercial? | /v2/commercial-400 | {"phone":"+34400000000","country":"ES"} |
| number-research | Investigar un número con IA | /v2/number-research | {"phone":"+12025550123","country":"US","language":"en"} |
| dial-code | ¿Me piden marcar un código? | /v2/dial-code | {"code":"\*\*21\*+34600000000#","country":"ES"} |
| call-scam-check | ¿Es una estafa esta llamada? | /v2/call-scam-check | {"answers":{"impersonation":true,"sms\_code":true,"pressure":true},"country":"ES"} |
| sms-check | Comprobar si un SMS es una estafa | /v2/sms-check | {"message":"Your parcel is held. Pay the fee at https://example.invalid/pay","sender":"Correos","language":"en","country":"GB"} |
| sms-brand | ¿Es real este SMS de una marca? | /v2/sms-brand | {"brand":"correos","link":"https://correos-envio.example.invalid/pago","country":"ES"} |
| sms-sender | ¿Quién me envía este SMS? | /v2/sms-sender | {"sender":"Correos","country":"ES"} |
| sms-code | ¿Me piden el código que me llegó por SMS? | /v2/sms-code | {"unrequested":true,"asked":true,"sensitive":true,"shared":false} |
| sms-report | ¿Dónde denuncio un SMS fraudulento? | /v2/sms-report | {"sender":"Correos","tapped":false,"gaveData":false,"country":"ES"} |
| sms-campaigns | Campañas de SMS fraudulentos | /v2/sms-campaigns | {} |
| sms-redact | Quita tus datos de un SMS | /v2/sms-redact | {"message":"BBVA: su tarjeta 4111 1111 1111 1111 ha sido bloqueada. Llame al +34 612 34 56 78 o entre en https://bbva-seguro.com/login"} |
| callback-number | ¿Llamo al número de este mensaje? | /v2/callback-number | {"text":"Your account is locked. Call us now on 0909 879 0000 or +216 71 123 456","country":"GB"} |
| prefix-directory | Prefijos | /v2/prefix-directory | {"country":"ES","serviceClass":"premium","page":1,"limit":3} |
| operator-directory | Operadores | /v2/operator-directory | {"country":"ES","operator":"Movistar"} |
| calling-codes | Códigos internacionales | /v2/calling-codes | {"query":"216","language":"en"} |
| spam-directory | Números spam | /v2/spam-directory | {"country":"US","category":"SCAM","page":1,"limit":20} |
| trends | Tendencias | /v2/trends | {"country":"ES"} |
| smishing | ¿Qué es el smishing? | /v2/smishing | {"message":"CORREOS: su paquete está retenido. Pague urgente las tasas en https://correos-entrega.info/pago","country":"ES"} |
| link-check | Comprobar un enlace | /v2/link-check | {"url":"http://192.168.1.1/login","country":"ES"} |
| safety-tools | Herramientas de seguridad | /v2/safety-tools | {"text":"URGENTE: su cuenta BBVA ha sido bloqueada, verifique en https://bbva-seguro.com/login","mode":"email","country":"ES"} |
| sms-filter | Filtro antispam de SMS | /v2/sms-filter | {"country":"ES"} |
| qr-check | ¿Es seguro este código QR? | /v2/qr-check | {"payload":"BCD\\n002\\n1\\nSCT\\n\\nAparcamientos Ejemplo SL\\nES9121000418450200051332\\nEUR49.90\\n\\n\\nMulta de aparcamiento 4471","country":"ES"} |
| email-headers | ¿Es real este email? | /v2/email-headers | {"headers":"Delivered-To: [\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)\\nReceived: from mail.bank.example (mail.bank.example \[192.0.2.10\]) by mx.google.com with ESMTPS id x1 for \<[\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)>; Tue, 27 Oct 2026 09:00:00 -0700\\nAuthentication-Results: mx.google.com; dkim=pass [\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection) header.s=s1; spf=pass (google.com: domain of [\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection) designates 192.0.2.10 as permitted sender) [\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection); dmarc=pass (p=REJECT sp=REJECT dis=NONE) header.from=bank.example\\nFrom: \\"Bank Alerts\\" \<[\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)>\\nReply-To: [\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)\\nSubject: Your statement is ready\\nMessage-ID: \<[\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)>","country":"ES"} |
| mx-lookup | Registros MX de un dominio | /v2/mx-lookup | {"domain":"example.com"} |
| spf-check | Comprobar SPF | /v2/spf-check | {"domain":"example.com"} |
| dmarc-check | Comprobar DMARC | /v2/dmarc-check | {"domain":"example.com"} |
| dkim-check | Comprobar DKIM | /v2/dkim-check | {"domain":"example.com","selector":"s1"} |
| email-verify | ¿Existe este email? | /v2/email-verify | {"email":"[\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)"} |
| website-age | ¿Cuándo se creó esta web? | /v2/website-age | {"url":"https://www.example.com/login","country":"ES"} |
| domain-popularity | Popularidad de un dominio | /v2/domain-popularity | {"url":"https://shop.example.com/cart","country":"ES"} |
| website-legit | ¿Es fiable esta web? | /v2/website-legit | {"url":"https://[\[email protected\]](https://nocall.io/cdn-cgi/l/email-protection)/login","country":"ES"} |
| ip-lookup | Consultar una dirección IP | /v2/ip-lookup | {"ip":"193.0.6.139"} |
| ssl-check | Comprobar el certificado SSL | /v2/ssl-check | {"url":"https://www.example.com/login","country":"ES"} |

- [OpenAPI v2](https://api.nocall.io/v2/openapi.json)

## Endpoints disponibles

Solo mostramos datos técnicos revisados o públicos. Las identidades privadas y señales de protección permanecen ocultas.

API v1 · phone es obligatorio: una cadena de hasta 64 caracteres, preferiblemente en formato E.164. country es un código de país de dos letras admitido; es opcional y por defecto es ES. Content-Type debe ser application/json.

| HTTP | URL | Para qué sirve | Requisitos |
| --- | --- | --- | --- |
| POST | /v2/tools | Usar con la API | Authorization: Bearer · Pro |
| GET | /v2/tools | Catálogo de productos NoCall | Authorization: Bearer · Pro |
| GET | /v2/openapi.json | OpenAPI 3.1 | — |
| POST | /v2/who-calls | ¿Quién me llama? | Authorization: Bearer · Pro |
| POST | /v2/phone-exposure | ¿Se ha filtrado mi número? | Authorization: Bearer · Pro |
| POST | /v2/phone-intelligence | Inteligencia telefónica | Authorization: Bearer · Pro |
| POST | /v2/phone-risk | Riesgo telefónico | Authorization: Bearer · Pro |
| POST | /v2/carrier-lookup | Consultar operador | Authorization: Bearer · Pro |
| POST | /v2/verified-business | Búsqueda inversa de empresa verificada | Authorization: Bearer · Pro |
| POST | /v2/phone-formats | Formatos de teléfono | Authorization: Bearer · Pro |
| POST | /v2/callback-cost | ¿Cuánto cuesta devolver esta llamada? | Authorization: Bearer · Pro |
| POST | /v2/prefix-origin | ¿De dónde es este prefijo? | Authorization: Bearer · Pro |
| POST | /v2/number-validator | Validador y formateador de números de teléfono | Authorization: Bearer · Pro |
| POST | /v2/line-type | ¿Es un móvil o un fijo? | Authorization: Bearer · Pro |
| POST | /v2/premium-rate | ¿Es un número de tarificación adicional? | Authorization: Bearer · Pro |
| POST | /v2/wangiri | Comprobador de wangiri: ¿esta llamada perdida es una estafa? | Authorization: Bearer · Pro |
| POST | /v2/commercial-400 | ¿Es legal esta llamada comercial? | Authorization: Bearer · Pro |
| POST | /v2/number-research | Investigar un número con IA | Authorization: Bearer · Pro |
| POST | /v2/dial-code | ¿Me piden marcar un código? | Authorization: Bearer · Pro |
| POST | /v2/call-scam-check | ¿Es una estafa esta llamada? | Authorization: Bearer · Pro |
| POST | /v2/sms-check | Comprobar si un SMS es una estafa | Authorization: Bearer · Pro |
| POST | /v2/sms-brand | ¿Es real este SMS de una marca? | Authorization: Bearer · Pro |
| POST | /v2/sms-sender | ¿Quién me envía este SMS? | Authorization: Bearer · Pro |
| POST | /v2/sms-code | ¿Me piden el código que me llegó por SMS? | Authorization: Bearer · Pro |
| POST | /v2/sms-report | ¿Dónde denuncio un SMS fraudulento? | Authorization: Bearer · Pro |
| POST | /v2/sms-campaigns | Campañas de SMS fraudulentos | Authorization: Bearer · Pro |
| POST | /v2/sms-redact | Quita tus datos de un SMS | Authorization: Bearer · Pro |
| POST | /v2/callback-number | ¿Llamo al número de este mensaje? | Authorization: Bearer · Pro |
| POST | /v2/prefix-directory | Prefijos | Authorization: Bearer · Pro |
| POST | /v2/operator-directory | Operadores | Authorization: Bearer · Pro |
| POST | /v2/calling-codes | Códigos internacionales | Authorization: Bearer · Pro |
| POST | /v2/spam-directory | Números spam | Authorization: Bearer · Pro |
| POST | /v2/trends | Tendencias | Authorization: Bearer · Pro |
| POST | /v2/smishing | ¿Qué es el smishing? | Authorization: Bearer · Pro |
| POST | /v2/link-check | Comprobar un enlace | Authorization: Bearer · Pro |
| POST | /v2/safety-tools | Herramientas de seguridad | Authorization: Bearer · Pro |
| POST | /v2/sms-filter | Filtro antispam de SMS | Authorization: Bearer · Pro |
| POST | /v2/qr-check | ¿Es seguro este código QR? | Authorization: Bearer · Pro |
| POST | /v2/email-headers | ¿Es real este email? | Authorization: Bearer · Pro |
| POST | /v2/mx-lookup | Registros MX de un dominio | Authorization: Bearer · Pro |
| POST | /v2/spf-check | Comprobar SPF | Authorization: Bearer · Pro |
| POST | /v2/dmarc-check | Comprobar DMARC | Authorization: Bearer · Pro |
| POST | /v2/dkim-check | Comprobar DKIM | Authorization: Bearer · Pro |
| POST | /v2/email-verify | ¿Existe este email? | Authorization: Bearer · Pro |
| POST | /v2/website-age | ¿Cuándo se creó esta web? | Authorization: Bearer · Pro |
| POST | /v2/domain-popularity | Popularidad de un dominio | Authorization: Bearer · Pro |
| POST | /v2/website-legit | ¿Es fiable esta web? | Authorization: Bearer · Pro |
| POST | /v2/ip-lookup | Consultar una dirección IP | Authorization: Bearer · Pro |
| POST | /v2/ssl-check | Comprobar el certificado SSL | Authorization: Bearer · Pro |
| GET | /v1/data/account | API key y créditos | Authorization: Bearer |
| POST | /v1/data/phone-lookups | Inteligencia telefónica | Authorization: Bearer · Pro |
| POST | /v1/data/phone-risk-checks | Riesgo telefónico | Authorization: Bearer · Pro |
| POST | /v1/data/carrier-lookups | Consultar operador | Authorization: Bearer · Pro |
| POST | /v1/data/reverse-phone-lookups | Búsqueda inversa de empresa verificada | Authorization: Bearer |
| POST | /v1/data/phone-exposure-checks | ¿Se ha filtrado mi número? | Authorization: Bearer · Pro |
| POST | /v1/data/bulk-lookups | Consultas telefónicas masivas | Authorization: Bearer |
| GET | /v1/data/products | Catálogo de productos NoCall | — |
| GET | /v1/data/openapi.json | OpenAPI 3.1 | — |

- [OpenAPI 3.1](https://api.nocall.io/v1/data/openapi.json)

## Respuestas

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

data contiene el resultado; meta incluye requestId, unitsCharged y el uso cuando corresponde. El extracto ficticio muestra el saldo después de una consulta. Un resultado válido sin datos también consume 1 crédito; los errores de validación o proveedor y la lectura del saldo son gratuitos. Un resultado sin datos no demuestra que el número sea seguro. Consulta OpenAPI para ver los esquemas completos.

**JSON · who-calls**

```
{
  "data": {
    "tool": "who-calls",
    "result": {
      "phoneNumber": "+12025550123",
      "found": true,
      "updatedAt": "2026-10-01T09:30:00.000Z",
      "risk": {
        "score": 72,
        "level": "high"
      },
      "reportCount": 14,
      "categories": [
        "TELEMARKETING"
      ],
      "verified": false,
      "carrier": null,
      "verifiedBusiness": null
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

| tool | data.result |
| --- | --- |
| who-calls | phoneNumber, found, updatedAt, risk, reportCount, categories, verified, carrier, verifiedBusiness |
| phone-exposure | atRisk |
| phone-intelligence | phoneNumber, found, updatedAt, risk, reportCount, categories, verified, carrier, verifiedBusiness, commentCount, aiRiskLevel, prefixRisk |
| phone-risk | phoneNumber, found, updatedAt, risk, signals |
| carrier-lookup | phoneNumber, found, updatedAt, carrier |
| verified-business | phoneNumber, found, updatedAt, verifiedBusiness |
| phone-formats | e164, national, international, callingCode, country, valid |
| callback-cost | tier, scope, callingCode, registry |
| prefix-origin | kind, planLoaded, numberType, foreignCode, national, row, complete, rows, factsType |
| number-validator | valid, possible, country, callingCode, type, e164 |
| line-type | e164, valid, type, lineKind |
| premium-rate | category, callbackRisk, prefix, callingCode, source |
| wangiri | verdict, code, nanpArea, entry |
| commercial-400 | verdict, prefix |
| number-research | answer, sources, countryCode, language, cached |
| dial-code | code, kind, action, service, forwardsTo, calls, risk, undo, operator |
| call-scam-check | verdict, signals, actions, reportChannel |
| sms-check | verdict, confidence, reason |
| sms-brand | verdict, host, brand, officialDomains, sightings |
| sms-sender | kind, tooLong, brand, lookalike, digits, code |
| sms-code | verdict, severity, serviceRecoverySteps, stepCodes |
| sms-report | channel, verified, stepCodes, reportFields |
| sms-campaigns | totalCampaigns, totalSightings, topBrands, topDomains |
| sms-redact | text, counts, total |
| callback-number | numbers, signals, attention |
| prefix-directory | countryCode, callingCode, planVersion, total, page, limit, hasMore, rows |
| operator-directory | operators, specialPrefixes |
| calling-codes | rows, total |
| spam-directory | view, totals, categories, topReported, category, total, page, limit, hasMore, rows |
| trends | totals, activity24h, verification, freshness, categoryDistribution, phoneTypes, topOperators, growthTimeline, topPrefixes, searchTrends, communityDistribution, impersonationRanking, aiBreakdown |
| smishing | verdict, score, attention, signals, hosts, linkFlags, brand, brandSlug |
| link-check | host, hostAscii, official, brand, hosts, linkFlags, signals, attention |
| safety-tools | attention, signals, hosts, linkFlags |
| sms-filter | country, version, updatedAt, source, counts |
| qr-check | payload, signals, attention, hosts, linkFlags, link, numbers |
| email-headers | fromDomain, fromDomainAscii, displayName, replyToDomain, returnPathDomain, senderDomain, subject, auth, authenticated, brand, official, freeMail, signals, attention |
| mx-lookup | domain, domainAscii, found, records, nullMx, implicitMx, acceptsMail, provider, signals, attention |
| spf-check | domain, domainAscii, found, record, recordCount, terms, allResult, lookups, includes, signals, valid, attention |
| dmarc-check | domain, domainAscii, found, record, foundAt, inherited, policy, subdomainPolicy, effectivePolicy, percentage, alignment, reports, signals, valid, attention |
| dkim-check | domain, domainAscii, selectorGiven, selectorsTried, keys, signals, attention |
| email-verify | domain, domainAscii, status, syntaxValid, acceptsMail, mx, disposable, role, freeMail, suggestion, signals, attention |
| website-age | domain, domainAscii, rdapAvailable, found, registeredDomain, registered, updated, expires, ageDays, registrar, status, campaigns, signals, attention |
| domain-popularity | domain, domainAscii, ranked, rank, rankedDomain, refSubnets, refIps, listSize, updated, source |
| website-legit | domain, domainAscii, verdict, official, brand, ageDays, registered, ranked, rank, campaigns, signals, linkFlags, attention, checks |
| ip-lookup | ip, version, public, reverseDns, country, network, tor, hosting, hint, signals, attention, checks |
| ssl-check | domain, domainAscii, reachable, unreachableReason, ip, protocol, valid, authorizationError, hostnameMatch, selfSigned, subject, san, sanCount, issuerOrganization, issuerCommonName, validFrom, validTo, ageDays, daysLeft, signals, attention |

- [OpenAPI v2](https://api.nocall.io/v2/openapi.json)

## Créditos y límites

> [!NOTE]
> Con Pro tienes 20 créditos gratis cada mes

Cada llamada a la API cuesta 1 crédito. Primero se usan los mensuales.

Al regenerar se desactivan tus claves anteriores. Tu saldo de créditos se mantiene.

```curl
curl 'https://api.nocall.io/v1/data/account' \
  --header "Authorization: Bearer $NOCALL_API_KEY"
```

- [API key y créditos](https://nocall.io/es/cuenta#api)

## Reintentos y consultas por lotes

Para cada operación nueva, genera una Idempotency-Key nueva. Conserva esa misma clave únicamente para reintentar la misma operación con los mismos datos.

Idempotency-Key es opcional en consultas individuales y obligatorio en lotes: entre 8 y 128 caracteres (letras, números, punto, guion, guion bajo o dos puntos). Al reintentar, conserva la misma clave, ruta, API key y cuerpo. Un replay no vuelve a cobrar. Lee el saldo antes de reintentar una respuesta ambigua.

Un lote admite hasta 50 entradas. product elige una de las operaciones que aparecen en el ejemplo. Debe haber saldo para todas las entradas válidas antes de empezar; solo se cobran resultados válidos completados. Las peticiones simultáneas comparten el saldo: si se agota antes del cargo final, la petición devuelve 429 sin cobrarla.

**Idempotency-Key**

```
8–128 ASCII: A–Z a–z 0–9 . _ : -
TTL: 24 h
```

**product**

```
phone-lookup
phone-risk
carrier-lookup
reverse-phone-lookup
phone-exposure
```

```curl
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v1/data/bulk-lookups' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"product":"phone-risk","inputs":[{"phone":"+12025550123","country":"US"}]}'
```

## Si algo falla

| HTTP | Interpretar el resultado |
| --- | --- |
| 401 | Falta la clave, el formato Bearer es incorrecto o la clave ha caducado o está revocada. Comprueba el header o genera una nueva clave desde tu cuenta. |
| 403 | Necesitas créditos: los 20 al mes que incluye una cuenta Pro activa o créditos comprados en tu cuenta. Una cuenta sin ninguno de los dos recibe 403 pro\_required. |
| 400 / 422 | Revisa el JSON, phone, country e Idempotency-Key. Los errores de validación no consumen créditos. |
| 409 | La clave de idempotencia ya se usó con otro cuerpo, o la petición sigue en curso. Para reintentar la misma operación, conserva su cuerpo y espera. |
| 429 | Se agotaron los créditos o se alcanzó el límite de peticiones. Consulta /account y X-RateLimit-Remaining. Respeta Retry-After cuando exista. ai\_busy indica que la IA está ocupada: la petición no se cobra; reintenta tras Retry-After. |
| 500 / 503 | El servicio o proveedor no está disponible, o la beta está desactivada. Espera y reintenta con la misma Idempotency-Key; evita bucles de reintentos inmediatos. tool\_warming indica que la tool aún se está iniciando: la petición no se cobra; reintenta tras Retry-After. |

## Guías relacionadas

- [Inteligencia telefónica](../llamadas-y-numeros/inteligencia-telefonica.md)
- [Riesgo telefónico](../llamadas-y-numeros/riesgo-telefonico.md)
- [Consultar operador](../llamadas-y-numeros/consultar-operador.md)
- [¿Se ha filtrado mi número?](../llamadas-y-numeros/se-ha-filtrado-mi-numero.md)
- [Búsqueda inversa de empresa verificada](../llamadas-y-numeros/busqueda-inversa-de-empresa-verificada.md)
