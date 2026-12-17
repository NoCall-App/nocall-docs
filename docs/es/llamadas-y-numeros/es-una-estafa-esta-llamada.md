# ¿Es una estafa esta llamada?

> Página original: [nocall.io/es/documentacion/es-una-estafa-esta-llamada](https://nocall.io/es/documentacion/es-una-estafa-esta-llamada) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las preguntas sirven en cualquier país: ningún banco, policía u organismo pide por teléfono códigos, acceso remoto a tu móvil, transferencias a «cuentas seguras», tarjetas regalo, criptomonedas ni contraseñas. El canal de denuncia aparece en los países donde NoCall ha verificado el organismo oficial.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/es-una-estafa-esta-llamada)**

## Para qué sirve

Marca lo que pasó en la llamada que acabas de recibir y sabrás si es una estafa, qué hacer ahora y dónde denunciarla.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

¿Te acaban de llamar del banco, de la policía, de un organismo o de un familiar con un número nuevo? Marca lo que pasó en la llamada. Tus respuestas no salen de tu navegador.

## Cómo usarlo

1. Dijeron ser de tu banco, de la policía, de un organismo, de una empresa o un familiar. Por ejemplo: «le llamamos del departamento de seguridad de su banco» o «mamá, he cambiado de número».
2. Te pidieron un código que te llegó por SMS. Un código de verificación, de WhatsApp o para confirmar una compra o un pago.
3. Te pidieron instalar una aplicación o compartir tu pantalla. AnyDesk, TeamViewer, QuickSupport o una supuesta «app de seguridad».
4. Te pidieron mover dinero o pagar con tarjetas regalo o criptomonedas. Por ejemplo, a una «cuenta segura», para «anular un cargo» o para pagar una multa.
5. Te pidieron el número de tu tarjeta, su PIN o tus contraseñas. También el CVV, las claves de tu banca online o tu firma electrónica.
6. Te metieron prisa, te amenazaron o te pidieron no contárselo a nadie. «Tiene que hacerlo ahora», «si cuelga perderá su dinero», «no se lo diga a nadie del banco».
7. Te pidieron marcar un código con asteriscos y almohadillas. Por ejemplo \*\*21\*…# o \*401\*…: desvía tus llamadas al estafador.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
Dijeron ser de tu banco, de la policía, de un organismo, de una empresa o un familiar
```

**Ejemplo ficticio**

```
Te pidieron un código que te llegó por SMS
```

## Interpretar el resultado

Es una estafa: cuelga: Ningún banco, policía, organismo ni empresa te pide por teléfono un código, el control de tu móvil, que muevas tu dinero, tus claves ni que desvíes tus llamadas. Haz esto ahora:

Muy sospechosa: La prisa, las amenazas y el secreto son la herramienta principal de los estafadores. Cuelga y compruébalo tú por un canal oficial:

No hay señales claras de estafa: Aun así, si dicen ser de una empresa o de un organismo, compruébalo tú:

## Limitaciones

> [!WARNING]
> Tus respuestas se procesan en tu navegador y no se envían ni se guardan.

Denúncialo ante la policía de tu país y, si hay dinero o datos bancarios de por medio, avisa a tu banco cuanto antes.

## Si algo falla

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Siete respuestas de sí o no sobre una llamada que acaba de pasar dan un veredicto (estafa, sospechosa o sin señales claras), los pasos que dar ahora y el canal de denuncia verificado del país.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/call-scam-check
POST https://api.nocall.io/v2/tools  {"tool":"call-scam-check","answers":{"impersonation":true,"sms_code":true,"pressure":true},"country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| answers | object | Sí | Objeto con hasta siete booleanos: impersonation, sms\_code, remote\_access, move\_money, card\_or\_password, pressure y dial\_code. Una respuesta que falta cuenta como no. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras cuyo canal de denuncia verificado se devuelve. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/call-scam-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"answers":{"impersonation":true,"sms_code":true,"pressure":true},"country":"ES"}'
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
    'https://api.nocall.io/v2/call-scam-check',
    method='POST',
    data=json.dumps({'answers': {'impersonation': True, 'sms_code': True, 'pressure': True}, 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/call-scam-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ answers: { impersonation: true, sms_code: true, pressure: true }, country: 'ES' }),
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
    "tool": "call-scam-check",
    "result": {
      "verdict": "scam",
      "signals": [
        "impersonation",
        "sms_code",
        "pressure"
      ],
      "actions": [
        "hang_up",
        "call_official_number",
        "never_share_codes",
        "report"
      ],
      "reportChannel": {
        "name": "INCIBE",
        "fullName": "Instituto Nacional de Ciberseguridad de España",
        "url": "https://www.incibe.es/linea-de-ayuda-en-ciberseguridad",
        "phone": "017"
      }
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
| verdict | "scam" \| "suspicious" \| "no\_clear\_signs" | scam, suspicious o no\_clear\_signs. |
| signals | array\<"impersonation" \| "sms\_code" \| "remote\_access" \| "move\_money" \| "card\_or\_password" \| "pressure" \| "dial\_code"> | Las preguntas respondidas con sí, en el orden de las preguntas. |
| actions | array\<"hang\_up" \| "cancel\_forwarding" \| "uninstall\_app" \| "call\_bank\_now" \| "change\_passwords" \| "call\_official\_number" \| "never\_share\_codes" \| "report"> | Qué hacer ahora, lo más urgente primero. |
| reportChannel | object \| null | El organismo de denuncia verificado del país (nombre, nombre completo, página y teléfono), o null si no hay uno verificado. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Y si de verdad era mi banco?**

Si de verdad era tu banco, no pasa nada por colgar: llama tú al teléfono de tu tarjeta o de su app y pregunta. Un banco real nunca te pide tus claves ni códigos, ni que muevas tu dinero a otra cuenta.

**Me llamaron desde el número real de mi banco. ¿Puede ser una estafa?**

Sí. Los estafadores pueden falsificar el número que aparece en la pantalla (spoofing). Por eso importa lo que te piden, no el número desde el que llaman.

**Ya les di un código o dinero. ¿Qué hago?**

Llama ahora a tu banco para bloquear la tarjeta y las operaciones pendientes, cambia tus contraseñas y denúncialo cuanto antes: el tiempo cuenta para recuperar el dinero.

## Guías relacionadas

- [¿Me piden marcar un código?](me-piden-marcar-un-codigo.md)
- [¿Me piden el código que me llegó por SMS?](../sms-y-mensajes/me-piden-el-codigo-que-me-llego-por-sms.md)
- [¿Dónde denuncio un SMS fraudulento?](../sms-y-mensajes/donde-denuncio-un-sms-fraudulento.md)
