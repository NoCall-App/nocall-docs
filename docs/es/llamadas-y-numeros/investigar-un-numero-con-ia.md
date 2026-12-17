# Investigar un número con IA

> Página original: [nocall.io/es/documentacion/investigar-un-número-con-ia](https://nocall.io/es/documentacion/investigar-un-n%C3%BAmero-con-ia) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/herramientas)**

## Para qué sirve

Buscamos en la web en tiempo real qué se sabe de un número y lo resumimos con IA, con sus fuentes. Es una función de NoCall Pro.

## Requisitos

> [!WARNING]
> Plan de la herramienta: Pro

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Activa NoCall Pro para investigar cualquier número en la web con IA y ver sus fuentes.

## Cómo usarlo

1. Abrir herramienta
2. Introduce el número completo con su código internacional. Para un número nacional, comprueba primero el país de la edición o del selector.
3. Comprobar
4. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+44 1632 960123
```

## Interpretar el resultado

Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

Investigación web

Información basada en reportes de la comunidad y análisis automatizado. Puede contener errores o estar desactualizada; no constituye asesoramiento legal ni una acusación verificada contra el titular del número.

## Limitaciones

> [!WARNING]
> Información basada en reportes de la comunidad y análisis automatizado. Puede contener errores o estar desactualizada; no constituye asesoramiento legal ni una acusación verificada contra el titular del número.

Solo mostramos datos técnicos revisados o públicos. Las identidades privadas y señales de protección permanecen ocultas.

## Si algo falla

Si la entrada no es válida, revisa el formato y el país. Ante un error de conexión, vuelve a intentarlo; respeta el tiempo de espera si se alcanza un límite.

Número de teléfono no válido

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

> [!NOTE]
> La respuesta procede de una investigación web con IA y se guarda en caché 30 días por número e idioma. Una respuesta en caché también cuesta 1 crédito.

Resumen de investigación web con IA sobre el número, con sus fuentes, en caché 30 días por número e idioma.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/number-research
POST https://api.nocall.io/v2/tools  {"tool":"number-research","phone":"+12025550123","country":"US","language":"en"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono en formato E.164 (+34…) o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |
| language | string (enum, 33) | No (por defecto: "en") | Idioma de la respuesta de la investigación. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/number-research' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+12025550123","country":"US","language":"en"}'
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
    'https://api.nocall.io/v2/number-research',
    method='POST',
    data=json.dumps({'phone': '+12025550123', 'country': 'US', 'language': 'en'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/number-research', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '+12025550123', country: 'US', language: 'en' }),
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
    "tool": "number-research",
    "result": {
      "answer": "No public business or report is associated with this number in the sources reviewed.",
      "sources": [],
      "countryCode": "US",
      "language": "en",
      "cached": false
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
| answer | string | Resumen de la investigación web con IA. |
| sources | array\<string> | URL de las fuentes utilizadas. |
| countryCode | string \| null | Código de país del número, o null. |
| language | string | Idioma de la respuesta. |
| cached | boolean | Si la respuesta procede de la caché de 30 días. Igualmente cuesta 1 crédito. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [Inteligencia telefónica](inteligencia-telefonica.md)
- [¿Quién me llama?](quien-me-llama.md)
