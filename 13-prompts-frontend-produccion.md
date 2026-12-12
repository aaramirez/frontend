---
titulo: "Prompts para generar un frontend de producción"
curso: "Frontend"
posicion: "Capítulo 13 de 13"
url: https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Prompts para generar un frontend de producción

*Pídele a un asistente de IA «un componente que liste los pedidos» y en un minuto tendrás uno que se ve bien en la demo. También tendrá una pantalla en blanco cuando la API falle, nada que decir cuando la lista esté vacía, filas que no se alcanzan con el teclado, un botón sin nombre para el lector de pantalla y ninguna prueba. Este capítulo convierte lo que el curso enseñó en instrucciones por escrito: el archivo de instrucciones del panel, un prompt para cada pieza (el componente, el formulario, el consumo de la API, la accesibilidad y el rendimiento) y una lista de criterios que se comprueba con pruebas, con axe, con el teclado y con el presupuesto de peso, porque el asistente no los supone.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html.

## La demo que solo funciona con datos perfectos: lo que el asistente omite si no se pide

Olga Montoya, la desarrolladora que construye el panel de pedidos de Tienda Ejemplo, quiere probar un asistente de código con la pantalla más usada por el equipo de atención: el listado de pedidos. Escribe lo más natural:

```
Haz un componente de React que liste los pedidos de /api/v1/pedidos con un buscador.
```

En un minuto tiene un componente de veinte líneas. Lo abre con la API simulada del curso y funciona: aparecen el 59530 de Martina García, el 59521 de Renata Ortiz y los demás, y el buscador filtra. El código está en `cap13_prompts_frontend_produccion/src/generado/ListaPedidosDemo.jsx` (lo escribió a mano el autor del curso, imitando lo que suele devolver un asistente con un pedido así, y el archivo lo dice). Leído con lo que enseñó este curso, tiene un problema en casi cada línea:

```
useEffect(() => {
  fetch("/api/v1/pedidos")                       // fetch suelto, sin cliente ni caché
    .then((r) => r.json())                       // no mira si la respuesta fue un error
    .then((json) => setPedidos(json.data));      // con un 503, data es undefined
}, []);
// ...
<input placeholder="Buscar..." />               {/* sin etiqueta: el placeholder no lo es */}
<button onClick={cargar}><svg>…</svg></button>  {/* un ícono sin nombre para el lector */}
{filtrados.map((p, i) => (
  <div key={i} onClick={() => onAbrir(p.pedidoId)}>  {/* clave por índice; un div no recibe el foco */}
    <span style={{ color: "#aaa" }}>{p.estado}</span>   {/* gris claro sobre blanco: poco contraste */}
```

> **Imagínalo así.** Es como encargar la vitrina de una tienda a un decorador que solo la verá un domingo por la mañana, con la tienda cerrada. La deja preciosa: la luz justa, los productos alineados. Nadie le contó que el lunes entra gente, que a veces se corta la luz, que hay días sin mercadería que mostrar, que algunos clientes llegan en silla de ruedas y que otros no ven la vitrina sino que preguntan en voz alta qué hay. Hizo exactamente lo que le pidieron, para el único momento que le mostraron.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es el componente de un tutorial, escrito para el **camino feliz** (*happy path*): la API responde rápido, con datos, y quien usa la pantalla tiene un ratón y buena vista. El panel de Olga lo usa un equipo de atención todo el día, con una red que a veces falla, filtros que a veces no devuelven nada, el teclado y, a veces, un lector de pantalla. Lo que separa la demo de un componente de producción es lo que nadie ve cuando todo sale bien, y este curso dedicó un capítulo a cada cosa: los estados de la petición (capítulo 5), los formularios (6), la accesibilidad (9), el rendimiento (10) y las pruebas (11). Ninguna aparece si no se pide.

El método general para trabajar con asistentes y agentes de código está en [Ingeniería de software, cap. 11 «Programar con asistentes y agentes de IA»](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html), y este capítulo lo da por sabido. Lo que agrega son los prompts especializados del frontend. Los del servidor están en [Backend y APIs, cap. 25](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html) y los de los tipos en [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html): este capítulo usa su misma forma y se combina con ellos.

*Diagrama: **Los cuatro estados de un listado, en la demo y en producción.** Dos filas de cuatro pantallas pequeñas. Arriba, la demo: con datos, la lista aparece (verde); mientras carga, un recuadro vacío; con la lista vacía, solo el buscador y «Total: $0»; con la API caída, la pantalla en blanco y un error en la consola (las tres en naranja). Abajo, la versión de producción: «Cargando pedidos…», la tabla con «Ver pedido 59521», «No hay pedidos con estos filtros» con «Quitar filtros», y la alerta con el traceId y «Reintentar». A la derecha, dos contadores: la demo pasa 0 de 6 pruebas y cumple 0 de 10 criterios; la de producción, 6 de 6 y 10 de 10.* ([ver el diagrama](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-diagrama-1))

Para ver la diferencia sin discutirla, el proyecto trae **las mismas pruebas escritas una sola vez** y aplicadas a las dos versiones: muestra el estado de carga, avisa con la API caída, dice algo con la lista vacía, muestra el dinero con su formato, se usa solo con el teclado y pasa la auditoría de **axe** (*axe-core*), la biblioteca de código abierto de Deque que revisa reglas de accesibilidad sobre el DOM. La red se simula con **MSW** (*Mock Service Worker*), como en el capítulo 11.

### Práctica (en la terminal): Pasa la demo y la versión de producción por las mismas pruebas y por la lista de criterios

Vas a correr las pruebas del listado contra las dos versiones y a revisar las dos con la lista de criterios del capítulo. Necesitas el proyecto `panel-ejemplo` con `npm install` hecho, como en el capítulo 1. Desde su carpeta:

```
npx vitest run cap13_prompts_frontend_produccion
npx vitest run --config cap13_prompts_frontend_produccion/vitest.rojo.config.js cap13_prompts_frontend_produccion/src/generado
node cap13_prompts_frontend_produccion/criterios.mjs
```

1. Lee el motivo de cada prueba que falla con la demo y busca en `src/generado/ListaPedidosDemo.jsx` la línea responsable.
2. Empareja cada `NO` de la tabla del tercer comando con una prueba.

**Qué observar:** el primer comando termina en `Tests 27 passed (27)`, entre ellas las seis contra la versión de producción y cuatro que describen lo que hace la demo de verdad. El segundo, `Tests 6 failed (6)`: las mismas seis, con la demo. Una sorpresa útil: axe marca el botón del ícono (`button-name`), pero no el buscador sin etiqueta, porque acepta el `placeholder` como nombre; la regla del proyecto exige una etiqueta visible igual. El tercero imprime `ListaPedidosDemo.jsx: cumple 0 de 10` y `ListaPedidosProduccion.jsx: cumple 10 de 10`.

> **Laboratorio interactivo: El mismo listado de pedidos con un prompt corto y con uno completo: corta la API, vacía la lista y navega solo con el teclado**
>
> Elige cómo responde la API (normal, lenta, caída con 503 o sin red) y si hay pedidos o la lista está vacía, y pulsa «Recargar»: mira qué muestra cada versión mientras carga y cuando termina. Después recorre las dos con «Tab» y «Enter», como lo haría alguien sin ratón, y lee qué anunciaría un lector de pantalla en cada parada. Las respuestas son las de las pruebas del proyecto, con el mismo traceId de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-lab-1

## El archivo de instrucciones del frontend: estructura por funcionalidades, librerías permitidas, sistema de diseño y comandos (el método general está en Ingeniería de software)

Olga no quiere repetir en cada prompt que el panel usa TanStack Query o que nada lleva `onClick` en un `div`. Lo que vale para todo el proyecto va una sola vez en el **archivo de instrucciones** (*instructions file*), que el agente lee al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta, como explica el capítulo 11 de «Ingeniería de software». El proyecto trae uno de ejemplo, `cap13_prompts_frontend_produccion/AGENTS.ejemplo.md` (con otro nombre, para que ningún agente lo lea sin que lo copies), con nueve partes. Las cuatro que el temario de este capítulo nombra son las que más cambian de un frontend a otro.

**La estructura por funcionalidades.** Sin una regla, el asistente pone cada archivo donde le parece: un `components/` con todo, un `utils.js` que crece sin dueño. El archivo fija la que el capítulo 12 recomienda: cada funcionalidad (`pedidos-lista`, `pedido-detalle`, `pedido-nuevo`, `pago`) con sus componentes, sus consultas y sus pruebas juntos; el cliente de la API en `src/api/`, y el sistema de diseño en `src/compartido/ui/`. Y una regla que el asistente rompe si no la lee: una funcionalidad no importa archivos internos de otra.

**Las librerías permitidas.** Es la parte que más rinde, porque un asistente agrega paquetes con facilidad: `axios` para pedir, `moment` para una fecha, una biblioteca de componentes para un botón. Cada uno pesa y no lo eligió el equipo. El archivo dice qué se usa para cada cosa, las mismas piezas de la forma recomendada del capítulo 12, y prohíbe el resto:

```
## Librerías permitidas
- Estado del servidor: TanStack Query. Estado de la interfaz: useState, contexto o Zustand.
- Formularios: React Hook Form con Zod (zodResolver). Fechas y dinero: Intl, sin bibliotecas.
- Pruebas: Vitest, Testing Library, user-event, MSW y axe-core; de punta a punta, Playwright.
- Nada más. No agregues paquetes a package.json (ni axios, ni moment, ni lodash, ni bibliotecas de UI):
  si crees que hace falta uno, dilo y espera.
```

**El sistema de diseño.** Sin él, cada componente generado trae sus propios colores escritos a mano: el `#aaa` de la demo es exactamente eso. El archivo pide usar solo los tokens (las variables CSS del capítulo 8), un contraste AA en modo claro y oscuro, el foco siempre visible, y buscar en `compartido/ui/` antes de inventar un componente nuevo.

**Los comandos.** El agente los usa para comprobarse a sí mismo: `npm test`, `npx vite build`, `node presupuesto.mjs` y `node criterios.mjs`. Un comando que da verde o rojo vale más que diez líneas de consejos.

Las otras cinco partes dicen qué es el panel y quién lo usa (con ratón, teclado y lector de pantalla, en escritorio y en celular); el **contrato de la API**, que no se negocia y viene de los lineamientos de referencia de [Backend y APIs, cap. 14](https://aaramirez.github.io/backend/14-lineamientos.html); las reglas de **accesibilidad** y de **rendimiento**, con números; las **reglas para el agente** (un plan antes de cada cambio no trivial, no borrar pruebas para que pasen, no apagar reglas de axe); y qué significa **terminado**.

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones del panel (`AGENTS.md`), lo que vale siempre, con sus partes como etiquetas: qué es, estructura por funcionalidad, librerías permitidas, contrato de la API, sistema de diseño, accesibilidad, rendimiento, comandos y terminado. En el medio, los prompts por pieza, uno al lado del otro: componente, formulario, API, accesibilidad y rendimiento. Debajo, el pedido del día: «el formulario de pago del pedido 60234». Abajo, separada por una línea gruesa, la comprobación: las pruebas, axe, el teclado, el presupuesto de peso y Lighthouse, con la nota «el asistente lee las tres de arriba y casi siempre las sigue; la de abajo es la que no se salta».* ([ver el diagrama](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-diagrama-2))

Las dos advertencias del capítulo 11 valen igual aquí. El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso las reglas que no pueden fallar (los cuatro estados, el teclado, el sobre de errores) tienen además una prueba que las vigila. Y el archivo es **corto y concreto**: «nada de `onClick` en `div`, `span` o `tr`» rinde mucho más que «haz componentes accesibles».

## Prompt para un componente: estados vacío, cargando, error y éxito, y sus pruebas

Con el archivo de instrucciones en su lugar, el primer prompt pide el listado. Los prompts del capítulo están en `cap13_prompts_frontend_produccion/prompts/`, cada uno en su archivo:

### Prompt para la IA: Prompt para el listado de pedidos

```
Contexto: panel de pedidos de Tienda Ejemplo, React 19 con JSX y Vite. Lee AGENTS.md antes de empezar y síguelo.

Objetivo: el componente ListaPedidos de la funcionalidad pedidos-lista.
- Pide GET /api/v1/pedidos con listarPedidos de src/api/consultas.js (TanStack Query), de a 20, con filtro por estado y búsqueda por número o producto (la búsqueda se manda al pulsar «Buscar», no en cada tecla).
- Cuatro estados, cada uno con su texto:
  cargando: role="status" con «Cargando pedidos…»;
  error: role="alert" con el mensaje según el codigo, el traceId y un botón «Reintentar»;
  vacío: «No hay pedidos con estos filtros.» y «Quitar filtros» si hay filtros;
  éxito: una table con caption, th scope="col", el número del pedido como th scope="row", la fecha y el total formateados con Intl, y un botón «Ver» por fila con el nombre accesible «Ver pedido 59521».
- Paginación con siguienteCursor: «Página siguiente» y «Página anterior».

Restricciones: key con pedidoId, nunca con el índice; nada de onClick en filas; nada de fetch en el componente.
Terminado: pruebas con MSW de los cuatro estados (incluido un 503 con Retry-After y el reintento), del dinero (173,70 y no 173.7), de la navegación solo con Tab y Enter hasta abrir el pedido 59521 y de axe sin violaciones; npm test en verde.
Antes de escribir código, dame un plan corto y espera mi visto bueno.
```

El corazón del prompt son los **cuatro estados**, y su forma es la del capítulo 5: cada petición pasa por cargando y termina en éxito, vacío o error, y cada uno necesita su pantalla. El prompt no dice «maneja los estados»: dice qué texto lleva cada uno y con qué rol. El `role="status"` es una **región viva** (*live region*), como vio el capítulo 9: el lector de pantalla anuncia su texto sin mover el foco, de modo que quien no ve la pantalla se entera de que la lista está cargando o de que no hay resultados. El `role="alert"` se anuncia con prioridad, y es el que corresponde a un error.

*Diagrama: **El ciclo de una petición del listado, con sus cuatro estados.** A la izquierda, «montar o cambiar un filtro» lleva a cargando (`role="status"`). De cargando salen tres flechas: 200 con datos lleva a éxito (la tabla); 200 con `data: []` lleva a vacío («No hay pedidos con estos filtros»); 503, 429 o sin red llevan primero a un rombo «¿reintentable y menos de 2 reintentos?», que vuelve a cargando esperando lo que diga `Retry-After`. Cuando el rombo dice que no, y siempre con 400, 404 o 422, la flecha va a error (`role="alert"`, mensaje según el código, traceId y «Reintentar»). Desde error, el botón «Reintentar» vuelve a cargando. Debajo de cada estado, la prueba que lo vigila.* ([ver el diagrama](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-diagrama-3))

La segunda mitad del prompt es la que más se olvida: **el criterio de terminado nombra las pruebas**. «Con pruebas» produce pruebas del camino feliz: que la lista aparece. Este criterio pide justo las que la demo no pasaría: un 503 con su reintento, la lista vacía, el formato del dinero, el recorrido con el teclado y axe. Con las pruebas nombradas, el asistente las escribe; sin ellas, casi nunca.

Al revisar la respuesta, busca tres trampas. Un `useEffect` con `fetch` y tres `useState` en lugar de TanStack Query: funciona, pero no cancela ni guarda en caché. El estado vacío resuelto con `{lista.length > 0 && …}`, que no muestra nada en lugar de decir algo. Y una fila con `onClick` en el `tr` y un `tabIndex={0}` para callar a la revisión: el foco llega, pero el lector anuncia «fila» y Enter no hace nada.

### Práctica (en la terminal): Recorre el panel con el teclado, con la API sana y con la API caída

Vas a abrir las dos versiones del listado en el navegador y a usarlas sin ratón. Necesitas dos terminales en la carpeta `panel-ejemplo`. En la primera, la API simulada; en la segunda, el panel del capítulo:

```
npm run api
npx vite cap13_prompts_frontend_produccion --config vite.config.js
```

1. Abre `http://localhost:5173/?vista=demo`, haz clic en la barra de direcciones y recorre la página solo con Tab y Enter. Anota a qué elementos llega el foco.
2. Haz lo mismo en `http://localhost:5173/?vista=produccion` y abre el pedido 59521 con Enter.
3. Detén la API (Ctrl+C) y vuelve a lanzarla con todas sus respuestas en 503. Luego recarga las dos vistas.

```
# Windows (PowerShell)
$env:FALLAR="100"; npm run api

# macOS y Linux
FALLAR=100 npm run api
```

4. En las DevTools, pestaña Accesibilidad (en Chrome, dentro de Elementos), mira el nombre accesible del botón de recargar de la demo y el de un botón «Ver» de producción.

**Qué observar:** en la demo, el foco pasa por el buscador y por un botón que el árbol de accesibilidad muestra sin nombre, y nunca llega a un pedido. En producción llega a «Estado», al buscador, a «Buscar» y a cada «Ver pedido…», y Enter muestra «Abriste el pedido 59521.». Con la API en 503, la demo se rompe: el panel muestra «Esta vista se rompió: Cannot read properties of undefined…», y sin la barrera de errores que tiene `main.jsx` la pantalla quedaría en blanco; producción espera los dos reintentos automáticos (dos segundos cada uno, por la cabecera `Retry-After`) y muestra la alerta con el código para soporte y «Reintentar». Si `npm run api` dice que el puerto 8000 está ocupado, cierra lo que lo use: el panel lo espera ahí.

## Prompt para un formulario: validación en cliente y servidor, mensajes accesibles y envío idempotente

Un formulario es donde el código generado parece más terminado y falla más tarde. El asistente sabe escribir campos y un botón; lo que no supone es todo lo que el capítulo 6 enseñó: que la validación del cliente es comodidad y la del servidor es la de verdad, que los errores del servidor también tienen que llegar a su campo, que un error tiene que oírse además de verse, y que un doble clic o un reintento no pueden crear dos pedidos. El prompt del formulario de nuevo pedido pide las cuatro cosas:

### Prompt para la IA: Prompt para el formulario de nuevo pedido

```
Contexto: sigue AGENTS.md. Usa el esquema de src/funcionalidades/pedido-nuevo/esquema.js, el mismo que valida el servidor (la fuente única del capítulo 6).

Objetivo: el formulario «Nuevo pedido» (POST /api/v1/pedidos).
1. React Hook Form con zodResolver. Cada campo con su label visible. Los errores, debajo de su campo, con aria-invalid y aria-describedby; al enviar con errores, el foco va al primer campo inválido.
2. Los 422 pedido-invalido del servidor traen detalles [{campo, problema}]: cada uno va a su campo con setError (por ejemplo lineas[0].cantidad: «La cantidad va de 1 a 20.»). Si el campo no existe en el formulario, el mensaje va arriba, en role="alert".
3. Envío idempotente: una Idempotency-Key nueva por cada pedido distinto y la misma mientras se reintenta el mismo. El botón se desactiva mientras se envía; un doble clic no crea dos pedidos.
4. Al terminar: role="status" con «Pedido 60234 creado» y el enlace al pedido (de la cabecera Location).
5. Con 503: role="alert" con el traceId y «Reintentar», que reenvía con la misma clave. Nunca reintentes solo.

Terminado: pruebas del formulario vacío, de un 422 con detalles, de un 503 y su reintento con la misma clave, de un doble clic, del recorrido solo con el teclado y de axe con los errores a la vista.
```

El punto 1 convierte «mensajes accesibles» en atributos que se pueden comprobar. `aria-invalid="true"` le dice al lector que el campo tiene un problema, y `aria-describedby` une el campo con el párrafo del mensaje, para que al llegar al campo se oiga «Monto, inválido, El monto debe ser el total del pedido». Llevar el foco al primer error es lo que hace React Hook Form por omisión (su opción `shouldFocusError`), siempre que los campos estén registrados con `register`; un asistente que arma los campos a mano lo pierde sin darse cuenta.

El punto 3 es la idempotencia del capítulo 16 de «Backend y APIs» vista desde el cliente: la clave identifica **un intento de crear un pedido**, no una petición. La regla que más se equivoca es cuándo cambiarla. Si el asistente genera una clave nueva en cada clic, un reintento después de un 503 puede crear el pedido dos veces. Si la reutiliza aunque la persona haya corregido los datos, la API responde `422 clave-reutilizada`. La regla correcta, la que dice el prompt: la misma clave mientras los datos sean los mismos.

*Diagrama: **Un envío con validación en los dos lados y una clave de idempotencia.** Cuatro participantes con líneas de vida: la persona, el formulario (con Zod), el cliente de la API y la API de pedidos. ① La persona envía el formulario vacío: Zod lo atrapa, nada viaja, los errores aparecen junto a cada campo y el foco va al primero. ② Envía con la clave K1: la API responde 422 con un detalle en `lineas[0].cantidad`, que el formulario muestra en ese campo. ③ La persona corrige la cantidad: datos nuevos, clave nueva K2; la API responde 503 con `Retry-After: 2` y aparece la alerta con el traceId. ④ «Reintentar» reenvía con la misma K2: 201 con `Location`, y el aviso «Pedido 60234 creado». A la derecha, una barra por paso: cuántas idas y vueltas a la red costó cada uno (0, 1, 1 y 1).* ([ver el diagrama](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-diagrama-4))

La práctica del capítulo, al final, aplica este mismo prompt a otra pantalla: el formulario para registrar el pago del pedido 60234, con sus ocho pruebas ya escritas.

## Prompt para consumir la API: tipos generados, caché, reintentos y errores con los lineamientos de referencia

El listado y el formulario dependen de una pieza que nadie ve: el cliente de la API. Si cada componente habla con la API a su manera, el panel termina con cinco formas de decir «algo salió mal». El capítulo 5 armó ese cliente a mano; este prompt lo pide:

### Prompt para la IA: Prompt para el cliente de la API

```
Contexto: sigue AGENTS.md. El contrato está en contrato/openapi.yaml (el de la API de pedidos).

Objetivo: src/api/cliente.js y src/api/consultas.js, el único camino del panel a la API.
1. pedirApi(ruta, {metodo, cuerpo, claveIdempotencia, signal}): devuelve {data, meta, ubicacion} y, si la respuesta no es 2xx, lanza ErrorApi con estado, codigo, mensaje, detalles, traceId y reintentarEn (de Retry-After). Sin red: ErrorApi con estado 0 y codigo sin-conexion. Una cancelación (AbortError) no es un error.
2. Los nombres de los campos salen del contrato, no de tu memoria. Si te falta uno, pregúntame; no lo inventes. (Si el proyecto usa TypeScript, genera los tipos con openapi-typescript desde contrato/openapi.yaml en lugar de escribirlos a mano.)
3. TanStack Query: staleTime de 30 s; reintentos automáticos solo de lo reintentable (estado 0, 429 y 503), como mucho dos, esperando lo que diga Retry-After o 1 s, 2 s, 4 s; las mutaciones no se reintentan solas.
4. mensajePara(error): el texto que ve la persona según el codigo; nunca el mensaje crudo del servidor ni una traza.
5. El formato de error es el sobre del proyecto, no application/problem+json (Problem Details, RFC 9457).
```

El punto 2 es el de los **tipos generados**. Un asistente que no ve el contrato inventa los nombres de los campos: `id` en lugar de `pedidoId`, `status` en lugar de `estado`, `total` como número. La defensa es darle el contrato como fuente, la idea de los tipos de punta a punta: en un proyecto con TypeScript, los tipos se generan del documento OpenAPI con una herramienta como openapi-typescript, como muestra [TypeScript, cap. 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html). En JavaScript, el contrato sigue siendo la fuente: el asistente lee los nombres de ahí, y una prueba con la respuesta real (la de la API simulada) confirma que coinciden.

El punto 3 existe porque los valores por omisión de TanStack Query no son los que necesita el panel. Por omisión, en el navegador, reintenta **tres veces cualquier error**, con una espera que se duplica en cada intento: también un `422`, que va a fallar igual las tres veces, y también un `404`. El prompt da la política exacta (qué se reintenta, cuántas veces, cuánto esperar) y pide respetar `Retry-After`, la cabecera con que la API simulada del curso acompaña cada 503. Y deja las mutaciones sin reintentos automáticos: un envío lo repite la persona, con «Reintentar» y con la misma clave.

El punto 5 nombra la alternativa que no se eligió. **Problem Details** (*problem details for HTTP APIs*, [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)) es el formato estándar de errores de HTTP, y muchos asistentes lo suponen por su cuenta. La API de Tienda Ejemplo usa el sobre de los lineamientos (`{"error": {"codigo", "mensaje", "detalles"}, "traceId"}`), como explica el capítulo 14 de «Backend y APIs». Si el prompt no lo dice, el cliente puede salir buscando `type` y `title` en respuestas que no los tienen.

*Diagrama: **Del contrato a la pantalla: un solo camino para cada respuesta.** De izquierda a derecha, cinco cajas unidas por flechas: el contrato (`openapi.yaml`), que da los nombres de los campos; el cliente (`pedirApi`), que recibe las respuestas de la API de pedidos, dibujada encima; la caché (TanStack Query, con la política de reintentos), el componente y lo que ve la persona. Arriba, el camino del éxito: `{"data": [...], "meta"}` pasa por la caché y llega a la tabla. Abajo, el del error: `{"error": {"codigo": "servicio-no-disponible"}, "traceId"}` sale como `ErrorApi` con `estado` 503 y `reintentarEn` 2; la caché lo reintenta dos veces y, si sigue, el componente lo pasa por `mensajePara` y muestra el mensaje, el traceId y «Reintentar». Una nota en naranja sobre una flecha punteada que salta del componente a la API: «un fetch suelto se salta todo esto».* ([ver el diagrama](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-diagrama-5))

Al revisar la respuesta, mira tres cosas. Que ningún componente llame a `fetch` (una búsqueda lo dice en un segundo). Que la interfaz decida por el `codigo` y no busque palabras dentro del `mensaje`: el mensaje puede cambiar de redacción o de idioma, el código no. Y que el `traceId` llegue hasta la pantalla: es lo que la persona del equipo de atención le dicta a Diego Paz cuando algo falla, y lo que lleva a Diego a la línea exacta del registro del servidor.

## Prompt para la accesibilidad y el rendimiento: teclado, lector de pantalla, Core Web Vitals y presupuesto de peso

La accesibilidad y el rendimiento son difíciles de pedir porque el código que los ignora se ve igual en la demo: un `div` con `onClick` y un `button` se ven idénticos con estilos, y un paquete grande carga rápido en la computadora del desarrollador. Por eso el prompt pide comprobaciones con número.

### Prompt para la IA: Prompt para la accesibilidad y el rendimiento

```
Contexto: sigue AGENTS.md. Revisa la funcionalidad pedidos-lista y la vista de pago.

Objetivo: que se puedan usar solo con el teclado y con un lector de pantalla, y que quepan en el presupuesto.
Accesibilidad (WCAG 2.2, nivel AA):
- Recorre la pantalla solo con Tab, Shift+Tab, Enter, Espacio y las flechas: dime en qué orden llega el foco, si algo no se alcanza y si el foco se ve siempre.
- Cada cambio que no pidió la persona se anuncia (role="status" o role="alert"), sin anuncios repetidos.
- Contraste de 4,5:1 en texto, también en modo oscuro, solo con los tokens del sistema de diseño.
- Agrega pruebas con user-event (solo teclado) y con axe-core para cada vista.
Rendimiento (Core Web Vitals en el percentil 75: LCP hasta 2,5 s, INP hasta 200 ms, CLS hasta 0,1):
- Carga cada vista con lazy. Nada de bibliotecas nuevas.
- Reserva el espacio de lo que llega después (tabla, avisos) para que la página no salte.
- Corre npx vite build y node presupuesto.mjs: inicial de hasta 85 KB y cada vista de hasta 40 KB con gzip. Si algo se pasa, dime qué módulo pesa más antes de cambiar nada.

Terminado: npm test en verde, presupuesto.mjs con código 0 y una tabla con lo que revisaste a mano.
No digas que la nota de Lighthouse es buena si no la mediste: la mido yo.
```

La mitad de la accesibilidad cita una norma con versión: las **WCAG 2.2** (*Web Content Accessibility Guidelines*, pautas de accesibilidad para el contenido web), recomendación del W3C desde el 5 de octubre de 2023, en su nivel AA, el que suelen pedir las normas y los contratos. Nombrar la norma ancla la respuesta en criterios conocidos, como el contraste de 4,5:1 para el texto normal. La otra mitad pide lo que ninguna herramienta automática comprueba bien: el recorrido con el teclado y lo que se anuncia.

La mitad del rendimiento usa los números de las **Core Web Vitals** del capítulo 10, tal como los publica web.dev: **LCP** (*Largest Contentful Paint*, cuánto tarda en pintarse el elemento más grande) hasta 2,5 segundos, **INP** (*Interaction to Next Paint*, cuánto tarda la página en responder a una interacción; reemplazó a FID el 12 de marzo de 2024) hasta 200 milisegundos y **CLS** (*Cumulative Layout Shift*, cuánto salta el contenido mientras carga) hasta 0,1, medidos en el percentil 75 de las visitas. Pero esas métricas se miden con personas reales o con Lighthouse, no dentro del asistente. Lo que el asistente sí puede comprobar solo es el **presupuesto de peso** (*performance budget*): cuánto JavaScript baja el navegador, medido después de armar el paquete.

El proyecto trae ese presupuesto en `presupuesto.mjs`: mide cada archivo de `dist/assets` comprimido con gzip, como viaja por la red, y sale con error si el inicial pasa de 85 KB o una vista de 40 KB. En la máquina del autor, con Vite 8.3.8, el inicial (React, React DOM y TanStack Query) pesa 76,3 KB y la vista del formulario de pago 36,6 KB, casi todo Zod y React Hook Form. Por eso cada vista se carga con `lazy`: quien solo mira el listado no descarga el formulario. Sin esa división, el formulario viaja dentro del archivo inicial, que sube a 112,3 KB y se pasa del presupuesto: lo medimos igual, quitando el `lazy`.

La última línea del prompt merece su propio párrafo. Un asistente que no puede abrir un navegador a veces **afirma** que la página «obtendrá 100 en Lighthouse» o que «cumple WCAG». Es una frase, no una medición, y el prompt la prohíbe por escrito. Las notas las mides tú.

### Práctica (en la terminal): Arma el paquete y comprueba el presupuesto de peso

Vas a medir lo que de verdad descarga el navegador con el panel del capítulo. Desde la carpeta `panel-ejemplo`:

```
npx vite build cap13_prompts_frontend_produccion --config vite.config.js
node cap13_prompts_frontend_produccion/presupuesto.mjs
```

1. Anota el tamaño del inicial y de cada vista.
2. Abre `cap13_prompts_frontend_produccion/src/main.jsx` y encuentra las cuatro líneas con `lazy(() => import(…))`.
3. Opcional: cambia una de ellas por una importación normal (`import FormularioPagoResuelto from "./practica/FormularioPagoResuelto.jsx"`, usada directamente), vuelve a armar y mide. Después deja el archivo como estaba.

**Qué observar:** con el código del capítulo, `ok inicial 76.3 KB de 85` y `ok vista 36.6 KB de 40` para el formulario, y `Dentro del presupuesto.` (las cifras pueden variar unas décimas con otra versión de Node). Si importas el formulario sin `lazy`, su código pasa al archivo inicial, que sube a unos 112 KB, y el script responde `PASA` y sale con código 1: así se comportaría la puerta de calidad de la integración continua que describe el capítulo 12.

## Revisar lo generado: las pruebas, la auditoría y la lista de criterios

Con los prompts, el asistente devuelve algo parecido a `ListaPedidosProduccion.jsx`: parecido, no igual, y alguna respuesta puede olvidar un criterio aunque el prompt lo pida. El trabajo termina cuando cada criterio tiene una comprobación que lo vigila y esa comprobación pasa.

> **Laboratorio interactivo: Arma el prompt por piezas: activa cada criterio y mira el código, las pruebas y la nota de Lighthouse que resultan**
>
> Empieza con el prompt corto y agrega, una a una, las piezas del capítulo: el archivo de instrucciones, los cuatro estados, el cliente de la API, el formulario, la accesibilidad, el rendimiento y las pruebas nombradas. Mira cómo crece el prompt, qué líneas aparecen en el código que devuelve el asistente, qué pruebas se suman, cuántos de los 12 criterios se cumplen, cuánto pesa el paquete y cómo cambian las notas de Lighthouse. Las notas son simuladas; fíjate en qué piezas no las mueven aunque cambien mucho la experiencia.
>
> Se usa en la página: https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-lab-2

La lista de criterios de producción del frontend está en `criterios.mjs`. Son doce, y cada uno trae la prueba que de verdad lo vigila:

| Criterio | Qué se pide | La prueba que lo vigila |
|---|---|---|
| estados | cargando, error y, en las listas, vacío, con su mensaje | una por estado, con MSW |
| cliente-api | un solo cliente; ningún `fetch` suelto | las del cliente: sobre, 422, 503, sin red |
| errores | mensaje según el código, `traceId` a la vista y «Reintentar» | la de la API caída |
| cache | el estado del servidor en TanStack Query | la de reintentar desde la caché |
| idempotencia | cada envío con `Idempotency-Key`; la misma al reintentar | la del 503 y la del doble clic |
| validacion | esquema en el cliente y los 422 en su campo | la del formulario vacío y la del 422 |
| etiquetas | cada control con etiqueta visible | `getByLabelText`, `getByRole` con nombre y axe |
| teclado | botones y enlaces de verdad, nada de `onClick` en `div` | la de recorrer solo con Tab y Enter |
| avisos | regiones vivas; en formularios, `aria-invalid` y `aria-describedby` | las que buscan `role="status"` y la descripción accesible |
| claves | claves estables en las listas | la de paginar sin confundir filas |
| dinero | el monto como llega, formateado con `Intl` | la del dinero: 173,70 y nada como 313.4 |
| pruebas | pruebas de estados, teclado y axe, no solo del camino feliz | las mismas pruebas, rotas a propósito |

Dos comprobaciones más no se buscan en el código sino que se miden: el **peso del paquete**, con `presupuesto.mjs`, y la **auditoría de Lighthouse**, en las DevTools del navegador. `criterios.mjs` busca en el código una señal de cada criterio: que no haya `fetch(`, que no haya `key={i}`, que aparezca `aria-describedby` en un formulario. Es una revisión gruesa, a propósito: sirve para que ningún criterio se olvide en la revisión, no para aprobar un cambio. Un componente puede mencionar `role="status"` en un comentario y no tenerlo en la pantalla. La aprobación la da la columna de la derecha.

*Diagrama: **El ciclo de pedir, generar y revisar un componente.** Un círculo de cinco pasos en el sentido del reloj. ① Pedir: el prompt de la pieza, con `AGENTS.md` detrás. ② Generar: el asistente devuelve el componente y dice «listo». ③ Revisar con la lista: `criterios.mjs` marca los criterios que faltan. ④ Comprobar: las pruebas con MSW, axe, el recorrido con el teclado, el presupuesto de peso y Lighthouse; en naranja, «una prueba que pasa sin el código nuevo no prueba nada». ⑤ Volver a pedir lo que falta, citando el criterio y la prueba que falla. Del paso ④ sale una flecha verde hacia afuera: «todo pasa y se leyó el código: terminado». En el centro: «el asistente no supone los criterios: se piden por escrito y se comprueban».* ([ver el diagrama](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html#13-diagrama-6))

Lighthouse merece una advertencia. Su categoría de accesibilidad corre reglas automáticas (las de axe-core) y da una nota de 0 a 100. Un 100 dice que esas reglas pasaron, no que la página sea accesible: Lighthouse no recorre la página con el teclado ni sabe si el foco se pierde al cerrar un diálogo, y el propio informe sugiere revisar a mano. Por eso la lista tiene un criterio de teclado con su propia prueba, y la práctica te pide recorrer el formulario sin ratón además de auditarlo.

El asistente mismo puede ayudar a revisar, con un prompt que le pida contrastar lo que escribió con la lista **sin cambiar nada** (`prompts/05-revisar.md`). La respuesta no se cree a ciegas, pero ordena la revisión. Y la última comprobación es la de siempre: rompe el código a propósito y mira si alguna prueba se pone roja. Si cambias el `button` de una fila por un `div` con `onClick` y todas las pruebas siguen en verde, el criterio de teclado no tiene quien lo vigile.

### Práctica (en el navegador): Pide a un asistente el formulario de pago con el prompt del capítulo y audítalo con Lighthouse y el teclado

Vas a pedirle a un asistente de IA (el que uses: un chat o un agente de código; si no usas ninguno, escríbelo tú) el formulario para registrar el pago del pedido 60234, y a comprobarlo con las pruebas que ya están escritas, con Lighthouse y con el teclado. Primero, mira las pruebas fallar, desde la carpeta `panel-ejemplo`:

```
npx vitest run --config cap13_prompts_frontend_produccion/vitest.rojo.config.js cap13_prompts_frontend_produccion/src/practica
```

1. Copia en el asistente el contenido de `cap13_prompts_frontend_produccion/prompts/06-formulario-pago.md`. Si es un chat que no ve tus archivos, pega antes `AGENTS.ejemplo.md`, `src/practica/esquemaPago.js` y `src/api/cliente.js`.
2. Pon lo que te devuelva en `src/practica/FormularioPago.jsx` y vuelve a correr el comando. Por cada prueba que falle, vuelve a pedirle lo que falta, citando el nombre de la prueba y su mensaje, hasta llegar a `Tests 8 passed (8)`.
3. Abre el panel (`npx vite cap13_prompts_frontend_produccion --config vite.config.js`) en `http://localhost:5173/?vista=pago`. En las DevTools, pestaña Lighthouse, elige el modo «Navegación», la categoría «Accesibilidad» y el dispositivo «Escritorio», y analiza la página.
4. Recarga, deja el ratón quieto y registra un pago solo con el teclado: Tab, las flechas para elegir el método, Espacio, Enter. Prueba con la referencia `PE-503503` (la API simulada falla una vez con 503) y con `PE-000000` (ya usada).
5. Al final, compara con `src/practica/FormularioPagoResuelto.jsx`.

**Qué observar:** al principio, `Tests 8 failed (8)` con `Todavía no existe: pídeselo al asistente…`. Anota qué pruebas pasaron con la primera respuesta y cuáles tuviste que volver a pedir: las que más se escapan suelen ser el foco en el primer error, la misma clave al reintentar y el doble clic. Mira si Lighthouse llegó a 100 antes de que el recorrido con el teclado funcionara: es la diferencia entre lo que mide una herramienta y lo que vive una persona. El resultado depende del asistente y del día; lo que decide son las pruebas.

> **En la práctica.** En un equipo que ya trabaja así, el archivo de instrucciones vive en el repositorio y se revisa en las *pull requests*, y los prompts por pieza se guardan juntos y se mejoran cada vez que un asistente olvida algo. La integración continua corre en cada cambio, lo haya escrito una persona o un asistente, las puertas de calidad del capítulo 12: el linter, las pruebas con sus casos de error, el presupuesto de peso y una auditoría de accesibilidad con axe en Playwright sobre las pantallas principales. Y una regla simple evita la mayoría de los problemas: ningún componente generado se integra sin que alguien lo haya usado con el teclado y haya visto fallar la prueba que lo vigila.

## Lo que te llevas

**Un componente no está terminado hasta que maneja sus cuatro estados, se usa con teclado y tiene pruebas.** Un prompt corto da una demo que se ve bien con datos perfectos y se rompe, calla o deja fuera a alguien en cuanto algo cambia. Cada pieza se pide por escrito: el archivo de instrucciones dice lo que vale siempre; el prompt del componente nombra los cuatro estados con su texto y su rol, y las pruebas que lo demuestran; el del formulario pide la validación en los dos lados, los errores unidos a su campo y la clave de idempotencia que no cambia al reintentar; el de la API exige un solo cliente, los nombres del contrato, una política de reintentos con números y el sobre de los lineamientos; y el de accesibilidad y rendimiento cita WCAG 2.2 y las Core Web Vitals, y pide un presupuesto de peso que el asistente puede comprobar solo. Al final, doce criterios con su prueba, dos mediciones (el peso y Lighthouse) y el recorrido con el teclado que ninguna herramienta hace por ti. Ese es el cierre del curso: el panel de Olga, que empezó como un proyecto vacío de Vite, termina como una aplicación que se puede describir, pedir, construir y comprobar por escrito.

## Pruébate

### Pruébate

- **¿Por qué la demo se queda en blanco con un 503 si con datos funcionaba perfecto?**
  Respuesta: Porque no mira si la respuesta fue un error: lee `json.data` de un cuerpo de error, recibe `undefined` y el `filter` siguiente rompe el componente. El prompt corto nunca habló de errores.
- **¿Qué va en el archivo de instrucciones del frontend y qué va en un prompt?**
  Respuesta: En el archivo, lo que vale siempre: estructura, librerías, contrato, sistema de diseño, accesibilidad, rendimiento, comandos y qué es terminado. En el prompt, lo propio de la pieza: objetivo, restricciones y criterio de terminado.
- **¿Por qué el prompt del cliente da una política de reintentos si TanStack Query ya reintenta solo?**
  Respuesta: Porque por omisión reintenta tres veces cualquier error, también un 422 o un 404 que van a fallar igual. El prompt dice qué se reintenta (sin red, 429 y 503), cuántas veces y cuánto esperar, y que los envíos no se reintentan solos.
- **¿Cuándo debe cambiar la clave de idempotencia de un formulario?**
  Respuesta: Cuando cambian los datos del envío. Mientras se reintenta el mismo pedido, la misma clave, para que la API no lo cree dos veces; si la persona corrige algo, una nueva, o la API responde `clave-reutilizada`.
- **Si Lighthouse da 100 en accesibilidad, ¿el componente es accesible?**
  Respuesta: No necesariamente. Lighthouse corre reglas automáticas; no recorre la página con el teclado ni sabe si un aviso se anuncia. Por eso hay una prueba de teclado y un recorrido a mano.
- **¿Por qué axe no marcó el buscador de la demo, que no tiene etiqueta?**
  Respuesta: Porque acepta el `placeholder` como nombre accesible. La regla del proyecto exige una etiqueta visible igual: el placeholder desaparece al escribir y suele tener poco contraste.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula Lighthouse su nota de rendimiento a partir de sus métricas, y qué peso tiene cada una?
   Pista: busca «Lighthouse performance scoring weights».
2. ¿Qué es el árbol de accesibilidad del navegador y cómo lo usa un lector de pantalla como NVDA o VoiceOver?
   Pista: busca «accessibility tree» en MDN.
3. ¿Cómo intercepta MSW las peticiones en el navegador con un *service worker*, y en qué se diferencia de lo que hace en Node?
   Pista: busca «MSW how it works service worker».
4. ¿Qué diferencia hay entre gzip y Brotli, y por qué los presupuestos de peso se miden con el archivo comprimido?
   Pista: busca «Brotli vs gzip web performance».
5. ¿Qué es el *Model Context Protocol* y cómo podría un agente abrir un navegador y correr Lighthouse o axe por su cuenta?
   Pista: busca «Model Context Protocol browser automation».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el sitio del formato abierto de archivos de instrucciones para agentes de código, en inglés
- [Web Vitals](https://web.dev/articles/vitals) · web.dev explica LCP, INP y CLS con sus umbrales, en inglés
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) · la recomendación del W3C con los criterios de accesibilidad que cita el prompt, en inglés
- [Using ARIA](https://www.w3.org/TR/using-aria/) · la nota del W3C con las reglas de uso de ARIA, empezando por preferir los elementos nativos, en inglés
- [Query Retries, de TanStack Query](https://tanstack.com/query/latest/docs/framework/react/guides/query-retries) · los reintentos por omisión y cómo cambiarlos, en inglés
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) · la documentación oficial de la herramienta de auditoría de Chrome, en inglés
