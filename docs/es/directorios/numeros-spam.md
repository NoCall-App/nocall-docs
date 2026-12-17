# Números spam

> Página original: [nocall.io/es/documentacion/números-spam](https://nocall.io/es/documentacion/n%C3%BAmeros-spam) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/numeros-spam)**

## Para qué sirve

Abre el directorio de la edición elegida, selecciona una categoría y abre una ficha para consultar sus datos. Los recuentos describen los datos disponibles en NoCall, no todas las llamadas del país. Un dato ausente no demuestra que un número sea seguro.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

## Cómo usarlo

1. Selecciona la edición del país, abre la categoría o fila que te interesa y consulta los detalles disponibles.
2. Categorías
3. Números más reportados

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+44 1632 960123
```

## Interpretar el resultado

Este número no figura en nuestra base de datos. Sé el primero en reportar.

Este número tiene reportes de llamadas no deseadas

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

Estadísticas públicas de spam de un país, o los números listados públicamente de una categoría, paginados. page × limit está limitado a 100.000 filas, como en el directorio público. Una caché fría devuelve 503 tool\_warming.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/spam-directory
POST https://api.nocall.io/v2/tools  {"tool":"spam-directory","country":"US","category":"SCAM","page":1,"limit":20}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |
| category | "TELEMARKETING" \| "SCAM" \| "DEBT" \| "HARASSMENT" \| "SURVEY" \| "SPAM" | No | Categoría de spam. Sin ella se devuelve el resumen del país y se ignoran page y limit. page × limit puede ser como máximo 100.000. |
| page | integer (1–10000) | No (por defecto: 1) | Número de página, empezando por 1. |
| limit | integer (1–50) | No (por defecto: 20) | Resultados por página. |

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

**Ejemplo de respuesta (200)**

Este es el ejemplo documentado en la referencia de la API. Las consultas usan un número ficticio, y los agregados y las respuestas de IA muestran la estructura del resultado, no datos reales.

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

### Campos del resultado (data.result)

| Campo | Tipo | Descripción |
| --- | --- | --- |
| view | "summary" \| "category" | "summary" sin categoría; "category" con una. |
| totals | object | Totales de números bloqueados, denuncias y comentarios. |
| categories | array\<object> | Número de denuncias por categoría. |
| topReported | array\<object> | Los 20 números más denunciados (vista de resumen), cada uno con la fecha de su última denuncia en ISO 8601 UTC, o null. |
| category | "TELEMARKETING" \| "SCAM" \| "DEBT" \| "HARASSMENT" \| "SURVEY" \| "SPAM" | La categoría mostrada (vista category). |
| total | integer | Número total de filas que coinciden. |
| page | integer | Página actual. |
| limit | integer | Filas por página. |
| hasMore | boolean | Si quedan más filas después de esta página. |
| rows | array\<object> | Números listados públicamente de la categoría en esta página, cada uno con su categoría y su número de denuncias aprobadas (vista de categoría). |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿Quién me llama?](../llamadas-y-numeros/quien-me-llama.md)
- [Riesgo telefónico](../llamadas-y-numeros/riesgo-telefonico.md)
