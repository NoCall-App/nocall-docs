# ¿Es real este email?

> Página original: [nocall.io/es/documentacion/es-real-este-email](https://nocall.io/es/documentacion/es-real-este-email) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con emails de cualquier país y en cualquier idioma: lee la comprobación SPF, DKIM y DMARC que tu propio proveedor (Gmail, Outlook, Yahoo, iCloud y otros) anota en las cabeceras al recibir el mensaje, y revisa el nombre y el dominio del remitente con las reglas de marcas de NoCall de esta edición.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-real-este-email)**

## Para qué sirve

Pega las cabeceras de un email sospechoso y comprueba si tu propio proveedor de correo verificó el remitente (SPF, DKIM y DMARC), si el nombre suplanta a una marca y adónde van de verdad las respuestas.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Un email puede mostrar cualquier nombre en «De». Lo que no se falsifica tan fácilmente es lo que tu proveedor de correo comprueba al recibirlo. Pega aquí las cabeceras del mensaje y te decimos si el remitente es quien dice ser. No se envían ni se guardan.

## Cómo usarlo

1. Gmail: abre el email, pulsa los tres puntos y elige «Mostrar original». Copia todo el texto.
2. Outlook: abre el email, pulsa los tres puntos, «Ver» y «Ver origen del mensaje» o «Detalles del mensaje».
3. Apple Mail: abre el email y elige «Visualización», «Mensaje» y «Fuente original».
4. Yahoo Mail: abre el email, pulsa «Más» y «Ver mensaje sin formato».
5. Comprobar el remitente

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
From: "Bank" <[email protected]>
```

## Interpretar el resultado

No te fíes de este email: Tu proveedor no ha podido confirmar el remitente o el email suplanta a una marca. No pulses enlaces, no descargues adjuntos y no respondas. Si dice ser de una empresa, entra en su web o en su app escribiendo tú la dirección.

Revisa este email con cuidado: El remitente está verificado, pero hay detalles que conviene mirar antes de responder o pulsar un enlace.

El remitente está verificado: Tu proveedor de correo comprobó que el email viene del dominio que aparece en «De». Eso no garantiza que el contenido sea legítimo: desconfía igualmente si te pide datos o pagos.

## Limitaciones

> [!WARNING]
> Se comprueba en tu navegador: las cabeceras no se envían ni se guardan, y el resultado solo muestra dominios, nunca direcciones completas.

## Si algo falla

No encontramos cabeceras de email en el texto. Copia el mensaje original completo, no solo el cuerpo.

Las cabeceras no tienen remitente (From). Copia el mensaje original completo.

Las cabeceras son demasiado largas para comprobarlas (como máximo 64 KB).

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Si el proveedor que recibió un email lo autenticó (SPF, DKIM y DMARC de la Authentication-Results superior) y las señales del remitente: una marca en el nombre visible, dominios gratuitos o que imitan a otros, respuestas a otro dominio. Solo dominios; no se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/email-headers
POST https://api.nocall.io/v2/tools  {"tool":"email-headers","headers":"Delivered-To: [email protected]\nReceived: from mail.bank.example (mail.bank.example [192.0.2.10]) by mx.google.com with ESMTPS id x1 for <[email protected]>; Tue, 27 Oct 2026 09:00:00 -0700\nAuthentication-Results: mx.google.com; dkim=pass [email protected] header.s=s1; spf=pass (google.com: domain of [email protected] designates 192.0.2.10 as permitted sender) [email protected]; dmarc=pass (p=REJECT sp=REJECT dis=NONE) header.from=bank.example\nFrom: \"Bank Alerts\" <[email protected]>\nReply-To: [email protected]\nSubject: Your statement is ready\nMessage-ID: <[email protected]>","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| headers | string (1–65536) | Sí | Las cabeceras originales del email («Mostrar original»), hasta 64 KB; lo que va después de la primera línea en blanco se ignora. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/email-headers' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"headers":"Delivered-To: [email protected]\nReceived: from mail.bank.example (mail.bank.example [192.0.2.10]) by mx.google.com with ESMTPS id x1 for <[email protected]>; Tue, 27 Oct 2026 09:00:00 -0700\nAuthentication-Results: mx.google.com; dkim=pass [email protected] header.s=s1; spf=pass (google.com: domain of [email protected] designates 192.0.2.10 as permitted sender) [email protected]; dmarc=pass (p=REJECT sp=REJECT dis=NONE) header.from=bank.example\nFrom: \"Bank Alerts\" <[email protected]>\nReply-To: [email protected]\nSubject: Your statement is ready\nMessage-ID: <[email protected]>","country":"ES"}'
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
    'https://api.nocall.io/v2/email-headers',
    method='POST',
    data=json.dumps({'headers': 'Delivered-To: [email protected]\nReceived: from mail.bank.example (mail.bank.example [192.0.2.10]) by mx.google.com with ESMTPS id x1 for <[email protected]>; Tue, 27 Oct 2026 09:00:00 -0700\nAuthentication-Results: mx.google.com; dkim=pass [email protected] header.s=s1; spf=pass (google.com: domain of [email protected] designates 192.0.2.10 as permitted sender) [email protected]; dmarc=pass (p=REJECT sp=REJECT dis=NONE) header.from=bank.example\nFrom: "Bank Alerts" <[email protected]>\nReply-To: [email protected]\nSubject: Your statement is ready\nMessage-ID: <[email protected]>', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/email-headers', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ headers: 'Delivered-To: [email protected]\nReceived: from mail.bank.example (mail.bank.example [192.0.2.10]) by mx.google.com with ESMTPS id x1 for <[email protected]>; Tue, 27 Oct 2026 09:00:00 -0700\nAuthentication-Results: mx.google.com; dkim=pass [email protected] header.s=s1; spf=pass (google.com: domain of [email protected] designates 192.0.2.10 as permitted sender) [email protected]; dmarc=pass (p=REJECT sp=REJECT dis=NONE) header.from=bank.example\nFrom: "Bank Alerts" <[email protected]>\nReply-To: [email protected]\nSubject: Your statement is ready\nMessage-ID: <[email protected]>', country: 'ES' }),
});
const result = await response.json();
if (!response.ok) throw new Error(result.error?.code ?? 'request_failed');
console.log(result.data.result, result.meta.unitsCharged);
```

**Ejemplo de respuesta (200)**

Este es el ejemplo documentado en la referencia de la API. Las consultas usan un número ficticio, y los agregados y las respuestas de IA muestran la estructura del resultado, no datos reales.

```json
{
  "data": {
    "tool": "email-headers",
    "result": {
      "fromDomain": "bank.example",
      "fromDomainAscii": "bank.example",
      "displayName": "Bank Alerts",
      "replyToDomain": "other.example",
      "returnPathDomain": null,
      "senderDomain": null,
      "subject": "Your statement is ready",
      "auth": {
        "provider": "mx.google.com",
        "source": "authentication_results",
        "spf": "pass",
        "spfDomain": "bank.example",
        "dkim": "pass",
        "dkimDomains": [
          "bank.example"
        ],
        "dmarc": "pass",
        "dmarcDomain": "bank.example",
        "compauth": null,
        "aligned": true
      },
      "authenticated": true,
      "brand": null,
      "official": false,
      "freeMail": false,
      "signals": [
        "reply_to_mismatch"
      ],
      "attention": true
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

### Campos del resultado (data.result)

| Campo | Tipo | Descripción |
| --- | --- | --- |
| fromDomain | string | El dominio de From en Unicode; nunca una dirección completa. |
| fromDomainAscii | string | El dominio de From tal como lo ven los servidores de correo (punycode). |
| displayName | string \| null | El nombre visible, con cualquier parte local de email y dirección IP sustituida por …, o null. |
| replyToDomain | string \| null | El dominio al que van las respuestas, o null. |
| returnPathDomain | string \| null | El dominio al que van los avisos de entrega, o null. |
| senderDomain | string \| null | El dominio del campo Sender, o null. |
| subject | string \| null | El asunto descodificado, con las partes locales y las direcciones IP sustituidas por …, o null. |
| auth | object | Los resultados del proveedor: provider, source, spf, dkim y dmarc (pass, fail, softfail, neutral, none, temperror, permerror o policy) con sus dominios, compauth y si están alineados con el dominio de From. |
| authenticated | boolean | Si el proveedor verificó que el email viene del dominio de From (DMARC correcto o una firma DKIM alineada correcta). |
| brand | string \| null | La marca que se nombra en el nombre visible o en el asunto, o null. |
| official | boolean | Si el host es un dominio oficial de una marca o de la Administración. |
| freeMail | boolean | Si el dominio de From es un servicio de correo gratuito en el que cualquiera puede darse de alta. |
| signals | array\<string (enum, 15)> | no\_auth\_results, dmarc\_fail, dmarc\_none, spf\_fail, dkim\_fail, dkim\_unaligned, return\_path\_mismatch, reply\_to\_mismatch, display\_name\_brand, display\_name\_address, free\_mail\_brand, lookalike\_domain, suspicious\_domain, risky\_tld o multiple\_from. |
| attention | boolean | Si el contenido merece una revisión más detenida. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué son SPF, DKIM y DMARC?**

Son las comprobaciones que hace tu proveedor de correo al recibir un email: SPF mira si el servidor que lo envió está autorizado, DKIM comprueba una firma del dominio y DMARC confirma que todo encaja con el dominio que ves en «De». Si DMARC falla, el remitente es falso.

**Si el remitente está verificado, ¿el email es seguro?**

No siempre. Verificado significa que viene de ese dominio, pero un estafador puede usar un dominio propio parecido al de una marca o una cuenta robada. Mira también el dominio que aparece y desconfía de cualquier petición de datos o pagos.

**¿Por qué no basta con mirar el nombre del remitente?**

Porque el nombre que se muestra lo escribe quien envía el email y puede poner cualquier cosa, incluso el nombre de tu banco o una dirección falsa entre comillas. Lo que cuenta es el dominio verificado.

## Guías relacionadas

- [Herramientas de seguridad](herramientas-de-seguridad.md)
- [Comprobar un enlace](comprobar-un-enlace.md)
- [¿Es seguro este código QR?](es-seguro-este-codigo-qr.md)
