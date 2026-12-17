# Tendencias

> Página original: [nocall.io/es/documentacion/tendencias](https://nocall.io/es/documentacion/tendencias) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/tendencias)**

## Para qué sirve

Abre el directorio de la edición elegida, selecciona una categoría y abre una ficha para consultar sus datos. Los recuentos describen los datos disponibles en NoCall, no todas las llamadas del país. Un dato ausente no demuestra que un número sea seguro.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

## Cómo usarlo

1. Selecciona la edición del país, abre la categoría o fila que te interesa y consulta los detalles disponibles.
2. Tendencias
3. Categoría

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+44 1632 960123
```

## Interpretar el resultado

Información basada en reportes de la comunidad y análisis automatizado. Puede contener errores o estar desactualizada; no constituye asesoramiento legal ni una acusación verificada contra el titular del número.

## Limitaciones

> [!WARNING]
> Información basada en reportes de la comunidad y análisis automatizado. Puede contener errores o estar desactualizada; no constituye asesoramiento legal ni una acusación verificada contra el titular del número.

## Si algo falla

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Agregados detallados de un país: totales, actividad de 24 h, categorías, tipos de número y operadores (solo ES), prefijos, tendencias de búsqueda, regiones, empresas suplantadas y desgloses de la IA. Sin números de teléfono. Un país que aún no está listo devuelve 503 tool\_warming.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/trends
POST https://api.nocall.io/v2/tools  {"tool":"trends","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/trends' \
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
    'https://api.nocall.io/v2/trends',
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

const response = await fetch('https://api.nocall.io/v2/trends', {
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
    "tool": "trends",
    "result": {
      "totals": {
        "blockedNumbers": 0,
        "reports": 0,
        "comments": 0,
        "aiAnalyzed": 0
      },
      "activity24h": {
        "blockedNumbers": 0,
        "reports": 0,
        "comments": 0
      },
      "verification": {
        "verifiedBlocked": 0,
        "unverifiedBlocked": 0
      },
      "freshness": {
        "blockedNumbers": null,
        "reports": null,
        "comments": null,
        "aiAnalyzed": null
      },
      "categoryDistribution": [],
      "phoneTypes": [],
      "growthTimeline": [],
      "topPrefixes": [],
      "searchTrends": [],
      "communityDistribution": [],
      "impersonationRanking": [],
      "aiBreakdown": {
        "dangerLevels": [],
        "sectors": [],
        "tactics": [],
        "purposes": []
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
| totals | object | Totales históricos: números bloqueados, denuncias, comentarios y análisis de IA. |
| activity24h | object | Números bloqueados, denuncias y comentarios de las últimas 24 horas. |
| verification | object | Números bloqueados verificados y sin verificar. |
| freshness | object | Cuándo se actualizó por última vez cada conjunto de datos, o null. |
| categoryDistribution | array\<object> | Denuncias por categoría. |
| phoneTypes | array\<object> | Denuncias por tipo de número. Solo para ES; una lista vacía en los demás países. |
| topOperators | array\<object> | Operadores con más denuncias. Solo para ES mientras el desglose por operador esté activado; si no, el campo se omite. |
| growthTimeline | array\<object> | Denuncias por semana. |
| topPrefixes | array\<object> | Prefijos más denunciados. |
| searchTrends | array\<object> | Búsquedas por día. |
| communityDistribution | array\<object> | Denuncias por región. |
| impersonationRanking | array\<object> | Empresas más suplantadas. |
| aiBreakdown | object | Desglose de los análisis de IA: niveles de peligro, sectores, tácticas y finalidades. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [Números spam](numeros-spam.md)
- [Campañas de SMS fraudulentos](../sms-y-mensajes/campanas-de-sms-fraudulentos.md)
