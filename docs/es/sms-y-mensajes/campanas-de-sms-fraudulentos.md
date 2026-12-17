# Campañas de SMS fraudulentos

> Página original: [nocall.io/es/documentacion/campañas-de-sms-fraudulentos](https://nocall.io/es/documentacion/campa%C3%B1as-de-sms-fraudulentos) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Abre el directorio de la edición elegida, selecciona una categoría y abre una ficha para consultar sus datos. Los recuentos describen los datos disponibles en NoCall, no todas las llamadas del país. Un dato ausente no demuestra que un número sea seguro.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/tendencias/sms)**

## Para qué sirve

En Tendencias, abre la pestaña SMS para consultar campañas, marcas suplantadas y dominios detectados. Esta vista es Pro. Compara las señales y su periodo; no atribuyas un mensaje concreto a una campaña solo porque use la misma marca.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

## Cómo usarlo

1. Selecciona la edición del país, abre la categoría o fila que te interesa y consulta los detalles disponibles.
2. Campañas de SMS fraudulentos
3. En Tendencias, abre la pestaña SMS para consultar campañas, marcas suplantadas y dominios detectados. Esta vista es Pro. Compara las señales y su periodo; no atribuyas un mensaje concreto a una campaña solo porque use la misma marca.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
DHL: Último aviso. Su paquete está bloqueado. Acción requerida en https://paquete.example
```

## Interpretar el resultado

En Tendencias, abre la pestaña SMS para consultar campañas, marcas suplantadas y dominios detectados. Esta vista es Pro. Compara las señales y su periodo; no atribuyas un mensaje concreto a una campaña solo porque use la misma marca.

Se muestran solo los dominios, sin enlaces activos. Un dominio conocido no garantiza que el mensaje sea auténtico.

## Limitaciones

> [!WARNING]
> Resultado orientativo basado en señales automáticas, no en una verificación del remitente. Ningún resultado garantiza que un mensaje sea seguro.

Información basada en reportes de la comunidad y análisis automatizado. Puede contener errores o estar desactualizada; no constituye asesoramiento legal ni una acusación verificada contra el titular del número.

## Si algo falla

La verificación de seguridad o la conexión con el API no respondió a tiempo. Reintenta en unos segundos.

Selecciona la edición del país, abre la categoría o fila que te interesa y consulta los detalles disponibles.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Agregado público de campañas de SMS fraudulentos: totales y las marcas (con su id de sms-brand) y dominios principales, recalculado como mucho cada 10 minutos. Nunca el remitente ni el texto del mensaje.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/sms-campaigns
POST https://api.nocall.io/v2/tools  {"tool":"sms-campaigns"}
```

### Parámetros

Sin parámetros: envía un objeto JSON vacío, {}.

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/sms-campaigns' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{}'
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
    'https://api.nocall.io/v2/sms-campaigns',
    method='POST',
    data=json.dumps({}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/sms-campaigns', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({}),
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
    "tool": "sms-campaigns",
    "result": {
      "totalCampaigns": 0,
      "totalSightings": 0,
      "topBrands": [],
      "topDomains": []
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
| totalCampaigns | integer | Número de campañas con al menos 3 observadores. |
| totalSightings | integer | Total de avistamientos de esas campañas. |
| topBrands | array\<object> | Marcas más suplantadas, hasta 10, cada una con su id de sms-brand, o null si no tiene. |
| topDomains | array\<object> | Dominios más usados, hasta 10. |

- [Referencia de la API](../api/api.md)

## Guías relacionadas

- [¿Es real este SMS de una marca?](es-real-este-sms-de-una-marca.md)
- [¿Qué es el smishing?](que-es-el-smishing.md)
- [¿Dónde denuncio un SMS fraudulento?](donde-denuncio-un-sms-fraudulento.md)
