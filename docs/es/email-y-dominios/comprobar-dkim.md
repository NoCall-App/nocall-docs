# Comprobar DKIM

> Página original: [nocall.io/es/documentacion/comprobar-dkim](https://nocall.io/es/documentacion/comprobar-dkim) · API · Pro · Actualizado 2026-10-28

**Cobertura:** Funciona con dominios de cualquier país. Sin selector probamos los de los grandes proveedores (Google, Microsoft 365, Zoho, Proton, Fastmail, Mailchimp y otros) y los nombres genéricos habituales, 33 en total. Las claves se leen como lo hacen los servidores de correo (RFC 6376): RSA y Ed25519.

**[Abrir la herramienta en nocall.io](https://nocall.io/es/comprobar-dkim)**

## Para qué sirve

Revisa las claves DKIM de un dominio con un selector o con los más habituales: el tipo de cada clave, su tamaño en bits y si está en pruebas o retirada.

## Requisitos

Cualquiera puede leer estas guías, sin cuenta. Algunas herramientas requieren Pro; se indica en cada guía.

DKIM permite a un dominio firmar su correo con una clave publicada en el DNS, para que los servidores comprueben que un mensaje viene de ese dominio y no se ha alterado. Cada clave está bajo un nombre llamado selector. Escribe un dominio y, si lo sabes, el selector; sin él probamos 33 selectores habituales.

## Cómo usarlo

1. Abre un email enviado por ese dominio y muestra el original o las cabeceras (en Gmail: los tres puntos y «Mostrar original»).
2. Busca la cabecera «DKIM-Signature»: «d=» es el dominio y «s=» es el selector, por ejemplo s=selector1.
3. Escribe el dominio y el selector y pulsa «Comprobar DKIM». Sin selector probamos 33 habituales, como default, google, selector1 o k1.

## Ejemplo ficticio

> [!NOTE]
> Ejemplo inventado: no representa una consulta real. No llames ni abras sus enlaces.

**Ejemplo ficticio**

```
selector1._domainkey.example.com
```

## Interpretar el resultado

El dominio firma su correo con DKIM: Hemos encontrado su clave pública: los servidores pueden comprobar que sus mensajes vienen de este dominio y no se han alterado por el camino.

Hay claves DKIM, con avisos: Hemos encontrado al menos una clave, pero alguna está retirada, en pruebas o es demasiado débil. Tienes los detalles debajo de cada clave.

No hay ninguna clave DKIM en los selectores habituales: Eso no demuestra que el dominio no use DKIM: puede usar otro selector. Lo encontrarás en la cabecera «DKIM-Signature: s=» de un email que te haya enviado. Escríbelo en «Selector» y vuelve a comprobar.

No hay ninguna clave DKIM en ese selector: Revisa cómo está escrito: el selector es el valor «s=» de la cabecera «DKIM-Signature», y el dominio es su valor «d=».

La clave está vacía (p=): este selector está retirado y ya no firma correo.

La clave está en modo de pruebas (t=y): el dominio pide que no se actúe si la firma falla.

La clave RSA tiene menos de 1024 bits: se puede romper y muchos servidores no la aceptan.

La clave RSA tiene 1024 bits: aún se acepta, pero se recomiendan 2048.

La clave solo admite SHA-1, un algoritmo antiguo que ya no se considera seguro.

El registro de la clave tiene un error y no se puede leer.

El tipo de clave no es RSA ni Ed25519, así que los servidores no pueden usarla.

## Limitaciones

> [!WARNING]
> Eso no demuestra que el dominio no use DKIM: puede usar otro selector. Lo encontrarás en la cabecera «DKIM-Signature: s=» de un email que te haya enviado. Escríbelo en «Selector» y vuelve a comprobar.

Leemos los registros DNS públicos del dominio. Si escribes una dirección de email o un enlace, solo sale de tu navegador su dominio. No guardamos el dominio que consultas.

## Si algo falla

Eso no parece un dominio público. Prueba con algo como ejemplo.com.

El selector solo puede llevar letras, números, guiones, guiones bajos y puntos.

El DNS no ha respondido a tiempo. Vuelve a intentarlo en unos segundos.

Has hecho muchas comprobaciones seguidas. Espera un minuto y vuelve a probar.

## Usar con la API

> [!WARNING]
> Necesita una clave de API y créditos. Cada llamada completada cuesta 1 crédito, aunque no haya datos. Una cuenta Pro activa incluye 20 créditos por mes natural UTC, compartidos por todas las rutas de la API y que se gastan primero; los créditos mensuales que no uses no se acumulan. Los créditos que compras en tu cuenta funcionan sin Pro y no caducan.

> [!NOTE]
> Los errores nunca se cobran: 401 invalid\_api\_key (clave ausente o no válida), 403 pro\_required (sin créditos de Pro ni créditos comprados), 422 entrada no válida, 429 quota\_exceeded (sin créditos), rate\_limit\_exceeded o ai\_busy (la IA de sms-check está al límite de su capacidad), 503 tool\_warming (los datos aún se están preparando) o tool o proveedor no disponible. Tras un 429 o un 503, reintenta cuando hayan pasado los segundos del encabezado Retry-After.

Las claves DKIM de un dominio en un selector, o en unos 33 selectores habituales si no se indica ninguno: el tipo de cada clave (rsa o ed25519), su tamaño en bits y si está en pruebas o revocada. none\_found no demuestra que el dominio no tenga DKIM: puede usar otro selector. No se guarda nada.

Envía el cuerpo JSON a la ruta propia de la tool, o a POST /v2/tools añadiendo el campo tool. Ambas rutas devuelven el mismo resultado.

**Endpoint**

```
POST https://api.nocall.io/v2/dkim-check
POST https://api.nocall.io/v2/tools  {"tool":"dkim-check","domain":"example.com","selector":"s1"}
```

### Parámetros

| Nombre | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| domain | string (1–320) | Sí | Un dominio, o una dirección de email o un enlace del que se usa el dominio, hasta 320 caracteres. Solo nombres públicos: las direcciones IP, los nombres de una sola etiqueta y los de uso especial (.local, .internal, .test…) dan un 422. |
| selector | string (1–120) | No | El selector: la etiqueta s= de una cabecera DKIM-Signature, hasta 120 caracteres. Sin él, se prueban unos 33 selectores habituales. |

```bash
REQUEST_ID="$(uuidgen)" && [ -n "$REQUEST_ID" ] &&
curl --request POST 'https://api.nocall.io/v2/dkim-check' \
  --header "Authorization: Bearer $NOCALL_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: $REQUEST_ID" \
  --data '{"domain":"example.com","selector":"s1"}'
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
    'https://api.nocall.io/v2/dkim-check',
    method='POST',
    data=json.dumps({'domain': 'example.com', 'selector': 's1'}).encode(),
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

const response = await fetch('https://api.nocall.io/v2/dkim-check', {
  method: 'POST',
  headers: {
    Authorization: 'Bearer ' + apiKey,
    'Content-Type': 'application/json',
    'Idempotency-Key': requestId,
  },
  body: JSON.stringify({ domain: 'example.com', selector: 's1' }),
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
    "tool": "dkim-check",
    "result": {
      "domain": "example.com",
      "domainAscii": "example.com",
      "selectorGiven": true,
      "selectorsTried": 1,
      "keys": [
        {
          "selector": "s1",
          "keyType": "rsa",
          "keyBits": 2048,
          "testing": false,
          "revoked": false,
          "valid": true,
          "signals": []
        }
      ],
      "signals": [],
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
| selectorGiven | boolean | Si se indicó un selector; si no, se probaron los habituales. |
| selectorsTried | integer | Cuántos selectores se consultaron. |
| keys | array\<object> | Cada selector que publica una clave: selector, keyType (rsa o ed25519), keyBits (256 en ed25519), testing (t=y), revoked (p= vacío), valid y sus señales (revoked\_key, testing\_mode, weak\_key, short\_key, sha1\_only, syntax\_error o unknown\_key\_type). |
| signals | array\<"none\_found"> | none\_found: ninguna clave en el selector indicado ni en los habituales (puede que se use otro selector). |
| attention | boolean | Si el resultado merece una revisión: no se encontró ninguna clave, o alguna no es válida, está revocada, en pruebas o es débil. |

- [Referencia de la API](../api/api.md)

## Preguntas frecuentes

**¿Qué es DKIM?**

DomainKeys Identified Mail: el servidor que envía firma cada email con una clave privada y el dominio publica la clave pública en el DNS. El servidor que lo recibe comprueba la firma: si cuadra, el email viene de ese dominio y no se ha cambiado por el camino.

**¿Qué es un selector?**

El nombre bajo el que se publica una clave, en selector.\_domainkey.ejemplo.com. Un dominio puede tener varios, uno por proveedor o por cada cambio de clave. Aparece como «s=» en la cabecera «DKIM-Signature» de cada email.

**¿Por qué no encuentra ninguna clave si el dominio usa DKIM?**

Los selectores pueden tener cualquier nombre y el DNS no permite listarlos. Probamos 33 habituales; si el dominio usa otro, escríbelo en «Selector». Por eso «no encontrada» no demuestra que no haya DKIM.

**¿Qué significan 1024 y 2048 bits?**

El tamaño de la clave RSA: cuanto más larga, más difícil de romper. 1024 bits aún se acepta, pero lo recomendado son 2048. Por debajo de 1024, muchos servidores ignoran la firma.

## Guías relacionadas

- [Comprobar DMARC](comprobar-dmarc.md)
- [Comprobar SPF](comprobar-spf.md)
- [¿Es real este email?](../enlaces-webs-y-email/es-real-este-email.md)
