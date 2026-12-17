# Filtro antispam de SMS

> Página original: [nocall.io/es/documentacion/filtro-antispam-de-sms](https://nocall.io/es/documentacion/filtro-antispam-de-sms) · API · Pro · Actualizado 2026-10-28

**Cobertura:** iOS / Android

**[Abrir la herramienta en nocall.io](https://nocall.io/es/app)**

## Para qué sirve

En iPhone, activa NoCall como filtro de SMS en los ajustes de Mensajes del sistema y revisa los mensajes filtrados allí. La extensión no filtra iMessage. En Android, el analizador revisa el texto que tú compartes: no lee automáticamente el buzón ni cambia la entrega de SMS. La web no activa el filtro del teléfono.

## Requisitos

> [!WARNING]
> Plan de la herramienta: Gratis / Pro

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

En iPhone, activa NoCall como filtro de SMS en los ajustes de Mensajes del sistema y revisa los mensajes filtrados allí. La extensión no filtra iMessage. En Android, el analizador revisa el texto que tú compartes: no lee automáticamente el buzón ni cambia la entrega de SMS. La web no activa el filtro del teléfono.

## Cómo usarlo

1. Descargar App
2. En iPhone abre la activación de SMS de NoCall y sigue los pasos de Ajustes para seleccionar el filtro. En Android pega un mensaje en el analizador manual. Revisa las reglas y la sincronización en la app.
3. En iPhone, activa NoCall como filtro de SMS en los ajustes de Mensajes del sistema y revisa los mensajes filtrados allí. La extensión no filtra iMessage. En Android, el analizador revisa el texto que tú compartes: no lee automáticamente el buzón ni cambia la entrega de SMS. La web no activa el filtro del teléfono.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
DHL: Último aviso. Su paquete está bloqueado. Acción requerida en https://paquete.example
```

## Interpretar el resultado

Tiene algunas señales de estafa. No abras el enlace; comprueba la información directamente en la web o app oficial.

## Limitaciones

> [!WARNING]
> En iPhone, activa NoCall como filtro de SMS en los ajustes de Mensajes del sistema y revisa los mensajes filtrados allí. La extensión no filtra iMessage. En Android, el analizador revisa el texto que tú compartes: no lee automáticamente el buzón ni cambia la entrega de SMS. La web no activa el filtro del teléfono.

Resultado orientativo basado en señales automáticas, no en una verificación del remitente. Ningún resultado garantiza que un mensaje sea seguro.

## Si algo falla

En iPhone abre la activación de SMS de NoCall y sigue los pasos de Ajustes para seleccionar el filtro. En Android pega un mensaje en el analizador manual. Revisa las reglas y la sincronización en la app.

En iPhone, activa NoCall como filtro de SMS en los ajustes de Mensajes del sistema y revisa los mensajes filtrados allí. La extensión no filtra iMessage. En Android, el analizador revisa el texto que tú compartes: no lee automáticamente el buzón ni cambia la entrega de SMS. La web no activa el filtro del teléfono.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Versión, fuente y número de reglas del filtro de SMS "Base NoCall" del país. Solo recuentos, nunca las listas.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-filter
POST https://api.nocall.io/v2/tools  {"tool":"sms-filter","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| country | string (enum, 55) | No (por defecto: "ES") | País cuyo conjunto de reglas de SMS se usa. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-filter' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"country":"ES"}'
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
    'https://api.nocall.io/v2/sms-filter',
    method='POST',
    data=json.dumps({'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-filter', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ country: 'ES' }),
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
    "tool": "sms-filter",
    "result": {
      "country": "ES",
      "version": "2026-03-10",
      "updatedAt": "2026-03-10T00:00:00.000Z",
      "source": "default",
      "counts": {
        "riskKeywords": 27,
        "brandKeywords": 13,
        "trustedDomains": 20,
        "shortenerDomains": 10,
        "blockedKeywords": 0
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
| country | string | País del conjunto de reglas. |
| version | string | Versión del conjunto de reglas. |
| updatedAt | string \| null | Cuándo se actualizaron las reglas por última vez, o null. |
| source | "database" \| "legacy\_default" \| "default" \| "empty" | De dónde proceden las reglas. |
| counts | object | Número de reglas de cada lista. Las listas en sí nunca se devuelven. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [Comprobar si un SMS es una estafa](comprobar-si-un-sms-es-una-estafa.md)
- [¿Qué es el smishing?](que-es-el-smishing.md)
