# ¿Llamo al número de este mensaje?

> Página original: [nocall.io/es/documentacion/llamo-al-número-de-este-mensaje](https://nocall.io/es/documentacion/llamo-al-n%C3%BAmero-de-este-mensaje) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Encuentra en el texto los números válidos de cualquier país, con o sin prefijo internacional (los que no lo llevan se leen como números de esta edición), y comprueba con los planes de numeración publicados si son de tarificación especial, de coste compartido, gratuitos, de otro país o de una red por satélite, y si su prefijo aparece en estafas de llamada perdida. Comprueba hasta 10 números por mensaje.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/llamar-numero-del-mensaje)**

## Para qué sirve

Pega un SMS, un email o una carta que te pide llamar a un número y comprueba antes si es de tarificación especial, de otro país o de una red por satélite.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Muchas estafas no traen un enlace: te piden que llames tú («llame para cancelar el cargo», «contacte con el departamento de seguridad»). Pega el mensaje y comprobamos cada número antes de que marques.

## Cómo usarlo

1. Mensaje con el número
2. Comprobar números
3. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
Your account is locked, call +44 1632 960123
```

## Interpretar el resultado

No llames a este número: El mensaje te lleva a un número caro o de un origen típico de estafas. Si dice ser de una empresa o de un organismo, busca su teléfono en su web oficial, en tu contrato o en tu tarjeta, y llama a ese.

Comprueba antes de llamar: Es un número de otro país o de coste compartido: llamar puede costar más de lo normal, y un mensaje que te pide llamar a un número extranjero merece desconfianza.

Ningún número caro ni de un origen sospechoso: Eso no prueba que el mensaje sea real: un estafador también puede usar un número normal o gratuito. Si dice ser de una empresa, llama al teléfono de su web oficial, no al del mensaje.

## Limitaciones

> [!WARNING]
> El texto se procesa en el servidor de NoCall solo para encontrar los números y no se guarda. Es información orientativa de los planes de numeración publicados: describe el tipo de número, nunca a la persona o la empresa que lo usa.

## Si algo falla

No hemos encontrado ningún número de teléfono válido en el texto. Si está incompleto o mal escrito, búscalo en NoCall tal y como aparece.

El texto es demasiado largo: pega como máximo 2000 caracteres.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Todos los números de teléfono válidos de un SMS, un email o una carta pegados (hasta 10), con su tipo, lo que cuesta llamar, si son de otro país y su veredicto de wangiri, además de señales como una petición de llamar o un código de desvío. No se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/callback-number
POST https://api.nocall.io/v2/tools  {"tool":"callback-number","text":"Your account is locked. Call us now on 0909 879 0000 or +216 71 123 456","country":"GB"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| text | string (1–2000) | Sí | El SMS, email o carta pegados, hasta 2000 caracteres. Los números escritos sin + ni 00 se leen como números nacionales de country. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/callback-number' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"text":"Your account is locked. Call us now on 0909 879 0000 or +216 71 123 456","country":"GB"}'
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
    'https://api.nocall.io/v2/callback-number',
    method='POST',
    data=json.dumps({'text': 'Your account is locked. Call us now on 0909 879 0000 or +216 71 123 456', 'country': 'GB'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/callback-number', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ text: 'Your account is locked. Call us now on 0909 879 0000 or +216 71 123 456', country: 'GB' }),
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
    "tool": "callback-number",
    "result": {
      "numbers": [
        {
          "e164": "+449098790000",
          "country": "GB",
          "type": "premium_rate",
          "category": "premium",
          "risk": "high",
          "international": false,
          "wangiri": null
        },
        {
          "e164": "+21671123456",
          "country": "TN",
          "type": "fixed_line",
          "category": "wangiri",
          "risk": "high",
          "international": true,
          "wangiri": "listed"
        }
      ],
      "signals": [
        "asks_to_call",
        "premium_number",
        "wangiri_country",
        "international_number"
      ],
      "attention": true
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
| numbers | array\<object> | Los números válidos encontrados, en orden y una vez cada uno: e164, country, type, category y risk (como los devuelve premium-rate), international y el veredicto de wangiri de un número extranjero. |
| signals | array\<"asks\_to\_call" \| "premium\_number" \| "satellite\_number" \| "wangiri\_country" \| "international\_number" \| "dial\_code\_in\_text" \| "too\_many\_numbers"> | asks\_to\_call, premium\_number, satellite\_number, wangiri\_country, international\_number, dial\_code\_in\_text o too\_many\_numbers. |
| attention | boolean | Si el contenido merece una revisión más detenida. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Por qué un estafador quiere que le llame yo?**

Porque así la llamada parece idea tuya y confías más. Un falso servicio de atención al cliente te pide datos, un código o que instales una aplicación. Además, algunos de esos números cobran la llamada como tarificación especial.

**El mensaje dice ser de mi banco. ¿A qué número llamo?**

Al que aparece en el dorso de tu tarjeta, en la app del banco o en su web oficial, escribiendo tú la dirección. Nunca al que trae el mensaje.

**¿Y si el número es gratuito o de mi país?**

No te costará más que una llamada normal (o nada, si es gratuito), pero el riesgo sigue: muchas estafas de «cancela tu suscripción» usan números gratuitos o normales. Comprueba siempre el número en la web oficial de la empresa.

## Guías relacionadas

- [¿Es un número de tarificación adicional?](../llamadas-y-numeros/es-un-numero-de-tarificacion-adicional.md)
- [Comprobador de wangiri: ¿esta llamada perdida es una estafa?](../llamadas-y-numeros/comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa.md)
- [¿Qué es el smishing?](que-es-el-smishing.md)
