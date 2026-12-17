# ¿De dónde es este prefijo?

> Página original: [nocall.io/es/documentacion/de-dónde-es-este-prefijo](https://nocall.io/es/documentacion/de-d%C3%B3nde-es-este-prefijo) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/de-donde-es-el-prefijo)**

## Para qué sirve

Escribe un número o un prefijo para ver a qué provincia, ciudad o zona pertenece, qué tipo de línea es y cuánto cuesta llamar.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Escribe un número de teléfono o solo sus primeras cifras. Lo buscamos en el plan de numeración oficial y te decimos a qué zona pertenece, qué tipo de línea es y cuánto suele costar llamar.

## Cómo usarlo

1. Abrir herramienta
2. Escribe un número de teléfono o solo sus primeras cifras. Lo buscamos en el plan de numeración oficial y te decimos a qué zona pertenece, qué tipo de línea es y cuánto suele costar llamar.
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

No. Te dice la zona a la que se asignó el número. Los fijos se pueden trasladar a otro sitio y los números de telefonía por internet se pueden usar desde cualquier lugar, así que es una pista, no una ubicación.

Los rangos móviles son nacionales: las primeras cifras solo indican que es una línea móvil, no dónde se dio de alta ni qué operador la tiene hoy.

Sí. Procede del plan de numeración que publica el regulador del país o la ITU, y se actualiza cuando el plan cambia.

## Limitaciones

> [!WARNING]
> Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

Información orientativa de los planes de numeración publicados. Describe el tipo de número, nunca a la persona o empresa que hay detrás.

## Si algo falla

Si la entrada no es válida, revisa el formato y el país. Ante un error de conexión, vuelve a intentarlo; respeta el tiempo de espera si se alcanza un límite.

Escribe un número de teléfono o un prefijo válido.

No hemos podido comprobarlo ahora. Vuelve a intentarlo en un momento.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

A qué corresponde un prefijo o número: un rango de numeración exacto, hasta 8 sugerencias, un código extranjero o ninguna coincidencia.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/prefix-origin
POST https://api.nocall.io/v2/tools  {"tool":"prefix-origin","phone":"910","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono o prefijo, en formato E.164 o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/prefix-origin' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"910","country":"ES"}'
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
    'https://api.nocall.io/v2/prefix-origin',
    method='POST',
    data=json.dumps({'phone': '910', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/prefix-origin', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '910', country: 'ES' }),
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
    "tool": "prefix-origin",
    "result": {
      "kind": "match",
      "national": "910",
      "row": {
        "prefix": "910",
        "serviceClass": "geographic",
        "costClass": "standard",
        "geography": "Madrid",
        "indexable": true
      },
      "complete": false,
      "planLoaded": true,
      "numberType": null,
      "foreignCode": null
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
| kind | "foreign" \| "match" \| "suggestions" \| "no\_match" | Qué tipo de remitente es. |
| planLoaded | boolean | Si el plan de numeración del país está disponible. |
| numberType | string (enum, 14) \| null | Tipo de número según el plan de numeración, o null. |
| foreignCode | string \| null | Código de llamada extranjero encontrado en la entrada, o null. |
| national | string | Dígitos nacionales de la entrada que se han buscado. |
| row | object | El rango de numeración que coincide: prefijo, clase de servicio, clase de coste y zona geográfica. |
| complete | boolean | Si la entrada ya es un número completo y válido del país, y no solo un prefijo. |
| rows | array\<object> | Hasta 8 rangos de numeración a los que puede pertenecer la entrada. |
| factsType | "mobile" \| "landline" \| "toll\_free" \| "premium" \| null | Si ningún rango coincide, el tipo que sugieren las reglas de numeración del país (mobile, landline, toll\_free o premium), o null. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Un prefijo me dice dónde está quien llama?**

No. Te dice la zona a la que se asignó el número. Los fijos se pueden trasladar a otro sitio y los números de telefonía por internet se pueden usar desde cualquier lugar, así que es una pista, no una ubicación.

**¿Por qué un móvil no tiene zona?**

Los rangos móviles son nacionales: las primeras cifras solo indican que es una línea móvil, no dónde se dio de alta ni qué operador la tiene hoy.

**¿La información es oficial?**

Sí. Procede del plan de numeración que publica el regulador del país o la ITU, y se actualiza cuando el plan cambia.

## Guías relacionadas

- [¿Cuánto cuesta devolver esta llamada?](cuanto-cuesta-devolver-esta-llamada.md)
- [¿Quién me llama?](quien-me-llama.md)
