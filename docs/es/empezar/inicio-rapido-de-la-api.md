# Inicio rápido de la API

> Página original: [nocall.io/es/documentacion/inicio-rápido-de-la-api](https://nocall.io/es/documentacion/inicio-r%C3%A1pido-de-la-api) · Plan de la herramienta: Pro · Actualizado 2026-10-28

**Cobertura:** En /v1/data/\* + /v2/\*, una clave válida sustituye la prueba de ByteGuard del navegador. Se siguen comprobando la caducidad, revocación, suscripción, créditos y límites. No autoriza otras rutas. openapi.json y products son públicos.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/cuenta#api)**

## Consigue tu API key

> [!WARNING]
> Necesitas créditos: los 20 al mes que incluye una cuenta Pro activa o créditos comprados en tu cuenta. Una cuenta sin ninguno de los dos recibe 403 pro\_required.

> [!NOTE]
> Esta clave se muestra una sola vez. Guárdala de forma segura en tu servidor.

La API requiere una cuenta Pro activa. En tu cuenta, crea una API key y cópiala: solo se muestra una vez. Guárdala como secreto NOCALL\_API\_KEY en tu servidor, nunca en código del navegador.

1. En tu cuenta, crea una API key y copia el valor que se muestra una sola vez. Configura NOCALL\_API\_KEY como secreto en tu servidor. Usa HTTPS; nunca incluyas la clave en código del navegador, repositorios, capturas o logs.
2. Envía la clave completa en Authorization: Bearer, con un espacio después de Bearer. No uses X-API-Key ni pongas la clave en la URL.

- [Crear API key](https://nocall.io/es/cuenta#api)

## Tu primera petición

Envía POST /v2/tools con la cabecera Authorization: Bearer y un cuerpo JSON con tool y phone, por ejemplo la tool who-calls. Usa una Idempotency-Key nueva en cada operación para poder reintentarla sin un segundo cobro.

Las 46 tools están disponibles en la API: llama a POST /v2/\<tool-id>, o a POST /v2/tools con el campo tool en el cuerpo. Cada tool tiene su propio cuerpo JSON, documentado en su guía. data.result contiene el resultado de la tool. Usa los identificadores de la tabla.

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/tools' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"tool":"who-calls","phone":"+12025550123","country":"US"}'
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
    'https://api.nocall.io/v2/tools',
    method='POST',
    data=json.dumps({'tool': 'who-calls', 'phone': '+12025550123', 'country': 'US'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/tools', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ tool: 'who-calls', phone: '+12025550123', country: 'US' }),
});
const result = await response.json();
if (!response.ok) throw new Error(result.error?.code ?? 'request_failed');
console.log(result.data.result, result.meta.unitsCharged);
```

## La respuesta

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

data.result contiene el resultado de la tool y meta incluye requestId, unitsCharged y el uso del periodo. La referencia de la API detalla los campos de cada una de las tools.

data contiene el resultado; meta incluye requestId, unitsCharged y el uso cuando corresponde. El extracto ficticio muestra el saldo después de una consulta. Un resultado válido sin datos también consume 1 crédito; los errores de validación o proveedor y la lectura del saldo son gratuitos. Un resultado sin datos no demuestra que el número sea seguro. Consulta OpenAPI para ver los esquemas completos.

## Créditos y errores

Cada resultado válido consume 1 crédito, aunque no tenga datos; los errores de validación son gratuitos. 401 indica que la clave falta o no es válida, 403 que no hay Pro activo y 429 que se agotaron los créditos o se alcanzó el límite de peticiones.

## Guías relacionadas

- [Referencia de la APICada llamada a la API cuesta 1 crédito. Primero se usan los mensuales.](../api/api.md)
- [¿Quién me llama?Identifica quién llama desde un número desconocido. Consulta reportes de la comunidad, verifica prefijos y protégete de estafas telefónicas.](../llamadas-y-numeros/quien-me-llama.md)
- [Riesgo telefónicoIntroduce un número para consultar datos aprobados y limitados por privacidad.](../llamadas-y-numeros/riesgo-telefonico.md)

## Guías relacionadas

- [Referencia de la API](../api/api.md)
- [¿Quién me llama?](../llamadas-y-numeros/quien-me-llama.md)
- [Riesgo telefónico](../llamadas-y-numeros/riesgo-telefonico.md)
