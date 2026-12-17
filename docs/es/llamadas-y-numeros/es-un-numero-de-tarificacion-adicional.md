# ¿Es un número de tarificación adicional?

> Página original: [nocall.io/es/documentacion/es-un-número-de-tarificación-adicional](https://nocall.io/es/documentacion/es-un-n%C3%BAmero-de-tarificaci%C3%B3n-adicional) · API · Pro · Actualizado 2026-10-28

**Cobertura:** España tiene todos los rangos especiales de su plan, incluido el rango comercial 400. Los demás países se comprueban con el tipo de número de su plan de numeración cuando escribes un número completo; un prefijo suelto se compara con los prefijos especiales que recogemos para el país. Los números internacionales se comparan con los prefijos de satélite y de estafas por llamada perdida.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/de-donde-es-el-prefijo)**

## Para qué sirve

Descubre si un número o prefijo es de tarificación adicional, de coste compartido, de información telefónica o un prefijo de estafa por llamada perdida, cuánto cuesta llamar y si conviene devolver la llamada.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Escribe un número o un prefijo como 806, 905 o 118. Te decimos qué tipo de número especial es, cuánto suele costar llamar y si devolver la llamada es arriesgado.

## Cómo usarlo

1. Abrir herramienta
2. Escribe un número o un prefijo como 806, 905 o 118. Te decimos qué tipo de número especial es, cuánto suele costar llamar y si devolver la llamada es arriesgado.
3. Comprobar
4. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
806
```

## Interpretar el resultado

Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

Tarificación adicional: Un servicio de pago: ocio, concursos, contenido para adultos o asesoramiento profesional. El precio lo fija el servicio. Mucho más que una llamada normal, se cobra por minuto o por llamada y nunca entra en la tarifa plana.

Llamadas masivas y televoto: Un rango para votaciones y concursos de televisión que reciben muchas llamadas a la vez. Un precio fijo por llamada, más alto que el de una llamada normal.

Información telefónica (118xx): Servicios de información que buscan números y te pasan con ellos. Establecimiento de llamada alto más un precio por minuto alto; pueden pasarte a otro número sin dejar de cobrar.

Coste compartido: Un número de empresa en el que pagas parte de la llamada o toda. Suele ser más cara que una llamada normal y muchas tarifas no la incluyen.

Número personal: Un número que desvía las llamadas a otra línea elegida por su titular. Depende del operador y a menudo es más caro que una llamada normal.

Llamadas comerciales (400): El rango de España para llamadas de venta desde el 17 de octubre de 2026. Estos números solo hacen llamadas. Ninguno: los operadores deben bloquear las llamadas a números 400, así que no hay nada que pagar.

Gratuito: Números de atención al cliente que son gratis para quien llama. Gratis desde fijos y móviles.

Red satelital o global: Teléfonos por satélite y redes globales con su propio prefijo internacional. De las tarifas por minuto más altas que existen.

Prefijo de estafa por llamada perdida (wangiri): Un prefijo internacional que aparece una y otra vez en campañas de llamadas perdidas internacionales que buscan que devuelvas la llamada. Se cobra como una llamada internacional cara; parte del importe puede ir a quien montó el número.

Número internacional: Un número de otro país. Tu operador lo cobra como llamada internacional.

Fijo o móvil normal: No es un número de tarifa especial. Como una llamada nacional; suele entrar en tu tarifa.

No reconocido: No podemos clasificar este número. Consulta el precio con tu operador antes de llamar.

## Limitaciones

> [!WARNING]
> España tiene todos los rangos especiales de su plan, incluido el rango comercial 400. Los demás países se comprueban con el tipo de número de su plan de numeración cuando escribes un número completo; un prefijo suelto se compara con los prefijos especiales que recogemos para el país. Los números internacionales se comparan con los prefijos de satélite y de estafas por llamada perdida.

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

Categoría de tarificación especial de un número o prefijo, el riesgo de devolver la llamada (callbackRisk) y qué fuente la decidió.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/premium-rate
POST https://api.nocall.io/v2/tools  {"tool":"premium-rate","phone":"806","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono o prefijo, en formato E.164 o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/premium-rate' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"806","country":"ES"}'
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
    'https://api.nocall.io/v2/premium-rate',
    method='POST',
    data=json.dumps({'phone': '806', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/premium-rate', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '806', country: 'ES' }),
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
    "tool": "premium-rate",
    "result": {
      "category": "premium",
      "prefix": "806",
      "callingCode": null,
      "source": "spain_plan",
      "callbackRisk": "high"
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
| category | string (enum, 12) | Categoría de tarificación adicional del número o prefijo. |
| callbackRisk | "blocked" \| "high" \| "medium" \| "low" | Riesgo de devolver la llamada al número: blocked, high, medium o low. |
| prefix | string \| null | Prefijo que coincide, o null. |
| callingCode | string \| null | Código internacional de llamada, o null para un número nacional. |
| source | "spain\_plan" \| "number\_type" \| "country\_facts" \| "calling\_code" \| "none" | Qué fuente ha determinado la categoría. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Cuánto cuesta una llamada de tarificación adicional?**

El precio lo fija el servicio, así que varía. Siempre es mucho más que una llamada normal y no entra en las tarifas planas. El importe final depende de tu operador y de tu tarifa.

**¿Puedo bloquear las llamadas a números de tarificación adicional?**

Sí. La mayoría de operadores te dejan restringir gratis las llamadas salientes a números de tarificación adicional e internacionales. Pídele al tuyo que lo active.

**He llamado a un número de tarificación adicional por error. ¿Qué hago?**

Cuelga cuanto antes. Revisa tu próxima factura y, si te han cobrado un servicio que no pediste, reclama a tu operador y después a la oficina de atención al usuario de telecomunicaciones.

## Guías relacionadas

- [¿Cuánto cuesta devolver esta llamada?](cuanto-cuesta-devolver-esta-llamada.md)
- [¿Quién me llama?](quien-me-llama.md)
