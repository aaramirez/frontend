---
titulo: "Consumir APIs REST con los lineamientos de referencia"
curso: "Frontend"
posicion: "Capítulo 05 de 13"
url: https://aaramirez.github.io/frontend/05-consumir-apis.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Consumir APIs REST con los lineamientos de referencia

*El panel de pedidos ya sabe dónde guardar cada dato; ahora tiene que pedírselo a la API de Diego Paz sin repetir en cada componente cómo se arma una petición, qué significa un 409 o qué hacer cuando la red se cae a la mitad de un pago. Este capítulo construye un solo cliente HTTP para toda la aplicación: abre el sobre data, convierte cada error en algo que la persona entiende y que soporte puede rastrear con su traceId, pagina con el cursor, reintenta sin crear pedidos dobles gracias a la clave de idempotencia, sigue un pago que tarda con 202 Accepted y Server-Sent Events, renueva el token sin que nadie lo note y muestra los estados de carga, vacío y error.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/05-consumir-apis.html.

## Un cliente HTTP para toda la aplicación

Olga Montoya ya tiene el panel de pedidos de Tienda Ejemplo partido en componentes y con su estado ordenado, como vio el [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html). Ahora necesita los datos de verdad, los de la API REST de pedidos que construyó Diego Paz en [Backend y APIs](https://aaramirez.github.io/backend/temario.html). La tentación es escribir `fetch('/api/v1/pedidos')` dentro de la lista, otro `fetch` en el detalle, otro en el formulario de pedido nuevo, y resolver en cada lugar cómo se lee la respuesta. Al mes, el panel tiene veinte llamadas a `fetch` y cada una maneja los errores a su manera: una muestra «Error», otra no muestra nada, otra se queda girando para siempre.

> **Imagínalo así.** Piensa en la ventanilla de un consulado. El que llega no habla con cada oficina del edificio: entrega sus papeles en una sola ventanilla, y la persona que atiende sabe qué formulario va a qué oficina, qué sello falta, cuánto hay que esperar y cómo explicar un rechazo en palabras simples. Si mañana cambia una regla, se le avisa a la ventanilla, no a cada visitante. Un cliente HTTP único es esa ventanilla entre los componentes y la API.

Un **cliente HTTP** (*HTTP client*) es el código que arma las peticiones, las envía y lee las respuestas. El navegador trae uno de fábrica, **`fetch`** (*Fetch API*), definido por el estándar Fetch del WHATWG y disponible en todos los navegadores actuales y en Node, que lo incluye desde la versión 18. Su historia, desde `XMLHttpRequest` y AJAX, está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/06-ajax.html), y las promesas y `async`/`await` que usa, en [JavaScript](https://aaramirez.github.io/javascript/temario.html). `fetch` es deliberadamente básico: no lanza un error cuando el servidor responde `404` o `500` (solo cuando no hay respuesta), no sabe nada del sobre `data`, no reintenta y no conoce tu token.

La regla de este capítulo es que **ningún componente llama a `fetch`**. Llaman a un módulo de operaciones (`listar`, `crear`, `pagar`), y ese módulo usa un único cliente que concentra todo lo que el panel sabe de la API:

*Diagrama: **Un solo cliente HTTP entre los componentes y la API.** A la izquierda, tres componentes del panel (la lista de pedidos, el formulario de pedido nuevo y el seguimiento de un pago) llaman a funciones con nombre del negocio en `pedidos.js`: `listar`, `crear`, `pagar`. Todas pasan por una sola caja, `cliente.js`, con sus seis tareas apiladas: armar la URL y la consulta, poner `Authorization` e `Idempotency-Key`, abrir el sobre `data`, convertir el error en un `ErrorApi` con `traceId`, renovar el token y reintentar lo que se puede repetir. Solo esa caja toca `fetch`, que cruza la red hasta la API de pedidos de Diego. Abajo, la regla: los componentes hablan del negocio; el cliente habla HTTP.* ([ver el diagrama](https://aaramirez.github.io/frontend/05-consumir-apis.html#05-diagrama-1))

En el proyecto, el cliente vive en `cap05_consumir_apis/src/api/cliente.js` y se crea una vez:

```
// el token (sección del token)
const sesion = crearSesion();
// base "/api/v1", reintentos, sobre y errores
const cliente = crearCliente({ sesion });
// listar, ver, crear, cancelar, pagar
const api = crearApiPedidos(cliente);

// en un componente:
const r = await api.listar({ estado: "entregado", limite: 10 });
r.data;   // los pedidos
r.meta;   // { limite, total, siguienteCursor }
```

Hay bibliotecas públicas que hacen el papel de `crearCliente`: **axios**, el clásico, con interceptores para el token y los errores; **ky** y **ofetch**, envoltorios pequeños sobre `fetch` con reintentos; y **openapi-fetch**, que genera las funciones a partir del contrato OpenAPI de la API ([Backend y APIs, capítulo 15](https://aaramirez.github.io/backend/15-openapi.html)). El proyecto escribe el suyo en unas 90 líneas para que se vea cada decisión, pero la forma es la misma: un punto de entrada, configurado una vez.

Un detalle que el cliente resuelve sin que se note: la **cancelación**. Si Olga cambia el filtro de «entregado» a «pagado» antes de que llegue la primera respuesta, la primera ya no sirve, y si llega tarde puede pisar a la segunda. `fetch` acepta una señal de un **`AbortController`** (*controlador de cancelación*) y corta la petición; el cliente la pasa tal cual, y TanStack Query, que usa la lista, entrega una señal nueva por cada consulta y cancela la vieja.

### Práctica (en la terminal): Mira el sobre, el cursor y el traceId en la pestaña Red

Vas a levantar la API simulada con un retraso y algunas fallas, abrir el panel del capítulo y mirar cada petición con las herramientas de desarrollador. Necesitas Node 22.18 o más nuevo. Si ya tienes `panel-ejemplo` con su `npm install` de un capítulo anterior, entra a la carpeta y empieza por la línea que define `RETRASO_MS`.

```
# Windows (PowerShell)
curl.exe -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
tar -xf panel-ejemplo.zip
cd panel-ejemplo
npm install
$env:RETRASO_MS="1500"
$env:FALLAR="30"
npm run api

# macOS y Linux
curl -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
unzip panel-ejemplo.zip
cd panel-ejemplo
npm install
RETRASO_MS=1500 FALLAR=30 npm run api
```

Deja esa terminal abierta. En otra, desde `panel-ejemplo`, escribe `npx vite cap05_consumir_apis --config vite.config.js` y abre `http://localhost:5173`.

1. Abre las herramientas de desarrollador (F12), la pestaña **Red** (*Network*), y filtra por «Fetch/XHR». Recarga la página.
2. Toca la petición `pedidos?limite=10`: mira la respuesta, la cabecera `X-Trace-Id` y busca ese mismo valor en la terminal de la API.
3. Toca «Cargar más» y mira el parámetro nuevo de la petición. En la pestaña **Consola**, busca las líneas que empiezan con «reintento».
4. Al terminar, detén los dos procesos con Ctrl+C. En PowerShell, borra las variables con `Remove-Item Env:RETRASO_MS, Env:FALLAR`.

**Qué observar:** mientras la API tarda 1,5 s ves tres barras grises y «Cargando pedidos…». La respuesta trae `data` con diez pedidos y `meta` con `"limite": 10`, `"total": 40` y `"siguienteCursor": "MTA"`, y la tabla dice «10 de 40 pedidos». «Cargar más» pide `pedidos?limite=10&cursor=MTA`. Cada respuesta trae un `X-Trace-Id` de 16 caracteres que la terminal de la API anota junto a la ruta. Con `FALLAR=30`, cerca de una de cada tres peticiones responde `503`, y la consola dice `reintento 1 en 2000 ms por 503 servicio-no-disponible`: el cliente esperó los 2 s que pidió la cabecera `Retry-After` y volvió a intentar, sin que la tabla mostrara un error. Las peticiones van a `localhost:5173/api/...`: el servidor de desarrollo de Vite las reenvía a la API del puerto 8000.

## El sobre de respuesta: `data` en el éxito y errores con `traceId`

La API de pedidos sigue los lineamientos de referencia del [capítulo 14 de Backend y APIs](https://aaramirez.github.io/backend/14-lineamientos.html): el éxito va dentro de un **sobre** (*envelope*), `{"data": …}`, con `meta` al lado cuando es una lista, y el error tiene siempre la misma forma:

```
{
  "error": {
    "codigo": "pedido-invalido",
    "mensaje": "El pedido no cumple las reglas.",
    "detalles": [{"campo": "lineas[0].cantidad", "problema": "fuera-de-rango"}]
  },
  "traceId": "59f1fba4cbb00649"
}
```

Del lado del servidor, ese capítulo explica por qué cada campo es como es. Del lado del cliente, el trabajo es el inverso: **abrir el sobre una sola vez**, en el cliente, para que ningún componente escriba `respuesta.data.data` ni se pregunte si el error vino en `error.message` o en `error.mensaje`. El cliente devuelve `{ data, meta }` cuando el código de estado es 2xx, y en cualquier otro caso lanza un **`ErrorApi`**, una clase propia que hereda de `Error` y trae todo lo que el resto del panel necesita:

```
async function leerError(resp) {
  let cuerpo = null;
  try { cuerpo = await resp.json(); }
  catch { /* un proxy puede responder HTML: no hay sobre */ }
  return new ErrorApi({
    estado: resp.status,                // 0 si no hubo respuesta
    codigo: cuerpo?.error?.codigo ?? "error-desconocido",
    mensaje: cuerpo?.error?.mensaje ?? `El servidor respondió ${resp.status}.`,
    detalles: cuerpo?.error?.detalles ?? [],   // un problema por campo
    traceId: cuerpo?.traceId ?? resp.headers.get("X-Trace-Id"),
    reintentarEn: Number(resp.headers.get("Retry-After")) || null,
  });
}
```

Tres decisiones están escondidas en esas líneas. La primera: la interfaz decide qué hacer con el **`codigo`**, nunca buscando palabras dentro del mensaje. Si mañana Diego cambia «El pedido no cumple las reglas» por «Revisa el pedido», el panel no se rompe. La segunda: el cuerpo puede no ser el sobre. Un balanceador caído, un proxy de la empresa o un error 502 del servidor de desarrollo responden HTML, y el cliente tiene que fallar con elegancia, con un código genérico y el número de estado. La tercera: el **`traceId`** se busca en el cuerpo y, si no está, en la cabecera `X-Trace-Id`, que la API pone en todas las respuestas.

El `traceId` no es un detalle técnico para esconder. Es lo que convierte un «me salió un error» en una búsqueda de cinco segundos. Cuando alguien del equipo de atención llama a Olga, ella no necesita que le describan la pantalla: le basta el código que el panel muestra junto al mensaje, y Diego encuentra en el registro del servidor la línea exacta, con la hora y la ruta. Por eso el panel lo muestra en los errores del servidor, en letra chica y con la frase «si llamas a soporte, dicta este código». No lo muestra en un error de validación, donde la persona sabe qué corregir.

La API simulada agrega `total` en `meta` (`"total": 40`) porque su muestra es pequeña. Los lineamientos no lo piden, y con razón: contar todos los pedidos de un filtro obliga a la base a recorrerlos. Un panel que se diseña para la API real no promete «página 3 de 87»; dice «10 de 40» solo si el total viene, y si no, solo ofrece «Cargar más».

## Cada código de estado y qué ve la persona

El código de estado es lo primero que mira el cliente, y el [capítulo 14 de Backend y APIs](https://aaramirez.github.io/backend/14-lineamientos.html) fija cuál usa la API en cada caso. Del lado de la interfaz, cada código responde a tres preguntas: ¿se puede reintentar?, ¿qué le digo a la persona?, ¿qué botón le ofrezco? La función `mensajeParaPersona` de `errores.js` las contesta en un solo lugar:

| Código | Qué hace el cliente | Qué ve la persona |
|---|---|---|
| `200`, `201` | abre el sobre y devuelve `data` | los datos; tras crear, «Pedido 60234 creado» |
| `202` | devuelve `data` y el `Location` del recurso de estado | una barra de avance (sección de las asíncronas) |
| `400` | no reintenta: va a dar lo mismo | «No pudimos hacer esa búsqueda. Es un error del panel, no tuyo», con el `traceId` |
| `401` | renueva el token una vez y repite; si no puede, se rinde | «Tu sesión terminó» y un botón para iniciar sesión |
| `403` | no reintenta | «Tu usuario no puede hacer esto» |
| `404` | no reintenta | el mensaje del servidor: «No existe el pedido 60235» |
| `409` | no reintenta | el mensaje del servidor y «Recarga para ver cómo está ahora» |
| `422` | no reintenta; pasa `detalles` al formulario | cada campo marcado con su problema ([capítulo 6](https://aaramirez.github.io/frontend/06-formularios.html)) |
| `429` | espera lo que diga `Retry-After` y reintenta | si se agotan los intentos, «Espera unos segundos» |
| `500` | no reintenta | «Algo falló de nuestro lado», con el `traceId` |
| `502`, `503`, `504`, sin respuesta | reintenta con espera creciente, si repetir es seguro | nada, si el reintento funciona; si no, «Algo falló» y «Reintentar» |

Dos filas merecen una explicación. El `409 Conflict` no es un error de nadie: la petición era correcta cuando Olga la pensó, pero el mundo cambió. Si intenta cancelar el pedido 59521 y la API responde `pedido-no-cancelable` porque ya está entregado, el panel no debe decir «Error 409»: debe repetir el mensaje del servidor, «El pedido 59521 está entregado y ya no se puede cancelar», y ofrecer recargar para ver el estado actual. Y el `500` no se reintenta solo, a diferencia del `503`: un `503` dice «estoy sobrecargado, vuelve luego», y un `500` dice «algo se rompió adentro», que rara vez se arregla en un segundo.

*Diagrama: **Del código de estado a lo que ve la persona.** Un árbol que empieza en «llegó una respuesta». ¿Es 2xx? Por el sí, en verde, «abrir el sobre y mostrar `data`», con el `202` aparte hacia «seguir el recurso de estado». Por el no, tres ramas. En morado, «se arregla solo»: `401 token-vencido` (renovar y repetir), `429`, `502`, `503`, `504` y la falta de respuesta (esperar y reintentar si es seguro). En naranja, «la persona tiene que hacer algo»: `401` sin refresco (iniciar sesión), `409` (recargar), `422` (corregir los campos marcados). En gris, «no hay nada que hacer, pero hay que decirlo bien»: `400`, `403`, `404` y `500`, los del servidor con el `traceId` visible. Abajo, la regla: el programa decide con el código; la persona lee el mensaje.* ([ver el diagrama](https://aaramirez.github.io/frontend/05-consumir-apis.html#05-diagrama-2))

> **Laboratorio interactivo: Un cliente que maneja cada código de estado**
>
> Elige la operación (leer la lista de pedidos, crear el pedido 60234 con clave de idempotencia o crearlo sin clave) y la respuesta del servidor en el primer intento: desde un `200` con datos o una lista vacía hasta un `409`, un `422` con detalles, un `503` con `Retry-After`, una red caída o una respuesta que se pierde. Decide si el servidor se recupera en el segundo intento. Mira cada intento con sus cabeceras y su espera, la decisión del cliente y lo que muestra el panel. Las esperas usan el mismo azar fijo de las pruebas del proyecto (la mitad del máximo).
>
> Respuesta del servidor en el primer intento:
>
> Se usa en la página: https://aaramirez.github.io/frontend/05-consumir-apis.html#05-lab-1

## Paginación, filtros y orden en la interfaz

La lista de pedidos pagina por **cursor** (*cursor pagination*): cada respuesta trae en `meta.siguienteCursor` un marcador opaco que el cliente devuelve tal cual para pedir la página siguiente, y la cabecera `Link` con `rel="next"` repite lo mismo para quien prefiera leer cabeceras. El [capítulo 14 de Backend y APIs](https://aaramirez.github.io/backend/14-lineamientos.html) explica por qué el cursor no repite ni salta pedidos cuando la lista cambia mientras se lee. La consecuencia para la interfaz es una sola, y conviene aceptarla desde el diseño: **con cursor no hay «ir a la página 7»**. Hay «Cargar más» o el desplazamiento infinito (*infinite scroll*), que pide la página siguiente cuando la persona llega al final.

TanStack Query, que el [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html) presentó para el estado del servidor, trae una consulta pensada para esto, **`useInfiniteQuery`** (*consulta infinita*). Guarda las páginas en orden y sabe cuál es la siguiente:

```
const consulta = useInfiniteQuery({
  // otra combinación de filtros, otra entrada en la caché
  queryKey: ["pedidos", filtros, limite],
  queryFn: ({ pageParam, signal }) =>
    api.listar({ ...filtros, limite, cursor: pageParam }, signal),
  initialPageParam: undefined,          // la primera página va sin cursor
  // siguienteCursor null: no hay más páginas
  getNextPageParam: (ultima) => ultima.meta?.siguienteCursor ?? undefined,
  retry: false,                         // reintenta el cliente único
});
const pedidos = consulta.data?.pages.flatMap((p) => p.data) ?? [];
```

Los **filtros** y el **orden** entran en la clave de la consulta. Cuando Olga elige «entregado», la clave cambia, TanStack Query cancela la petición anterior con su `signal` y empieza desde la primera página del filtro nuevo; si vuelve a «todos», encuentra esa lista en caché y la muestra al instante mientras la revalida. Los valores viajan como parámetros de la consulta con los nombres de la API (`estado`, `clienteId`, `q`, `orden`), y el cliente quita los vacíos: un filtro «todos» no manda `estado=`, y la primera página no manda `cursor=undefined`, un texto que el servidor intentaría leer como cursor.

Dos detalles completan la lista. El campo de búsqueda no consulta en cada tecla: espera a que la persona toque «Buscar» (o, en otras interfaces, a que deje de escribir unos cientos de milisegundos, la técnica llamada *debounce*). Y los filtros pueden vivir en la URL, como `?estado=entregado`, para que Olga comparta con un compañero exactamente la lista que está mirando; cómo se hace eso con el enrutador está en el [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html).

## Reintentos seguros con clave de idempotencia

La red falla de dos maneras que el cliente no puede distinguir: la petición no llegó, o llegó, el servidor hizo el trabajo, y la respuesta se perdió de vuelta. Para una lectura da igual: un `GET` se repite y listo, porque leer dos veces no cambia nada. Para `POST /api/v1/pedidos` es la diferencia entre un pedido y dos. El [capítulo 16 de Backend y APIs](https://aaramirez.github.io/backend/16-idempotencia.html) lo resuelve del lado del servidor con la cabecera **`Idempotency-Key`**: el servidor guarda la respuesta de la primera petición con cada clave y se la devuelve a las repeticiones, con `Idempotent-Replayed: true`, sin volver a crear nada. Al cliente le toca la otra mitad, y tiene sus reglas:

1. **Una clave por intención, no por intento.** La clave se genera cuando Olga toca «Crear», con `crypto.randomUUID()`, y se guarda mientras ese pedido no se confirme. Cada reintento manda la misma. Generarla dentro del bucle de reintentos es el error más común, y anula todo. En el componente, la clave vive en un `useRef` o en un `useMemo`, no en una variable que se recalcula en cada render.
2. **Se reintenta solo lo que puede cambiar**: sin respuesta, `408`, `429`, `502`, `503`, `504` y `409 peticion-en-curso`. Un `422` o un `409 pedido-no-cancelable` darán lo mismo siempre.
3. **Solo se reintenta lo que es seguro repetir**: `GET`, `PUT` y `DELETE` por naturaleza, y `POST` únicamente si lleva clave. Un `POST` sin clave que falla se le informa a la persona; no se adivina.
4. **Se espera cada vez más, con azar y con tope.** Es la **espera exponencial con variación aleatoria** (*exponential backoff with jitter*): el máximo se duplica (0,5 s, 1 s, 2 s, 4 s…, hasta 8 s) y la espera real se elige al azar entre cero y ese máximo, para que mil navegadores que fallaron juntos no vuelvan juntos. Si el servidor manda `Retry-After`, se espera al menos eso.
5. **Hay un límite**: cuatro intentos en el panel. Después, la verdad: «No pudimos confirmar el pedido».

```
if (!error.reintentable || !sePuedeRepetir || intento + 1 >= maxIntentos) {
  throw error;
}
const exponencial = Math.min(tope, esperaBase * 2 ** intento);
const pedida = (error.reintentarEn ?? 0) * 1000;   // Retry-After, en ms
const espera = Math.max(azar() * exponencial, pedida);
await esperar(espera);   // y vuelve a pedir, con la MISMA Idempotency-Key
```

*Diagrama: **Una respuesta perdida y un reintento con la misma clave.** Tres participantes: el panel, la red y la API de pedidos. ① Olga toca «Crear»; el panel genera la clave `olga-60234-1` y manda `POST /api/v1/pedidos` con `Idempotency-Key`. ② La API crea el pedido 60234 y guarda la respuesta con la clave. ③ La respuesta se pierde en la red (cruz naranja): el panel recibe «sin respuesta». ④ El cliente espera y reintenta con **la misma** clave. ⑤ La API encuentra la clave y devuelve el `201` guardado con `Location: /api/v1/pedidos/60234` e `Idempotent-Replayed: true`, sin crear otro. A la derecha, la cuenta: un clic, dos peticiones, un pedido. Abajo, en gris, el mismo caso sin clave: dos pedidos, 60234 y 60235.* ([ver el diagrama](https://aaramirez.github.io/frontend/05-consumir-apis.html#05-diagrama-3))

El cliente único es el lugar natural para esto, y TanStack Query también sabe reintentar. Conviene que reintente uno solo: si los dos lo hacen, cuatro intentos del cliente por cuatro de la consulta son dieciséis peticiones contra un servidor que ya está en problemas. El panel apaga los reintentos de TanStack Query (`retry: false`) y deja la política en el cliente, que sabe qué es seguro repetir.

### Práctica (en la terminal): Pierde una respuesta y reintenta con la misma clave

La variable `PERDER=100` hace que la API simulada cree el pedido y corte la conexión sin responder, solo en la primera ejecución de cada `POST` con clave: el caso exacto que la clave de idempotencia resuelve. En una terminal, desde `panel-ejemplo`:

```
# Windows (PowerShell)
$env:PERDER="100"
npm run api

# macOS y Linux
PERDER=100 npm run api
```

En otra terminal, también desde `panel-ejemplo`:

```
# Windows (PowerShell)
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: olga-60234-1" -d "@cap05_consumir_apis/pedido-60234.json"
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: olga-60234-1" -d "@cap05_consumir_apis/pedido-60234.json"
curl.exe -s http://localhost:8000/api/v1/pedidos/60235
npx vitest run cap05_consumir_apis

# macOS y Linux
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: olga-60234-1" -d "@cap05_consumir_apis/pedido-60234.json"
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -H "Idempotency-Key: olga-60234-1" -d "@cap05_consumir_apis/pedido-60234.json"
curl -s http://localhost:8000/api/v1/pedidos/60235
npx vitest run cap05_consumir_apis
```

1. Compara lo que imprime el primer `curl` con lo que anota la terminal de la API.
2. En el segundo, busca `Location` e `Idempotent-Replayed`.
3. El tercero pregunta por un pedido que existiría si se hubiera creado dos veces.
4. Al terminar, detén la API con Ctrl+C (en PowerShell, después `Remove-Item Env:PERDER`).

**Qué observar:** el primer `curl` termina con `curl: (52) Empty reply from server`, pero la terminal de la API anota el `POST` y la línea «respuesta perdida a propósito»: el pedido se creó y nadie se enteró. El segundo responde `201 Created` con `Location: /api/v1/pedidos/60234` e `Idempotent-Replayed: true`. El tercero responde `404` con `pedido-no-encontrado`: hay un solo pedido. Las pruebas terminan con `Test Files 3 passed (3)` y `Tests 25 passed (25)`; una de ellas hace lo mismo con el cliente del panel (un reintento por `sin-conexion` y la respuesta repetida) y otras comprueban la espera exponencial y el `Retry-After` sin esperar de verdad.

## Operaciones asíncronas con `202 Accepted` y avisos por SSE

Algunas operaciones no terminan mientras dura una petición. Cuando Olga cobra el pedido 60234, la API le pide el cobro a la Pasarela Ejemplo, espera su confirmación, registra el pago y avisa a inventario y envíos: en la API simulada, cinco pasos de un segundo. Ninguna petición HTTP debería quedarse abierta esperando eso. El [capítulo 17 de Backend y APIs](https://aaramirez.github.io/backend/17-asincronas-y-webhooks.html) explica la respuesta del servidor: **`202 Accepted`** (aceptado, todavía no terminado) con un `Location` que apunta a un **recurso de estado** (*status resource*) y `Retry-After: 1`:

```
POST /api/v1/pedidos/60234/pagos
{"metodo": "tarjeta"}

202 Accepted
Location: /api/v1/pedidos/60234/pagos/61562
Retry-After: 1

{"data": {"pagoId": 61562, "estado": "pendiente", "avance": 0,
          "monto": {"monto": "90.80", "moneda": "USD"},
          "enlaces": {
            "estado": "/api/v1/pedidos/60234/pagos/61562",
            "eventos": "/api/v1/pedidos/60234/pagos/61562/eventos"}}}
```

Del lado de la interfaz, un `202` no es un éxito para celebrar: es una promesa de avisar. El panel cambia el botón «Pagar» por una barra de avance y tiene dos formas de enterarse de cómo va. La **consulta periódica** (*polling*) pregunta por el recurso de estado cada tanto, al ritmo que sugiere `Retry-After`, hasta que el estado deja de ser `pendiente`. Es simple y funciona en cualquier lado, pero desperdicia: preguntar cada medio segundo por un pago de seis segundos son doce peticiones para enterarse de una noticia. **Server-Sent Events** (SSE, eventos enviados por el servidor) invierte la conversación: el navegador abre una sola petición con **`EventSource`**, el servidor la deja abierta con `Content-Type: text/event-stream` y escribe un evento cada vez que hay novedades:

```
const fuente = new EventSource(pago.enlaces.eventos);
// cada avance trae {avance: 40, paso: "…"}
fuente.addEventListener("avance", (e) => alAvanzar(JSON.parse(e.data)));
fuente.addEventListener("terminada", (e) => {
  fuente.close();  // si no se cierra, el navegador se reconecta solo
  alTerminar(JSON.parse(e.data));   // estado «aprobado», cobro PE-7F3A21
});
```

*Diagrama: **Un pago que tarda: `202`, recurso de estado y SSE.** Tres participantes: el panel, la API de pedidos y la Pasarela Ejemplo. ① El panel manda `POST …/60234/pagos` y en milisegundos recibe `202 Accepted` con `Location: …/pagos/61562`; muestra la barra en 0 %. ② El panel abre `GET …/61562/eventos` con `EventSource`; la conexión queda abierta (franja verde). ③ La API pide el cobro a la pasarela. ④ Llegan los eventos 1 a 5, uno por segundo: 20 %, 40 %, 60 %, 80 % y 100 %, cada uno con su `id` y su paso; la barra avanza. ⑤ El evento 6, `terminada`, trae `estado: aprobado` y el cobro `PE-7F3A21`; el panel cierra la conexión. Abajo, la misma espera con consulta periódica cada segundo: seis `GET` al recurso de estado. A la derecha, la duración: la petición del `POST`, milisegundos; el pago, seis segundos.* ([ver el diagrama](https://aaramirez.github.io/frontend/05-consumir-apis.html#05-diagrama-4))

Cada evento lleva un `id`. Si la conexión se corta (el wifi del celular, un proxy que cierra conexiones inactivas), el navegador se reconecta solo después de los milisegundos que indique el campo `retry` (la API manda `retry: 2000`) y agrega la cabecera **`Last-Event-ID`** con el último que recibió; el servidor sigue desde el siguiente, y el panel no pierde ningún avance. Si el navegador se rinde (el `readyState` de la fuente queda en `CLOSED`), la función `seguirPago` del proyecto pasa a la consulta periódica. Una limitación práctica: `EventSource` **no puede mandar cabeceras propias**, así que no puede mandar `Authorization`. Las salidas habituales son una cookie de sesión, que el navegador agrega solo; un token corto en la URL, que la API simulada acepta como `?access_token=` cuando exige token y que tiene el riesgo de quedar en los registros; o leer el flujo con `fetch` y un lector de flujos, como hacen algunas bibliotecas.

El componente que sigue el pago también debe **cerrar la conexión al desmontarse**: si Olga sale de la pantalla a la mitad, un `EventSource` abierto sigue recibiendo eventos para un componente que ya no existe. En `PagoEnCurso.jsx`, un `useEffect` devuelve la función que la cierra, el uso clásico de la limpieza de un efecto del [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html).

> **Laboratorio interactivo: Un pedido que tarda: síguelo con 202 Accepted y SSE hasta que termina**
>
> Paga el pedido 60234 y elige cómo seguirlo: consulta periódica (cada 0,5, 2 o 5 segundos) o SSE. Mueve el tiempo o tócalo con «Reproducir» y mira la línea de tiempo de las peticiones y los eventos, la barra de avance, cuántas peticiones hizo el panel, cuántas fueron inútiles y con cuánto atraso se enteró del final. Con SSE, corta la conexión en el segundo 2,5 y mira la reconexión con `Last-Event-ID`. Simulado, con los tiempos de la API del proyecto: cinco pasos de 1 s (`PASO_MS=1000`) y el final en el segundo 6.
>
> Se usa en la página: https://aaramirez.github.io/frontend/05-consumir-apis.html#05-lab-2

### Práctica (en la terminal): Sigue un pago con 202 y SSE, y retómalo con Last-Event-ID

Vas a crear el pedido 60234, pagarlo y escuchar sus eventos con `curl`, como los escucha el panel con `EventSource`. En una terminal, desde `panel-ejemplo`, levanta la API normal con `npm run api` (si en PowerShell quedó `PERDER`, bórrala antes con `Remove-Item Env:PERDER`). En otra, desde `panel-ejemplo`, escribe los cuatro primeros comandos seguidos, sin esperar:

```
# Windows (PowerShell)
curl.exe -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap05_consumir_apis/pedido-60234.json"
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap05_consumir_apis/pago.json"
curl.exe -s http://localhost:8000/api/v1/pedidos/60234/pagos/61562
curl.exe -N http://localhost:8000/api/v1/pedidos/60234/pagos/61562/eventos
curl.exe -N -H "Last-Event-ID: 4" http://localhost:8000/api/v1/pedidos/60234/pagos/61562/eventos
curl.exe -s http://localhost:8000/api/v1/pedidos/60234

# macOS y Linux
curl -s -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap05_consumir_apis/pedido-60234.json"
curl -i -X POST http://localhost:8000/api/v1/pedidos/60234/pagos -H "Content-Type: application/json" -d "@cap05_consumir_apis/pago.json"
curl -s http://localhost:8000/api/v1/pedidos/60234/pagos/61562
curl -N http://localhost:8000/api/v1/pedidos/60234/pagos/61562/eventos
curl -N -H "Last-Event-ID: 4" http://localhost:8000/api/v1/pedidos/60234/pagos/61562/eventos
curl -s http://localhost:8000/api/v1/pedidos/60234
```

1. En la respuesta del pago, busca el código, `Location` y `Retry-After`.
2. En la consulta al recurso de estado, lee `estado` y `avance`.
3. Mira cómo llegan los eventos del cuarto comando y cuándo termina.
4. Compara los eventos del quinto con los del cuarto. Al terminar, detén la API con Ctrl+C.

**Qué observar:** el pago responde `202 Accepted` al instante, con `Location: /api/v1/pedidos/60234/pagos/61562` y `Retry-After: 1`. La consulta muestra `"estado": "pendiente"` con un avance parcial (depende de cuánto tardaste). El cuarto comando empieza con `retry: 2000` y va imprimiendo bloques `id`, `event: avance` y `data` con el avance de 20 en 20, uno por segundo, hasta `id: 6` con `event: terminada`, `"estado": "aprobado"` y `"cobroId": "PE-7F3A21"`, y ahí `curl` termina solo. Si lo escribiste tarde, recibes todos los eventos juntos: el servidor los guarda. El quinto trae solo el 5 y el 6, porque `Last-Event-ID: 4` le dijo al servidor desde dónde seguir. El pedido 60234 quedó `pagado`. La opción `-N` le pide a `curl` que no guarde la salida en un búfer; sin ella, verías todo al final.

## El token de sesión y su renovación. El diseño de las APIs y la autenticación están en Backend y APIs

Cómo se emite un token, qué lleva un JWT por dentro, el flujo de OAuth 2.0 con PKCE y por qué los servicios validan pero no emiten está en el [capítulo 11 de Backend y APIs](https://aaramirez.github.io/backend/11-autenticacion.html). Aquí importa lo que hace la interfaz con el token. La API simulada trae un proveedor de identidad de juguete en `POST /api/auth/token`, que usa los nombres de OAuth 2.0 ([RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)) porque no es la API de pedidos sino el emisor: con el usuario `olga.montoya` y la clave de ejemplo entrega un **token de acceso** (*access token*) que vale 60 segundos, para verlo vencer (en producción, de 5 a 15 minutos), y un **token de refresco** (*refresh token*) que solo sirve para pedir otro token de acceso.

El cliente pone el token de acceso en cada petición, `Authorization: Bearer eyJ…`. Cuando vence, la API responde `401` con el código `token-vencido` y la cabecera `WWW-Authenticate`. Entonces el cliente pide uno nuevo con el refresco, **repite la petición** con el token nuevo y la persona no se entera. Si el refresco tampoco sirve, el cliente se rinde con el `401` y el panel ofrece iniciar sesión. El refresco **rota**: cada uso entrega uno nuevo e invalida el anterior, y si alguien usa uno viejo, el emisor anula toda la sesión, porque eso delata un robo.

*Diagrama: **El token vence a la mitad: dos peticiones, una sola renovación.** Cinco participantes: la lista, el detalle, el cliente único con su sesión, el proveedor de identidad y la API. ① La lista y el detalle piden datos casi al mismo tiempo con el token viejo. ② La API responde a las dos `401 token-vencido`. ③ El cliente pide **una** renovación (`grant_type=refresh_token`); la segunda petición vencida espera esa misma promesa en lugar de pedir otra (franja «una renovación en curso»). ④ El proveedor responde con un token de acceso y un refresco nuevos; el refresco viejo queda anulado. ⑤ El cliente repite las dos peticiones con el token nuevo y las dos reciben `200`. Abajo, en naranja, lo que pasa sin la renovación única: dos renovaciones con el mismo refresco, la segunda parece un robo y el proveedor anula la sesión.* ([ver el diagrama](https://aaramirez.github.io/frontend/05-consumir-apis.html#05-diagrama-5))

El detalle de la figura es el que más se olvida. Si al volver del almuerzo el token de Olga venció, la lista, el contador y el detalle fallan a la vez. Si cada uno renueva por su cuenta, el segundo usa un refresco que el primero ya rotó, y el proveedor, con razón, anula la sesión. La solución es una **renovación única** (*single-flight refresh*): la primera petición vencida inicia la renovación y guarda su promesa; las demás esperan esa misma promesa. En `sesion.js` son tres líneas:

```
renovar() {
  if (!renovando) {
    renovando = pedirToken({
      grant_type: "refresh_token", refresh_token: refresco,
    }).finally(() => { renovando = null; });
  }
  return renovando;   // todas las peticiones vencidas esperan la misma
},
```

¿Dónde guarda el panel los tokens? En memoria, en una variable del módulo. No en `localStorage`, que cualquier script de la página puede leer: un solo paquete de npm comprometido o una inyección de código (XSS) se lleva el token. Guardarlo en memoria tiene un costo, que al recargar la página hay que iniciar sesión de nuevo, y por eso en producción se prefiere que los tokens ni siquiera lleguen al navegador. El borrador de la IETF *OAuth 2.0 for Browser-Based Applications* recomienda un **backend para el frontend** (*Backend for Frontend*, BFF): un servidor pequeño del mismo dominio guarda los tokens y el navegador solo tiene una cookie `HttpOnly` que ningún script puede leer. Con un BFF, el cliente del panel no maneja tokens: maneja el `401` y ofrece volver a entrar.

## Estados de carga, vacío y error

Toda petición pasa por estados, y cada uno se tiene que ver. La lista del panel no tiene dos (cargando y listo) sino cuatro, y quien solo dibuja el caso feliz entrega una pantalla en blanco el día que la API tarda, una tabla con solo los encabezados el día que no hay pedidos y un spinner eterno el día que la red se cae.

*Diagrama: **Los estados de una petición.** Una máquina de estados con cuatro cajas. A la izquierda, «cargando» (gris, con barras de esqueleto). De ella salen tres flechas: «llegó `data` con elementos» a «éxito» (verde, la tabla); «llegó `data: []`» a «vacío» (morado, con dos variantes: «todavía no hay pedidos» y «ningún pedido coincide con los filtros» con un botón para quitarlos); «falló después de los reintentos» a «error» (naranja, con el mensaje, el `traceId` y «Reintentar»). De «error», «Reintentar» vuelve a «cargando». De «éxito», «cambian los filtros» vuelve a «cargando», y «revalidar» deja la tabla visible con un indicador pequeño (la caché muestra lo viejo mientras trae lo nuevo). Abajo, para cada estado, el rol de accesibilidad: `status` en cargando y vacío, `alert` en error.* ([ver el diagrama](https://aaramirez.github.io/frontend/05-consumir-apis.html#05-diagrama-6))

**Cargando.** Un **esqueleto** (*skeleton*), unas barras grises con la forma de lo que viene, se siente más rápido que un spinner y evita que la página salte cuando llegan los datos. Con `role="status"`, el lector de pantalla anuncia «Cargando pedidos…» sin interrumpir. TanStack Query distingue dos cargas: `isPending` (no hay nada que mostrar todavía) e `isFetching` (hay datos viejos y se están revalidando). En la segunda no se borra la tabla: se mantiene y, si acaso, se muestra un indicador pequeño.

**Vacío.** No es lo mismo «Todavía no hay pedidos» que «Ningún pedido coincide con estos filtros». El primero es el estado de una tienda nueva; el segundo es una búsqueda sin suerte, y merece un botón «Quitar los filtros». El componente `Vacio` recibe `hayFiltros` y elige.

**Error.** El mensaje dice qué pasó en palabras de la persona, el `traceId` va cuando el problema es del servidor y el botón ofrece lo que tiene sentido según el código: «Reintentar» después de un `503`, «Iniciar sesión» después de un `401`, nada después de un `403`. Con `role="alert"`, el lector de pantalla lo anuncia en cuanto aparece; cómo se escriben esos avisos sin abrumar es del [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html). Y un error al pedir la página siguiente no borra las veinte filas que ya se ven: se avisa debajo, junto al botón.

```
{consulta.isPending ? (
  <Cargando />
) : consulta.isError ? (
  <PanelError error={consulta.error} alReintentar={() => consulta.refetch()} />
) : pedidos.length === 0 ? (
  <Vacio hayFiltros={hayFiltros} alQuitarFiltros={quitarFiltros} />
) : (
  <TablaDePedidos pedidos={pedidos} />
)}
```

Las pruebas de `ListaPedidos.test.jsx` recorren los cuatro estados con una API falsa: el esqueleto antes de los datos, «Cargar más» con el cursor `Mg`, las dos clases de vacío y un `503` con su `traceId` que se resuelve con «Reintentar». Cómo se escriben esas pruebas, y cómo se simula la red con MSW, es del [capítulo 11](https://aaramirez.github.io/frontend/11-pruebas.html).

> **En la práctica.** Los clientes que se usan en producción hacen lo mismo que el del proyecto, con otros nombres. Los SDK oficiales de las pasarelas de pagos generan una clave de idempotencia por operación, la reutilizan en sus reintentos automáticos y esperan con *backoff*; la documentación de Stripe, por ejemplo, lo describe para sus bibliotecas oficiales. TanStack Query trae reintentos (tres por omisión, con espera exponencial), cancelación con `AbortSignal` y la distinción entre `isPending` e `isFetching`, y por eso muchos equipos solo agregan encima el sobre y la traducción de errores. axios lleva años resolviendo la renovación del token con interceptores, y la receta de la renovación única aparece en casi todas sus guías. Lo que ninguna biblioteca decide por el equipo es la tabla de «qué ve la persona» de la sección de los códigos: eso es diseño, y conviene escribirlo una vez, junto al cliente, antes de que cada pantalla invente el suyo.

## Lo que te llevas

**Un solo cliente de API que traduce el contrato del servidor a estados que la interfaz entiende.** Los componentes no llaman a `fetch`: llaman a funciones del negocio que usan un único cliente. Ese cliente arma la URL sin los filtros vacíos, pone el token y la clave de idempotencia, abre el sobre `data` y convierte cada error en un `ErrorApi` con su `codigo` para el programa, su `mensaje` para la persona, sus `detalles` para el formulario y su `traceId` para soporte. Cada código de estado tiene su respuesta en la interfaz: reintentar con espera exponencial lo que puede cambiar, renovar el token una sola vez ante `token-vencido`, pedir que se corrija un `422` y repetir el mensaje del servidor en un `409`. La lista pagina con el cursor y «Cargar más», con los filtros en la clave de la caché. Un `POST` se reintenta solo con una clave por intención. Un trabajo largo responde `202` y se sigue con SSE, que retoma con `Last-Event-ID`. Y toda petición muestra sus cuatro estados: cargando, éxito, vacío y error. El capítulo siguiente usa este cliente para mandar el formulario de pedido nuevo.

## Pruébate

### Pruébate

- **¿Por qué conviene que ningún componente llame a `fetch` directamente?**
  Respuesta: Porque cada uno resolvería a su manera el sobre, los errores, el token y los reintentos. Con un cliente único, esas decisiones se toman una vez, y un cambio en la API se arregla en un solo lugar.
- **¿Por qué la interfaz decide con `error.codigo` y no con `error.mensaje`?**
  Respuesta: El código es estable y está hecho para programas; el mensaje es para personas y puede cambiar de redacción o de idioma sin aviso.
- **El cliente recibe `503` con `Retry-After: 2` en un `GET`, y su espera exponencial calculó 250 ms. ¿Cuánto espera?**
  Respuesta: 2 segundos: se espera el máximo entre la espera calculada y lo que pide el servidor.
- **¿Por qué un `POST` sin `Idempotency-Key` que se queda sin respuesta no se reintenta?**
  Respuesta: Porque el cliente no sabe si el servidor creó el pedido. Repetirlo podría crear dos. Con la clave, el servidor reconoce la repetición y devuelve la respuesta guardada.
- **¿Qué problema evita la renovación única del token?**
  Respuesta: Que varias peticiones vencidas a la vez renueven cada una por su cuenta: la segunda usaría un refresco ya rotado y el proveedor anularía la sesión como si fuera un robo.
- **¿Qué diferencia hay entre «Todavía no hay pedidos» y «Ningún pedido coincide con estos filtros»?**
  Respuesta: El primero es una lista realmente vacía; el segundo, una búsqueda sin resultados, que merece ofrecer quitar los filtros.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **petición de verificación previa** (*preflight*) de CORS y por qué agregar `Authorization` o `Idempotency-Key` la provoca?
   Pista: busca «CORS preflight request simple request headers».
2. ¿Qué hace `AbortSignal.timeout()` y cómo se combina con otra señal mediante `AbortSignal.any()`?
   Pista: busca «AbortSignal.any MDN».
3. ¿Cómo se comparte la renovación del token entre varias pestañas abiertas del mismo panel?
   Pista: busca «BroadcastChannel» y «Web Locks API».
4. ¿Qué significa la directiva `stale-while-revalidate` de `Cache-Control` y qué tiene que ver con el nombre de la biblioteca SWR?
   Pista: busca «[RFC 5861](https://www.rfc-editor.org/rfc/rfc5861)».
5. ¿Cómo se lee un flujo `text/event-stream` con `fetch` y un `ReadableStream`, y qué gana eso frente a `EventSource`?
   Pista: busca «fetch event source ReadableStream TextDecoderStream».

## Para saber más

### Para saber más

- [Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · la guía de MDN de fetch, con las cabeceras, el cuerpo y la cancelación, en inglés
- [Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events) · EventSource, el formato text/event-stream y la reconexión, en inglés
- [Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries) · useInfiniteQuery y getNextPageParam en la documentación de TanStack Query, en inglés
- [OAuth 2.0 for Browser-Based Applications](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/) · el borrador de la IETF con los riesgos de guardar tokens en el navegador y el patrón BFF, en inglés
- [The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) · el borrador del grupo HTTPAPI de la IETF, en inglés
