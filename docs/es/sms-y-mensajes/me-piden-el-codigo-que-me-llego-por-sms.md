# ¿Me piden el código que me llegó por SMS?

> Página original: [nocall.io/es/documentacion/me-piden-el-código-que-me-llegó-por-sms](https://nocall.io/es/documentacion/me-piden-el-c%C3%B3digo-que-me-lleg%C3%B3-por-sms) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona igual en todos los países: la estafa es la misma sea cual sea el servicio.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/me-piden-codigo-sms)**

## Para qué sirve

Una comprobación rápida de las estafas del código de verificación: responde cuatro preguntas para saber si alguien intenta quedarse con tu WhatsApp, tu banco o tu app de pagos, y qué hacer.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Responde cuatro preguntas rápidas para saber si es una estafa y qué hacer. Tus respuestas no salen de tu navegador.

## Cómo usarlo

1. ¿Te ha llegado un código por SMS sin que lo pidieras? Un código que no has pedido significa que alguien ha intentado entrar o registrarse con tu número.
2. ¿Alguien te está pidiendo ese código? Por mensaje, por teléfono o por WhatsApp: un desconocido, un supuesto «servicio de atención al cliente», una empresa de paquetería o la cuenta de un amigo.
3. ¿El código es de WhatsApp, de tu banco o de una app de pagos? El SMS suele decir para qué servicio es.
4. ¿Ya has compartido el código? Lo has dicho en voz alta, lo has enviado en un mensaje o lo has escrito en una página que alguien te pasó.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
Tu código de verificación es 482913. No lo compartas con nadie.
```

## Interpretar el resultado

Actúa ya: alguien puede estar quedándose con tu cuenta: Con ese código, quien lo tenga puede entrar como si fueras tú o confirmar una operación en tu nombre. Haz esto ahora mismo:

Es una estafa: no compartas el código: Ninguna empresa, banco ni amigo necesita un código que te han enviado a ti. Quien te lo pide quiere usarlo para entrar en tu cuenta.

Alguien ha intentado usar tu número: Un código que no has pedido significa que alguien ha intentado entrar o registrarse con tu número. Por sí solo no es peligroso: sin el código no puede entrar.

Un código normal, pero guárdalo para ti: Si has pedido tú el código, es normal recibirlo. Úsalo solo en la app o la web donde lo pediste.

## Limitaciones

> [!WARNING]
> Los estafadores pueden hacer que un SMS muestre el nombre de una marca o el número de otra persona (spoofing), y el falso puede aparecer incluso en la misma conversación que los mensajes reales. Lo que delata a un SMS falso es adónde lleva su enlace.

Tus respuestas no salen de tu navegador.

## Si algo falla

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Qué hacer con un código de verificación que has recibido, a partir de cuatro respuestas de sí o no. Devuelve un veredicto, su gravedad y códigos de paso estables (never\_give\_payment\_codes va al final si el código es de WhatsApp, de un banco o de una app de pagos).

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-code
POST https://api.nocall.io/v2/tools  {"tool":"sms-code","unrequested":true,"asked":true,"sensitive":true,"shared":false}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| unrequested | boolean | Sí | Recibiste un código sin haberlo pedido. |
| asked | boolean | Sí | Alguien te está pidiendo el código. |
| sensitive | boolean | Sí | El código es de WhatsApp, de tu banco o de una app de pagos. |
| shared | boolean | Sí | Ya has compartido el código. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-code' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"unrequested":true,"asked":true,"sensitive":true,"shared":false}'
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
    'https://api.nocall.io/v2/sms-code',
    method='POST',
    data=json.dumps({'unrequested': True, 'asked': True, 'sensitive': True, 'shared': False}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-code', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ unrequested: true, asked: true, sensitive: true, shared: false }),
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
    "tool": "sms-code",
    "result": {
      "verdict": "asked",
      "severity": "high",
      "serviceRecoverySteps": false,
      "stepCodes": [
        "do_not_share_code",
        "stop_and_block_contact",
        "call_known_contact",
        "report_number",
        "never_give_payment_codes"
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
| verdict | "shared" \| "asked" \| "unrequested" \| "requested" | La situación más grave detectada en tus respuestas. |
| severity | "critical" \| "high" \| "low" \| "none" | Gravedad del veredicto: critical, high, low o none. |
| serviceRecoverySteps | boolean | Si los pasos de recuperación de la cuenta (WhatsApp, banco) van primero. |
| stepCodes | array\<string (enum, 14)> | Códigos estables de los pasos que seguir, en orden. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Para qué quiere alguien mi código de SMS?**

Muchos servicios envían un código por SMS para confirmar que el número de teléfono es tuyo. Quien tenga tu código puede entrar en tu WhatsApp o confirmar una operación en tu nombre.

**Un amigo me ha pedido un código por WhatsApp. ¿Es una estafa?**

Casi seguro: es una de las formas más habituales de robar cuentas de WhatsApp, y probablemente a tu amigo ya le han robado la suya. Llámale para comprobarlo y no envíes el código.

**He compartido el código. ¿Puedo recuperar mi WhatsApp?**

Normalmente, sí. Vuelve a registrar tu número en WhatsApp en tu móvil y escribe el código nuevo que recibas; así se cierra la sesión de la otra persona. Después, activa la verificación en dos pasos.

## Guías relacionadas

- [Comprobar si un SMS es una estafa](comprobar-si-un-sms-es-una-estafa.md)
- [Comprobar un enlace](../enlaces-webs-y-email/comprobar-un-enlace.md)
