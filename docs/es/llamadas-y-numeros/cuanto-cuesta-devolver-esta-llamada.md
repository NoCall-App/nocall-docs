# ¿Cuánto cuesta devolver esta llamada?

> Página original: [nocall.io/es/documentacion/cuánto-cuesta-devolver-esta-llamada](https://nocall.io/es/documentacion/cu%C3%A1nto-cuesta-devolver-esta-llamada) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Las zonas salen del plan de numeración oficial del país de cada edición. España indica una provincia para cada rango de fijos; muchos otros países publican sus prefijos y ciudades. Los móviles no tienen zona en ningún país, y algunos países todavía no publican un plan que podamos leer: ahí solo mostramos el tipo de línea.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/de-donde-es-el-prefijo)**

## Para qué sirve

Escribe el número que te ha llamado y te decimos qué tipo de numeración es y cuánto suele costar devolver la llamada. Describe el tipo de número, no a quien llama.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Introduce el número completo con su código internacional. Para un número nacional, comprueba primero el país de la edición o del selector.

## Cómo usarlo

1. Número que te ha llamado
2. Comprobar
3. Tipo de numeración

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+44 1632 960123
```

## Interpretar el resultado

Orientativo: el precio final depende de tu operador y de tu tarifa.

Tarificación adicional: Mucho más cara que una llamada normal; el precio por minuto lo fija el servicio y no entra en la tarifa plana.

Información telefónica (118xx): Establecimiento de llamada y precio por minuto altos; pueden pasarte a otro número sin dejar de cobrar.

Coste compartido: Pagas parte de la llamada; muchas tarifas no la incluyen.

Gratuito: Gratis desde fijos y móviles.

Red satelital o global: De las tarifas por minuto más altas que existen.

Prefijo internacional de tarifa alta: Prefijo frecuente en llamadas perdidas internacionales (wangiri). Se cobra como internacional y puede ser caro.

Internacional: Se cobra como llamada internacional según tu operador.

Fijo o móvil nacional: Como una llamada nacional; suele entrar en tu tarifa.

No reconocido: No podemos clasificarlo. Consulta el precio con tu operador antes de llamar.

## Limitaciones

> [!WARNING]
> Orientativo: el precio final depende de tu operador y de tu tarifa.

Información orientativa de los planes de numeración publicados. Describe el tipo de número, nunca a la persona o empresa que hay detrás.

## Si algo falla

Si la entrada no es válida, revisa el formato y el país. Ante un error de conexión, vuelve a intentarlo; respeta el tiempo de espera si se alcanza un límite.

Número de teléfono no válido

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Nivel de coste de devolver la llamada al número (tarificación adicional, coste compartido, gratuito, internacional, satélite, wangiri, …) y el rango del registro correspondiente.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/callback-cost
POST https://api.nocall.io/v2/tools  {"tool":"callback-cost","phone":"806123456","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono en formato E.164 (+34…) o nacional. |
| country | string (enum, 56) | No (por defecto: "ES") | Código de país de dos letras, por ejemplo ES o US, que se usa para interpretar números nacionales y para los datos del país. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/callback-cost' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"806123456","country":"ES"}'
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
    'https://api.nocall.io/v2/callback-cost',
    method='POST',
    data=json.dumps({'phone': '806123456', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/callback-cost', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '806123456', country: 'ES' }),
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
    "tool": "callback-cost",
    "result": {
      "tier": "premium",
      "scope": "national",
      "callingCode": null,
      "registry": {
        "prefix": "806",
        "serviceClass": "premium",
        "costClass": "premium",
        "geography": null,
        "indexable": true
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
| tier | string (enum, 9) | Nivel de coste de devolver la llamada al número. |
| scope | "national" \| "international" | Si el número es nacional o internacional. |
| callingCode | string \| null | Código internacional de llamada, o null para un número nacional. |
| registry | object \| null | Rango de numeración del registro que coincide, o null. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿Es un número de tarificación adicional?](es-un-numero-de-tarificacion-adicional.md)
- [Comprobador de wangiri: ¿esta llamada perdida es una estafa?](comprobador-de-wangiri-esta-llamada-perdida-es-una-estafa.md)
