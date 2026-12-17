# Códigos internacionales

> Página original: [nocall.io/es/documentacion/códigos-internacionales](https://nocall.io/es/documentacion/c%C3%B3digos-internacionales) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/codigos-internacionales)**

## Para qué sirve

Solo formatos y prefijos compatibles. No confirman la ubicación, el titular ni si el número está activo. Algunos prefijos se comparten.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

## Cómo usarlo

1. Selecciona la edición del país, abre la categoría o fila que te interesa y consulta los detalles disponibles.
2. Prefijos internacionales
3. País

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+1 · +44
```

## Interpretar el resultado

Solo formatos y prefijos compatibles. No confirman la ubicación, el titular ni si el número está activo. Algunos prefijos se comparten.

## Limitaciones

> [!WARNING]
> Solo formatos y prefijos compatibles. No confirman la ubicación, el titular ni si el número está activo. Algunos prefijos se comparten.

## Si algo falla

No se encontraron países

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Busca los prefijos telefónicos internacionales de la UIT por nombre, código ISO o prefijo, con nombres localizados. Las coincidencias exactas de prefijo e ISO aparecen primero.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/calling-codes
POST https://api.nocall.io/v2/tools  {"tool":"calling-codes","query":"216","language":"en"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| query | string (1–40) | No | Nombre de país, código ISO o código de llamada que buscar. |
| language | string (enum, 33) | No (por defecto: "en") | Idioma de los nombres de países. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/calling-codes' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"query":"216","language":"en"}'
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
    'https://api.nocall.io/v2/calling-codes',
    method='POST',
    data=json.dumps({'query': '216', 'language': 'en'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/calling-codes', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ query: '216', language: 'en' }),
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
    "tool": "calling-codes",
    "result": {
      "rows": [
        {
          "code": "216",
          "name": "Tunisia",
          "territories": [
            "Tunisia"
          ],
          "source": "itu-e164-nnp-2026-08-09"
        }
      ],
      "total": 1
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
| rows | array\<object> | Prefijos internacionales que coinciden, con su nombre localizado, territorios y fuente; las coincidencias exactas de prefijo e ISO aparecen primero. |
| total | integer | Número total de filas que coinciden. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [Formatos de teléfono](../llamadas-y-numeros/formatos-de-telefono.md)
- [Comprobador de wangiri: ¿esta llamada perdida es una estafa?](../llamadas-y-numeros/comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa.md)
