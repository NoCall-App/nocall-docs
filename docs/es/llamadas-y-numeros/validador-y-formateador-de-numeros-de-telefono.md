# Validador y formateador de números de teléfono

> Página original: [nocall.io/es/documentacion/validador-y-formateador-de-números-de-teléfono](https://nocall.io/es/documentacion/validador-y-formateador-de-n%C3%BAmeros-de-tel%C3%A9fono) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona para todos los países con los datos de planes de numeración de la librería de código abierto libphonenumber. Los números escritos sin + se leen como números del país de esta edición. NoCall añade el nuevo rango 400 de España y sus números de información telefónica 118xx, que la librería todavía no describe.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/de-donde-es-el-prefijo)**

## Para qué sirve

Comprueba si un número de teléfono es válido, si es móvil, fijo, gratuito o de tarificación adicional, y míralo en formato E.164, nacional e internacional.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Pega cualquier número de teléfono para comprobar si es válido, qué tipo de número es y cómo se escribe en formato E.164, nacional e internacional.

## Cómo usarlo

1. Abrir herramienta
2. Pega cualquier número de teléfono para comprobar si es válido, qué tipo de número es y cómo se escribe en formato E.164, nacional e internacional.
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

Es el estándar internacional para escribir un número: un signo más, el prefijo del país y el número nacional, sin espacios ni cero inicial. Las apps y los sistemas telefónicos lo usan para guardar números.

No. Válido significa que pertenece a un rango asignado en el plan de numeración. Si ese número concreto está activo hoy solo lo sabe el operador.

El tipo pertenece al rango, no a la línea, y se mantiene cuando el número se porta a otro operador. Los números de telefonía por internet pueden parecer fijos.

## Limitaciones

> [!WARNING]
> Funciona para todos los países con los datos de planes de numeración de la librería de código abierto libphonenumber. Los números escritos sin + se leen como números del país de esta edición. NoCall añade el nuevo rango 400 de España y sus números de información telefónica 118xx, que la librería todavía no describe.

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

Validez, posibilidad, tipo, país, prefijo internacional y E.164 según el plan de numeración. Cualquier entrada con forma de teléfono es un resultado correcto: se devuelve valid=false, nunca un error.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/number-validator
POST https://api.nocall.io/v2/tools  {"tool":"number-validator","phone":"+12025550123","country":"US"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono en formato E.164 (+34…) o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/number-validator' \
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
    'https://api.nocall.io/v2/number-validator',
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

const response = await fetch('https://api.nocall.io/v2/number-validator', {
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
    "tool": "number-validator",
    "result": {
      "valid": true,
      "possible": true,
      "country": "US",
      "callingCode": "1",
      "type": "fixed_line_or_mobile",
      "e164": "+12025550123"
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
| valid | boolean | Si el número es válido según el plan de numeración. false sigue siendo un resultado completado. |
| possible | boolean | Si el número tiene una longitud posible para el país. |
| country | string \| null | País del número (código ISO), o null si no se puede determinar. |
| callingCode | string \| null | Prefijo internacional del país del número, o null si se desconoce. |
| type | string (enum, 14) | Tipo de número según el plan de numeración, como mobile, fixed\_line, toll\_free o premium\_rate; unknown si no se puede clasificar. |
| e164 | string \| null | El número en formato E.164, o null si no se puede formatear. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es el formato E.164?**

Es el estándar internacional para escribir un número: un signo más, el prefijo del país y el número nacional, sin espacios ni cero inicial. Las apps y los sistemas telefónicos lo usan para guardar números.

**¿Que un número sea válido significa que está en uso?**

No. Válido significa que pertenece a un rango asignado en el plan de numeración. Si ese número concreto está activo hoy solo lo sabe el operador.

**¿Un número puede pasar de móvil a fijo?**

El tipo pertenece al rango, no a la línea, y se mantiene cuando el número se porta a otro operador. Los números de telefonía por internet pueden parecer fijos.

## Guías relacionadas

- [¿Cuánto cuesta devolver esta llamada?](cuanto-cuesta-devolver-esta-llamada.md)
- [¿Quién me llama?](quien-me-llama.md)
