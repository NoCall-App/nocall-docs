# Comprobar SPF

> Página original: [nocall.io/es/documentacion/comprobar-spf](https://nocall.io/es/documentacion/comprobar-spf) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con dominios de cualquier país. Leemos el registro como lo hacen los servidores que reciben el correo (RFC 7208): sus mecanismos, cómo termina, cada include y redirect hasta 30 consultas y el número de consultas DNS frente al límite de 10.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-spf)**

## Para qué sirve

Revisa el SPF de un dominio: qué servidores envían email en su nombre, qué pasa con el resto («-all», «~all») y cuántas consultas DNS usa (máximo 10).

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

SPF es el registro DNS en el que un dominio enumera los servidores autorizados a enviar su correo. Sin él, o con uno roto o demasiado abierto, es más fácil enviar emails falsos en nombre de ese dominio. Escribe un dominio, una dirección de email o un enlace y leemos su SPF y te lo explicamos.

## Cómo usarlo

1. Escribe el dominio que quieres revisar, o pega una dirección de email o un enlace: solo usamos su dominio.
2. Pulsa «Comprobar SPF». Leemos el registro SPF y seguimos cada include, igual que haría un servidor que recibe el correo.
3. Fíjate en cómo termina el registro y en el número de consultas: lo que quieres ver es «-all» o «~all» y 10 consultas o menos.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
v=spf1 include:_spf.example.com ~all
```

## Interpretar el resultado

Este dominio no tiene SPF: No dice qué servidores pueden enviar su correo, así que es más fácil suplantarlo. Si es tu dominio, publica un registro SPF.

El registro SPF tiene errores: Los servidores que reciben el correo no pueden aplicarlo, así que para ellos el dominio no tiene SPF. Las señales de abajo dicen qué falla.

Cualquiera puede enviar email en nombre de este dominio: El registro termina en «+all», que autoriza a todos los servidores del mundo. Así configurado, SPF no protege nada.

El SPF no protege del todo el dominio: El registro no dice qué hacer con los servidores que no están en su lista, así que el correo falso en nombre del dominio no se marca.

El SPF está bien configurado: El dominio enumera los servidores que pueden enviar su correo y pide marcar o rechazar el resto. SPF por sí solo no frena la suplantación: es DMARC el que dice a los servidores qué hacer.

+all: cualquiera puede enviar (peligroso)

?all: el registro no dice nada de ellos

~all: se marcan como sospechosos

-all: se rechazan

Sin «all»: el registro no dice nada de ellos

## Limitaciones

> [!WARNING]
> Leemos los registros DNS públicos del dominio. Si escribes una dirección de email o un enlace, solo sale de tu navegador su dominio. No guardamos el dominio que consultas.

## Si algo falla

Eso no parece un dominio público. Prueba con algo como ejemplo.com.

El DNS no ha respondido a tiempo. Vuelve a intentarlo en unos segundos.

Has hecho muchas comprobaciones seguidas. Espera un minuto y vuelve a probar.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Lee el registro SPF de un dominio como los servidores que reciben el correo (RFC 7208): sus términos, cómo termina, las consultas DNS de todo el árbol de include frente al límite de 10, cada include y si publica SPF, y los problemas del registro como señales. No se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/spf-check
POST https://api.nocall.io/v2/tools  {"tool":"spf-check","domain":"example.com"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| domain | string (1–320) | Sí | Un dominio, o una dirección de email o un enlace del que se usa el dominio, hasta 320 caracteres. Solo nombres públicos: las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/spf-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"domain":"example.com"}'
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
    'https://api.nocall.io/v2/spf-check',
    method='POST',
    data=json.dumps({'domain': 'example.com'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/spf-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ domain: 'example.com' }),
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
    "tool": "spf-check",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "found": true,
      "record": "v=spf1 include:_spf.google.com ~all",
      "recordCount": 1,
      "terms": [
        {
          "qualifier": "pass",
          "mechanism": "include",
          "value": "_spf.google.com"
        },
        {
          "qualifier": "softfail",
          "mechanism": "all",
          "value": null
        }
      ],
      "allResult": "softfail",
      "lookups": 1,
      "includes": [
        {
          "domain": "_spf.google.com",
          "found": true
        }
      ],
      "signals": [
        "softfail_all"
      ],
      "valid": true,
      "attention": false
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
| domain | string | El dominio en Unicode. |
| domainAscii | string | El mismo dominio en ASCII (punycode), tal como lo ve el DNS. |
| found | boolean | Si el dominio publica un registro SPF. |
| record | string \| null | El registro SPF tal como está publicado; null si no hay ninguno o hay más de uno. |
| recordCount | integer | Cuántos registros SPF publica el dominio; más de uno es un error. |
| terms | array\<object> | Los mecanismos y modificadores del registro en orden, cada uno con su calificador (pass, fail, softfail o neutral; null en redirect y exp) y su valor. |
| allResult | "pass" \| "fail" \| "softfail" \| "neutral" \| null | Cómo termina el registro (su all, o el de su redirect): pass, fail, softfail o neutral; null si no tiene. |
| lookups | integer | Mecanismos y modificadores que consultan el DNS en todo el árbol de include. Por encima de 10, los receptores lo dan por erróneo (permerror). |
| includes | array\<object> | Cada destino de include y redirect en el orden leído, y si publica SPF. |
| signals | array\<string (enum, 12)> | no\_spf, multiple\_records, syntax\_error, too\_many\_lookups, include\_not\_found, include\_loop, plus\_all, neutral\_all, softfail\_all, no\_all, ptr\_mechanism o macros. |
| valid | boolean | Si un receptor puede evaluar el registro: un solo registro, sin errores de sintaxis, 10 consultas como máximo, todos los include encontrados y sin bucles. |
| attention | boolean | Si el resultado merece una revisión: sin SPF, un registro no válido o uno que termina en +all, ?all o sin all. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es SPF?**

Sender Policy Framework: un registro DNS en el que un dominio enumera los servidores autorizados a enviar su correo. El servidor que recibe un mensaje comprueba si el servidor que se lo entregó está en esa lista.

**¿Qué es mejor, «-all» o «~all»?**

«-all» pide rechazar el correo de los servidores que no están en la lista; «~all» pide marcarlo como sospechoso. Los dos protegen, y muchos dominios usan «~all» y dejan que DMARC decida qué hacer. «+all» y «?all» no protegen.

**¿Por qué importa el límite de 10 consultas?**

Cada include, a, mx, ptr, exists y redirect obliga al servidor que recibe el correo a consultar el DNS. Si el registro entero necesita más de 10, se da por erróneo y SPF deja de funcionar. Quita los servicios que ya no uses o pide a tu proveedor un include más sencillo.

**¿SPF frena por sí solo los emails falsos?**

No. SPF comprueba el remitente oculto del sobre, no la dirección que ves en «De». Es DMARC el que une las dos y pide mandar a spam o rechazar el correo que falla. Revisa también el DMARC del dominio.

## Guías relacionadas

- [Comprobar DMARC](comprobar-dmarc.md)
- [Comprobar DKIM](comprobar-dkim.md)
- [Registros MX de un dominio](registros-mx-de-un-dominio.md)
