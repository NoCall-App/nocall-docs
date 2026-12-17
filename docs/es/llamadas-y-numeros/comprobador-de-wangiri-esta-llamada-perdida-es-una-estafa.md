# Comprobador de wangiri: ¿esta llamada perdida es una estafa?

> Página original: [nocall.io/es/documentacion/comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa](https://nocall.io/es/documentacion/comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa) · API · Pro · Actualizado 2026-10-28

**Cobertura:** La lista recoge los prefijos internacionales que los reguladores y operadores europeos señalan una y otra vez en campañas de llamadas perdidas, los prefijos +1 del Caribe que la FTC de Estados Unidos señala por llamadas de un solo tono y las redes por satélite. Funciona en todas las ediciones. Los estafadores cambian de origen a menudo: un prefijo que no está en la lista también se puede usar.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-wangiri)**

## Para qué sirve

Comprueba si el prefijo de una llamada perdida internacional es un origen conocido de estafas de un solo tono (wangiri) y qué hacer.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

¿Tienes una llamada perdida del extranjero? Escribe el número o solo su prefijo internacional. Te decimos si ese prefijo es un origen conocido de estafas de «un solo tono» que buscan que devuelvas la llamada a un número caro.

## Cómo usarlo

1. Abrir herramienta
2. ¿Tienes una llamada perdida del extranjero? Escribe el número o solo su prefijo internacional. Te decimos si ese prefijo es un origen conocido de estafas de «un solo tono» que buscan que devuelvas la llamada a un número caro.
3. Comprobar
4. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+216
```

## Interpretar el resultado

Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

Origen conocido de estafas por llamada perdida: Las llamadas con este prefijo aparecen una y otra vez en campañas de wangiri. No devuelvas la llamada: se cobra como una llamada internacional cara.

Prefijo del Caribe usado en estafas de un solo tono: Este prefijo +1 parece un número nacional de Norteamérica, pero devolver la llamada se cobra como internacional. Es un origen clásico de estafas de un solo tono.

Red satelital o global: Estos prefijos tienen algunas de las tarifas por minuto más altas. No devuelvas una llamada perdida de ninguno de ellos.

Un número del país de esta edición: No es una llamada internacional, así que no sigue el patrón wangiri. Si te parece sospechoso, busca el número para ver lo que cuentan otras personas.

No está en la lista: Este prefijo no está entre los orígenes habituales de wangiri. Eso no hace que la llamada sea segura: si no conoces a nadie allí, no devuelvas la llamada.

Prefijo internacional desconocido: Ningún prefijo internacional asignado empieza por esas cifras. Revisa el número: puede estar falsificado o incompleto.

## Limitaciones

> [!WARNING]
> La lista recoge los prefijos internacionales que los reguladores y operadores europeos señalan una y otra vez en campañas de llamadas perdidas, los prefijos +1 del Caribe que la FTC de Estados Unidos señala por llamadas de un solo tono y las redes por satélite. Funciona en todas las ediciones. Los estafadores cambian de origen a menudo: un prefijo que no está en la lista también se puede usar.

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

Indica si el código de llamada está en la lista wangiri (estafa de un solo tono para que devuelvas la llamada), es NANP del Caribe, satélite, nacional o no figura en la lista.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/wangiri
POST https://api.nocall.io/v2/tools  {"tool":"wangiri","phone":"+216","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Código de llamada o número de teléfono, por ejemplo +216. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/wangiri' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+216","country":"ES"}'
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
    'https://api.nocall.io/v2/wangiri',
    method='POST',
    data=json.dumps({'phone': '+216', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/wangiri', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '+216', country: 'ES' }),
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
    "tool": "wangiri",
    "result": {
      "verdict": "listed",
      "code": "216",
      "nanpArea": null,
      "entry": {
        "code": "216",
        "name": "Tunisia",
        "territories": [
          "TN"
        ]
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
| verdict | "listed" \| "caribbean" \| "satellite" \| "domestic" \| "not\_listed" \| "unknown\_code" | Si el código de llamada está en la lista wangiri, es NANP del Caribe, satélite, nacional o no figura en la lista. |
| code | string \| null | Código de llamada comprobado, o null. |
| nanpArea | string \| null | Código de área NANP para números +1, o null. |
| entry | object \| null | Entrada de la lista wangiri con su código, nombre y territorios, o null. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es una llamada wangiri?**

Wangiri significa «un tono y colgar» en japonés. El teléfono suena una vez desde un número internacional para que devuelvas la llamada; el número es caro y parte del cobro va al estafador.

**¿Es peligroso contestar?**

Contestar una llamada entrante normalmente es gratis. El coste viene de devolver la llamada, que es lo que busca la estafa.

**Ya he devuelto la llamada. ¿Y ahora qué?**

Cuelga y revisa tu próxima factura. Si ves un cargo internacional o de tarificación adicional que no esperabas, reclama a tu operador.

## Guías relacionadas

- [¿Cuánto cuesta devolver esta llamada?](cuanto-cuesta-devolver-esta-llamada.md)
- [¿Quién me llama?](quien-me-llama.md)
