# ¿Dónde denuncio un SMS fraudulento?

> Página original: [nocall.io/es/documentacion/dónde-denuncio-un-sms-fraudulento](https://nocall.io/es/documentacion/d%C3%B3nde-denuncio-un-sms-fraudulento) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Un canal verificado para cada país en el que NoCall ha comprobado uno; consejos generales en el resto. Solo indicamos un canal, un teléfono o una web después de verificarlos.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/donde-denunciar-sms-fraudulento)**

## Para qué sirve

Dónde denunciar un SMS fraudulento en tu país, un texto de denuncia listo para copiar y cómo avisar a otras personas del número en NoCall.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

El canal de denuncia que hemos verificado para tu país, un texto que puedes copiar en tu denuncia y cómo avisar a otras personas del número.

## Cómo usarlo

1. El canal de denuncia que hemos verificado para tu país, un texto que puedes copiar en tu denuncia y cómo avisar a otras personas del número.
2. Si has perdido dinero o has dado datos de tu tarjeta o de tu banco, llama a tu banco ahora mismo y denúncialo a la policía.
3. Si escribiste contraseñas, cámbialas y activa la verificación en dos pasos.
4. Avisa a tu operadora del mensaje y del número desde el que llegó.
5. Denuncia el número en NoCall para avisar a otras personas.
6. Guarda una captura del mensaje y después bórralo.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
https://delivery.example/notice
```

## Interpretar el resultado

Un canal verificado para cada país en el que NoCall ha comprobado uno; consejos generales en el resto. Solo indicamos un canal, un teléfono o una web después de verificarlos.

## Limitaciones

> [!WARNING]
> Los estafadores pueden hacer que un SMS muestre el nombre de una marca o el número de otra persona (spoofing), y el falso puede aparecer incluso en la misma conversación que los mensajes reales. Lo que delata a un SMS falso es adónde lleva su enlace.

El texto de denuncia se crea en tu navegador: nada de lo que escribes se envía ni se guarda.

## Si algo falla

No hemos verificado un canal oficial para denunciar estafas telefónicas en tu país, así que no indicamos ninguno. Los pasos de abajo sirven en cualquier lugar.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Pasos para denunciar un SMS fraudulento, con los datos de la denuncia ordenados para copiarlos. Con country, channel es el organismo de denuncia verificado de ese país; sin country, o si no hay organismo verificado, channel es null.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-report
POST https://api.nocall.io/v2/tools  {"tool":"sms-report","sender":"Correos","tapped":false,"gaveData":false,"country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| sender | string (≤200) | No | Nombre o número del remitente, tal como aparece en el SMS. |
| received | string (≤200) | No | Cuándo recibiste el SMS, como texto libre. |
| link | string (≤200) | No | Enlace del mensaje. Nunca se abre. |
| tapped | boolean | No | Si pulsaste el enlace. |
| gaveData | boolean | No | Si introdujiste datos personales o bancarios. |
| country | string (enum, 56) | No | País cuyo organismo de denuncia verificado se devuelve en channel. Opcional: sin él, channel es null. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-report' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"sender":"Correos","tapped":false,"gaveData":false,"country":"ES"}'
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
    'https://api.nocall.io/v2/sms-report',
    method='POST',
    data=json.dumps({'sender': 'Correos', 'tapped': False, 'gaveData': False, 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-report', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ sender: 'Correos', tapped: false, gaveData: false, country: 'ES' }),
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
    "tool": "sms-report",
    "result": {
      "channel": {
        "name": "INCIBE",
        "fullName": "Instituto Nacional de Ciberseguridad de España",
        "url": "https://www.incibe.es/linea-de-ayuda-en-ciberseguridad",
        "phone": "017"
      },
      "verified": true,
      "stepCodes": [
        "contact_bank",
        "change_passwords",
        "tell_operator",
        "report_number",
        "keep_screenshot"
      ],
      "reportFields": {
        "sender": "Correos",
        "received": null,
        "link": null,
        "tapped": false,
        "gaveData": false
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
| channel | object \| null | El organismo de denuncia verificado de ese país, si se indica country y existe uno; si no, null. |
| verified | boolean | Si channel es un organismo de denuncia verificado. false cuando channel es null. |
| stepCodes | array\<"contact\_bank" \| "change\_passwords" \| "tell\_operator" \| "report\_number" \| "keep\_screenshot"> | Códigos de los cinco pasos generales aplicables en cualquier lugar, en orden. |
| reportFields | object | Tus respuestas, ordenadas para copiarlas en una denuncia. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Debo reenviar el SMS a alguien?**

Solo al canal que aparece aquí, o a tu banco o tu operadora si te lo piden. No se lo reenvíes a tus amigos: el enlace sigue siendo peligroso.

**¿Merece la pena denunciar si no he caído?**

Sí. Las denuncias ayudan a detectar antes una campaña, y en NoCall tu denuncia avisa a todo el que busque ese número.

**¿Por qué no indicáis un teléfono para mi país?**

Solo indicamos canales, teléfonos y webs que hemos verificado para cada país. Si no hemos verificado ninguno, lo decimos en lugar de adivinarlo.

## Guías relacionadas

- [Comprobar si un SMS es una estafa](comprobar-si-un-sms-es-una-estafa.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
