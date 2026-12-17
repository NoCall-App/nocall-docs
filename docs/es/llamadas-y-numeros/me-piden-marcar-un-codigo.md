# ¿Me piden marcar un código?

> Página original: [nocall.io/es/documentacion/me-piden-marcar-un-código](https://nocall.io/es/documentacion/me-piden-marcar-un-c%C3%B3digo) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Reconoce los códigos estándar de las redes móviles (3GPP TS 22.030), que funcionan en casi todos los operadores del mundo: desvíos, bloqueos, llamada en espera, mostrar u ocultar el número e IMEI. También algunos códigos de operadores concretos cuando hay una fuente oficial: \*401\* en la India (aviso del Departamento de Telecomunicaciones) y \*72 y \*73 de Verizon en Estados Unidos. Los demás códigos de operador se muestran como un servicio del operador.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/me-piden-marcar-un-codigo)**

## Para qué sirve

Escribe el código que te piden marcar (como \*\*21\*…# o \*401\*…) y descubre si desvía tus llamadas a otra persona, cómo deshacerlo y por qué es una estafa.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Si te llaman de «tu operador», «la empresa de mensajería» o «el soporte de WhatsApp» y te piden marcar un código con asteriscos y almohadillas, escríbelo aquí antes. Muchos de esos códigos desvían tus llamadas a la otra persona, que así recibe tus códigos de verificación por voz.

## Cómo usarlo

1. Código que te piden marcar
2. Comprobar
3. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
**21*+44 1632 960123#
```

## Interpretar el resultado

Desvío de llamadas: Este código cambia adónde van tus llamadas.

Bloqueo de llamadas: Este código bloquea llamadas entrantes o salientes de tu línea.

Llamada en espera: Este código activa, desactiva o consulta la llamada en espera.

Mostrar u ocultar tu número: Este código decide si quien recibe tu llamada ve tu número.

Ver el IMEI de tu móvil: Este código muestra en pantalla el número de serie de tu teléfono (IMEI). No cambia nada, pero no se lo dictes a desconocidos.

Cambiar la contraseña del bloqueo de llamadas: Este código cambia la contraseña que protege el bloqueo de llamadas de tu línea.

Banca por código USSD: Este código abre un menú de banca o de pagos de tu operador. Si alguien te guía por ese menú, puede hacerte enviar dinero.

Un servicio de tu operador: Es un código de servicio de tu operador, por ejemplo para consultar el saldo. Cada operador tiene los suyos: compruébalo en su web o en su app.

Es un número de teléfono, no un código: No lleva asteriscos ni almohadillas: es un número normal.

No reconocemos este código: No coincide con ningún código estándar. No lo marques si te lo ha dado un desconocido.

## Limitaciones

> [!WARNING]
> Se comprueba en tu navegador: el código no se envía ni se guarda.

Para ver si tienes algún desvío activado, marca \*#21# y pulsa llamar.

## Si algo falla

Escribe el código tal y como te lo han dado, con sus \* y #.

El código es demasiado largo: escribe como máximo 64 caracteres.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Qué hace un código que te piden marcar: desvío de llamadas (y adónde), bloqueo, llamada en espera, identificación de llamada o un servicio del operador, con su riesgo y el código que lo deshace. Las contraseñas de bloqueo se ocultan.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/dial-code
POST https://api.nocall.io/v2/tools  {"tool":"dial-code","code":"**21*+34600000000#","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| code | string (1–64) | Sí | El código tal y como te pidieron marcarlo, con sus \* y #, hasta 64 caracteres. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras de la edición; activa los códigos de los operadores de ese país (IN: \*401\*, \*99#; US: Verizon \*72, \*71, \*73, \*67, \*82). |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/dial-code' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"code":"**21*+34600000000#","country":"ES"}'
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
    'https://api.nocall.io/v2/dial-code',
    method='POST',
    data=json.dumps({'code': '**21*+34600000000#', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/dial-code', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ code: '**21*+34600000000#', country: 'ES' }),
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
    "tool": "dial-code",
    "result": {
      "code": "**21*+34600000000#",
      "kind": "call_forwarding",
      "action": "register",
      "service": "unconditional",
      "forwardsTo": "+34600000000",
      "calls": null,
      "risk": "high",
      "undo": "##002#",
      "operator": null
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
| code | string | El código tal y como se ha leído: sin separadores y con las contraseñas de bloqueo ocultas como ••••. |
| kind | string (enum, 10) | Qué es el código: call\_forwarding, call\_barring, call\_waiting, caller\_id, imei, password, mobile\_banking, ussd\_service, phone\_number o unknown. |
| action | "activate" \| "deactivate" \| "check" \| "register" \| "erase" \| "hide\_id\_this\_call" \| "show\_id\_this\_call" \| "show" \| null | Qué hace con el servicio: activate, deactivate, check, register, erase, hide\_id\_this\_call, show\_id\_this\_call o show; null si no aplica. |
| service | string (enum, 18) \| null | El servicio que cambia el código (por ejemplo, el desvío de todas las llamadas o el bloqueo de las salientes), o null. |
| forwardsTo | string \| null | Adónde envía tus llamadas un código de desvío, o null. |
| calls | string \| null | El número al que llama un código por llamada o un número normal, o null. |
| risk | "high" \| "medium" \| "low" \| "none" | high (desvío de llamadas a un número: la estafa), medium, low o none. |
| undo | string \| null | El código que lo deshace, como ##002# para cualquier desvío, o null. |
| operator | "IN" \| "US" \| null | País de un código propio de operadores (IN o US), o null. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es la estafa del desvío de llamadas?**

Te llaman haciéndose pasar por tu operador, una empresa de mensajería o un servicio técnico y te piden marcar un código como \*\*21\*número#. Ese código desvía tus llamadas al estafador: cuando WhatsApp o tu banco te llaman para darte un código de verificación, la llamada le llega a él.

**¿Cómo sé si tengo un desvío activado?**

Marca \*#21# y pulsa llamar: el móvil te dice si las llamadas se desvían y a qué número. Para cancelar todos los desvíos, marca ##002#.

**¿Mi operador me puede pedir que marque un código?**

Tu operador publica sus códigos en su web o en su app, pero no te llamará para pedirte que desvíes tus llamadas a otro número. Si tienes dudas, cuelga y llama tú a su teléfono de atención al cliente.

## Guías relacionadas

- [¿Es una estafa esta llamada?](es-una-estafa-esta-llamada.md)
- [¿Me piden el código que me llegó por SMS?](../sms-y-mensajes/me-piden-el-codigo-que-me-llego-por-sms.md)
- [Comprobador de wangiri: ¿esta llamada perdida es una estafa?](comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa.md)
