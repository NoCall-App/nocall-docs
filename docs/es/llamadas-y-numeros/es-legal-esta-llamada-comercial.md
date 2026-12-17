# ¿Es legal esta llamada comercial?

> Página original: [nocall.io/es/documentacion/es-legal-esta-llamada-comercial](https://nocall.io/es/documentacion/es-legal-esta-llamada-comercial) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Esta herramienta solo aplica la norma de España (BOE-A-2026-8409, en vigor desde el 17 de octubre de 2026). Los números españoles se pueden comprobar desde cualquier edición.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/llamada-comercial-400)**

## Para qué sirve

Desde el 17 de octubre de 2026, las llamadas comerciales en España solo pueden hacerse desde números que empiezan por 400. Comprueba si una llamada que intentó venderte algo cumplió la norma.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

Desde el 17 de octubre de 2026, las empresas en España solo pueden hacer llamadas comerciales desde números de nueve cifras que empiezan por 400. Escribe el número que te ha llamado para ver si una llamada comercial desde él cumple la norma.

## Cómo usarlo

1. Abrir herramienta
2. Desde el 17 de octubre de 2026, las empresas en España solo pueden hacer llamadas comerciales desde números de nueve cifras que empiezan por 400. Escribe el número que te ha llamado para ver si una llamada comercial desde él cumple la norma.
3. Comprobar
4. Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
+34 400 000 000
```

## Interpretar el resultado

Lee los campos disponibles junto con sus limitaciones. Un resultado vacío no demuestra que sea seguro ni identifica a una persona.

Permitido para llamadas comerciales: El 400 es el rango para llamadas comerciales. La llamada es legal, pero puedes decir que no y pedir que te borren de su lista. A un 400 no se le puede devolver la llamada.

No permitido para llamadas comerciales: Las llamadas comerciales en España solo pueden venir de un número 400, y desde junio de 2025 ni siquiera la atención al cliente puede llamar desde un móvil. Puedes denunciarlo.

No permitido para llamadas comerciales: Un fijo se puede usar para atención al cliente, pero no para venderte algo: las llamadas comerciales deben venir de un número 400. Puedes denunciarlo.

No permitido para llamadas comerciales: Los números 800 y 900 son para atención al cliente. Una llamada comercial debe venir de un número 400.

Número de tarifa especial: no devuelvas la llamada: No es un rango comercial y llamar cuesta más que una llamada normal. Desconfía de cualquier mensaje que te pida llamarlo.

Número corto: Los números cortos se usan para atención al cliente y servicios públicos, no para llamadas comerciales.

Número de otro país: La norma del 400 de España cubre los números que asignan los operadores españoles, así que no podemos juzgar esta llamada con ella. Si un número extranjero intentó venderte algo, no compartas ningún dato y denúncialo.

## Limitaciones

> [!WARNING]
> Esta herramienta solo aplica la norma de España (BOE-A-2026-8409, en vigor desde el 17 de octubre de 2026). Los números españoles se pueden comprobar desde cualquier edición.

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

Clasifica un número español como línea comercial 400, móvil, geográfico, gratuito, de coste especial, corto o extranjero. Solo ES.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/commercial-400
POST https://api.nocall.io/v2/tools  {"tool":"commercial-400","phone":"+34400000000","country":"ES"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| phone | string (1–40) | Sí | Número de teléfono o prefijo español. |
| country | "ES" | No (por defecto: "ES") | País del número. Esta tool solo admite ES. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/commercial-400' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"phone":"+34400000000","country":"ES"}'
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
    'https://api.nocall.io/v2/commercial-400',
    method='POST',
    data=json.dumps({'phone': '+34400000000', 'country': 'ES'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/commercial-400', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ phone: '+34400000000', country: 'ES' }),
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
    "tool": "commercial-400",
    "result": {
      "verdict": "commercial_400",
      "prefix": "400"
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
| verdict | "commercial\_400" \| "mobile" \| "geographic" \| "free" \| "special\_cost" \| "short" \| "foreign" | Clase del número español: línea comercial 400 u otra clase. |
| prefix | string \| null | Prefijo que coincide, o null. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Desde cuándo las llamadas comerciales deben usar el 400?**

Desde el 17 de octubre de 2026. La resolución se publicó en el Boletín Oficial del Estado el 16 de abril de 2026 y dio seis meses para tener listo el rango.

**¿Una llamada desde un número 400 es una estafa?**

No necesariamente. Significa que la llamada es comercial, lo cual es legal, pero no hace que la oferta sea buena. Siempre puedes decir que no.

**¿Mi banco o mi compañía eléctrica me llamarán desde un número 400?**

No debería para una incidencia o un servicio posventa: el 400 no se puede usar para atención al cliente. Esas llamadas vienen de números cortos, 800/900 o fijos.

## Guías relacionadas

- [¿Cuánto cuesta devolver esta llamada?](cuanto-cuesta-devolver-esta-llamada.md)
- [¿Quién me llama?](quien-me-llama.md)
