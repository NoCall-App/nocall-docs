# Prefijos

> Página original: [nocall.io/es/documentacion/prefijos](https://nocall.io/es/documentacion/prefijos) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/prefijos)**

## Para qué sirve

Abre el directorio de la edición elegida, selecciona una categoría y abre una ficha para consultar sus datos. Los recuentos describen los datos disponibles en NoCall, no todas las llamadas del país. Un dato ausente no demuestra que un número sea seguro.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

## Cómo usarlo

1. Selecciona la edición del país, abre la categoría o fila que te interesa y consulta los detalles disponibles.
2. Número o prefijo
3. Zona

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+34 · 91
```

## Interpretar el resultado

Los móviles no están ligados a una zona: el prefijo solo indica que es una línea móvil.

Este rango no está ligado a una zona geográfica.

## Limitaciones

> [!WARNING]
> Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

Solo formatos y prefijos compatibles. No confirman la ubicación, el titular ni si el número está activo. Algunos prefijos se comparten.

## Si algo falla

Este prefijo no está en el plan de numeración publicado del país de esta edición.

Ahora no podemos leer el plan de numeración de este país, así que solo podemos decirte el tipo de línea, no la zona.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Rangos de numeración publicados de un país, filtrables por clase de servicio, clase de coste y prefijo, paginados. FR, DK, HK y SG no tienen plan publicado (422 con el código de detalle no\_numbering\_plan); CA devuelve el plan NANP compartido.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/prefix-directory
POST https://api.nocall.io/v2/tools  {"tool":"prefix-directory","country":"ES","serviceClass":"premium","page":1,"limit":3}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |
| serviceClass | "geographic" \| "mobile" \| "personal" \| "toll\_free" \| "shared\_cost" \| "premium" \| "mass\_call" \| "nomadic" \| "m2m" \| "internet" \| "short\_code" \| "global\_service" \| "other" | No | Solo rangos de esta clase de servicio. |
| costClass | "free" \| "standard" \| "shared" \| "premium" \| "variable" \| "unknown" | No | Solo rangos de esta clase de coste. |
| query | string (1–20) | No | Solo rangos cuyo prefijo empiece por estos dígitos. |
| page | integer (1–10000) | No (por defecto: 1) | Número de página, empezando por 1. |
| limit | integer (1–100) | No (por defecto: 50) | Resultados por página. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/prefix-directory' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"country":"ES","serviceClass":"premium","page":1,"limit":3}'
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
    'https://api.nocall.io/v2/prefix-directory',
    method='POST',
    data=json.dumps({'country': 'ES', 'serviceClass': 'premium', 'page': 1, 'limit': 3}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/prefix-directory', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ country: 'ES', serviceClass: 'premium', page: 1, limit: 3 }),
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
    "tool": "prefix-directory",
    "result": {
      "countryCode": "ES",
      "callingCode": "34",
      "planVersion": "ES-2021-02-18.review-2026-08-09",
      "total": 3,
      "page": 1,
      "limit": 3,
      "hasMore": false,
      "rows": [
        {
          "prefix": "803",
          "serviceClass": "premium",
          "costClass": "premium",
          "geography": null,
          "indexable": true,
          "source": "es-ministry-pnn-2021-02-18"
        },
        {
          "prefix": "806",
          "serviceClass": "premium",
          "costClass": "premium",
          "geography": null,
          "indexable": true,
          "source": "es-ministry-pnn-2021-02-18"
        },
        {
          "prefix": "807",
          "serviceClass": "premium",
          "costClass": "premium",
          "geography": null,
          "indexable": true,
          "source": "es-ministry-pnn-2021-02-18"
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

### Campos del resultado (data.result)

| Campo | Tipo | Descripción |
| --- | --- | --- |
| countryCode | string | País del plan de numeración. |
| callingCode | string | Código internacional de llamada del país. |
| planVersion | string | Versión del plan de numeración. |
| total | integer | Número total de filas que coinciden. |
| page | integer | Página actual. |
| limit | integer | Filas por página. |
| hasMore | boolean | Si quedan más filas después de esta página. |
| rows | array\<object> | Rangos de numeración de esta página: prefijo, clase de servicio, clase de coste, zona geográfica y fuente. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿De dónde es este prefijo?](../llamadas-y-numeros/de-donde-es-este-prefijo.md)
- [Códigos internacionales](codigos-internacionales.md)
