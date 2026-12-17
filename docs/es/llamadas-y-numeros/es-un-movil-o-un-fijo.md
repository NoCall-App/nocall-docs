# ¿Es un móvil o un fijo?

> Página original: [nocall.io/es/documentacion/es-un-móvil-o-un-fijo](https://nocall.io/es/documentacion/es-un-m%C3%B3vil-o-un-fijo) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona para todos los países con los datos de planes de numeración de la librería de código abierto libphonenumber, más los rangos 400 y 118xx de España que añade NoCall. Los números escritos sin + se leen como números del país de esta edición.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/de-donde-es-el-prefijo)**

## Para qué sirve

Descubre si un número de teléfono es móvil, fijo, de telefonía por internet o de tarifa especial, según el plan de numeración oficial.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Escribe un número de teléfono para saber si es un móvil o un fijo, según el plan de numeración de su país.

## Cómo usarlo

1. Abrir herramienta
2. Escribe un número de teléfono para saber si es un móvil o un fijo, según el plan de numeración de su país.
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

Móvil: El número pertenece a un rango móvil. Los móviles no tienen zona y mantienen su rango cuando cambian de operador.

Fijo: El número pertenece a un rango de fijos, que suele estar ligado a una zona.

Fijo o móvil: En este país los fijos y los móviles comparten rangos, así que el número por sí solo no dice cuál es.

Telefonía por internet (VoIP): El número pertenece a un rango para llamadas por internet. Se puede usar desde cualquier lugar.

Número especial: No es ni un móvil ni un fijo normal: gratuito, tarifa especial, número personal o un servicio parecido.

No podemos saberlo: El número es válido, pero su plan no indica de qué tipo es.

## Limitaciones

> [!WARNING]
> Funciona para todos los países con los datos de planes de numeración de la librería de código abierto libphonenumber, más los rangos 400 y 118xx de España que añade NoCall. Los números escritos sin + se leen como números del país de esta edición.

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

Móvil, fijo, cualquiera de los dos, especial, VoIP o desconocido (lineKind), con el tipo del plan de numeración y la validez.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/line-type
POST https://api.nocall.io/v2/tools  {"tool":"line-type","phone":"+34600111222","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono en formato E.164 (+34…) o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/line-type' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+34600111222","country":"ES"}'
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
    'https://api.nocall.io/v2/line-type',
    method='POST',
    data=json.dumps({'phone': '+34600111222', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/line-type', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '+34600111222', country: 'ES' }),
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
    "tool": "line-type",
    "result": {
      "e164": "+34600111222",
      "valid": true,
      "type": "mobile",
      "lineKind": "mobile"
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
| e164 | string | El número en formato E.164, o null si no se puede formatear. |
| valid | boolean | Si el número es válido según el plan de numeración. false sigue siendo un resultado completado. |
| type | string (enum, 14) | Tipo de número según el plan de numeración, como mobile, fixed\_line, toll\_free o premium\_rate; unknown si no se puede clasificar. |
| lineKind | "mobile" \| "landline" \| "either" \| "special" \| "voip" \| "unknown" | Tipo de línea derivado del plan de numeración. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Se distingue un móvil de un fijo por sus primeras cifras?**

En muchos países, sí: cada tipo tiene sus propios rangos. En algunos, como Estados Unidos y Canadá, los móviles y los fijos comparten rangos y el número no lo indica.

**¿Cambia el tipo si el número se porta a otro operador?**

No. La portabilidad mantiene el número y su rango, así que un móvil sigue siendo un móvil. El operador puede ser distinto del que dio de alta el número.

## Guías relacionadas

- [¿Cuánto cuesta devolver esta llamada?](cuanto-cuesta-devolver-esta-llamada.md)
- [¿Quién me llama?](quien-me-llama.md)
