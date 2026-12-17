# ¿Quién me envía este SMS?

> Página original: [nocall.io/es/documentacion/quién-me-envía-este-sms](https://nocall.io/es/documentacion/qui%C3%A9n-me-env%C3%ADa-este-sms) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con remitentes de cualquier país. Los nombres se comparan con las marcas de las reglas de SMS de NoCall, que cubren las marcas que suplantan los estafadores en los países donde está NoCall.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/quien-me-envia-este-sms)**

## Para qué sirve

Escribe el remitente tal y como aparece en tu móvil (un nombre, un número corto o un número completo) para saber qué tipo de remitente es, si usa el nombre de una marca conocida y adónde llevan de verdad los enlaces de esa marca.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Escribe el remitente exactamente como lo muestra tu móvil: un nombre, un número corto o un número de teléfono completo. La comprobación se hace en tu navegador.

## Cómo usarlo

1. Escribe el remitente exactamente como lo muestra tu móvil: un nombre, un número corto o un número de teléfono completo. La comprobación se hace en tu navegador.
2. Comprobar

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
DEMO
```

## Interpretar el resultado

Un nombre de remitente que usa DEMO: Quien envía un SMS elige el nombre que se muestra, y los estafadores también usan el nombre de DEMO. Los datos de NoCall no recogen qué nombres de remitente usa DEMO, así que el nombre por sí solo no te dice si el mensaje es real.

Un nombre de remitente: El mensaje se envió con un nombre en lugar de un número. Las empresas usan nombres para sus mensajes automáticos, pero quien envía el SMS elige el nombre, así que se puede falsificar. No coincide con ninguna marca de las reglas de SMS de NoCall.

Un número corto: Los números cortos se usan para mensajes automáticos, avisos y suscripciones, y algunos de estos servicios son de pago. No respondas con palabras clave ni te des de alta en nada que no reconozcas.

Un número de teléfono normal: El mensaje llegó desde un número normal. Si dice ser de una empresa o de un organismo y te pide pulsar un enlace, llamar o pagar, extrema la precaución: las empresas suelen enviar sus mensajes masivos con un nombre o un número corto.

Un número de otro país (+44): El mensaje llegó desde un número extranjero. Si dice ser de una empresa o de un organismo de tu país, extrema la precaución y no devuelvas nunca la llamada.

## Limitaciones

> [!WARNING]
> Los estafadores pueden hacer que un SMS muestre el nombre de una marca o el número de otra persona (spoofing), y el falso puede aparecer incluso en la misma conversación que los mensajes reales. Lo que delata a un SMS falso es adónde lleva su enlace.

La comprobación se hace en tu navegador: el remitente que escribes no se envía ni se guarda.

## Si algo falla

Escribe el remitente tal y como aparece: un nombre, un número corto o un número de teléfono.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Clasifica un remitente de SMS: nombre de marca conocida, otro nombre (e imitación), código corto, número nacional o internacional.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-sender
POST https://api.nocall.io/v2/tools  {"tool":"sms-sender","sender":"Correos","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| sender | string (1–40) | Sí | Nombre o número del remitente que se va a clasificar. |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-sender' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"sender":"Correos","country":"ES"}'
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
    'https://api.nocall.io/v2/sms-sender',
    method='POST',
    data=json.dumps({'sender': 'Correos', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-sender', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ sender: 'Correos', country: 'ES' }),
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
    "tool": "sms-sender",
    "result": {
      "kind": "brandName",
      "tooLong": false,
      "brand": {
        "name": "Correos",
        "keys": [
          "correos"
        ],
        "officialDomains": [
          "correos.es",
          "correos.com",
          "correosexpress.com"
        ]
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

### Campos del resultado (data.result)

| Campo | Tipo | Descripción |
| --- | --- | --- |
| kind | "brandName" \| "name" \| "shortCode" \| "nationalNumber" \| "internationalNumber" | Qué tipo de remitente es. |
| tooLong | boolean | Si el nombre supera la longitud permitida para un ID de remitente alfanumérico de SMS. |
| brand | object \| null | La marca conocida con sus dominios oficiales, o null. |
| lookalike | boolean | Si el nombre imita a una marca conocida. |
| digits | string | Dígitos del número del remitente. |
| code | string | Código internacional de llamada del remitente. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Puede un estafador enviar un SMS con el nombre de un banco?**

Sí. Quien envía el mensaje elige el nombre del remitente, así que se puede falsificar (spoofing). Por eso importa más el enlace del mensaje que el nombre.

**¿Por qué el SMS falso apareció en la misma conversación que los mensajes reales?**

El móvil agrupa los mensajes por nombre de remitente. Si un estafador usa el mismo nombre, el falso cae en la misma conversación, y así parece más creíble.

**¿Un mensaje desde un móvil normal es siempre una estafa?**

No, pero un mensaje que dice ser de una empresa o de un organismo y llega desde un número normal merece más precaución. Busca el número en NoCall y nunca uses el enlace para comprobarlo.

## Guías relacionadas

- [Comprobar si un SMS es una estafa](comprobar-si-un-sms-es-una-estafa.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
