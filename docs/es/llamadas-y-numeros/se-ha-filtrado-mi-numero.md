# ¿Se ha filtrado mi número?

> Página original: [nocall.io/es/documentacion/se-ha-filtrado-mi-número](https://nocall.io/es/documentacion/se-ha-filtrado-mi-n%C3%BAmero) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/mi-numero-en-peligro)**

## Para qué sirve

Comprueba si tu número aparece en filtraciones de datos conocidas. Solo mostramos la respuesta, nunca los detalles de la filtración.

## Requisitos

> [!WARNING]
> Plan de la herramienta: Pro

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Activa NoCall Pro para comprobar si tu número aparece en filtraciones de datos conocidas.

Introduce el número completo con su código internacional. Para un número nacional, comprueba primero el país de la edición o del selector.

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

Tu número de teléfono está en peligro.

Tu número no aparece en filtraciones de datos conocidas.

## Limitaciones

> [!WARNING]
> Este resultado cubre filtraciones conocidas y no garantiza una seguridad total.

Solo mostramos el resultado. Nunca mostramos filtraciones, campos, fuentes ni datos expuestos.

## Si algo falla

Si la entrada no es válida, revisa el formato y el país. Ante un error de conexión, vuelve a intentarlo; respeta el tiempo de espera si se alcanza un límite.

Número de teléfono no válido

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

Has agotado las consultas de números de teléfono permitidas hoy. Vuelve a intentarlo mañana.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Indica si el número aparece en filtraciones de datos conocidas. Solo un booleano: sin nombres de filtraciones ni datos filtrados.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/phone-exposure
POST https://api.nocall.io/v2/tools  {"tool":"phone-exposure","phone":"+12025550123","country":"US"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono en formato E.164 (+34…) o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/phone-exposure' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+12025550123","country":"US"}'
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
    'https://api.nocall.io/v2/phone-exposure',
    method='POST',
    data=json.dumps({'phone': '+12025550123', 'country': 'US'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/phone-exposure', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '+12025550123', country: 'US' }),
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
    "tool": "phone-exposure",
    "result": {
      "atRisk": false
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
| atRisk | boolean | Si el número aparece en filtraciones de datos conocidas. Sin nombres de filtraciones ni datos filtrados. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [Riesgo telefónico](riesgo-telefonico.md)
- [Investigar un número con IA](investigar-un-numero-con-ia.md)
