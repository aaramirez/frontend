---
titulo: "El frontend moderno y su cadena de herramientas"
curso: "Frontend"
posicion: "Capítulo 01 de 13"
url: https://aaramirez.github.io/frontend/01-frontend-moderno.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El frontend moderno y su cadena de herramientas

*El código que escribe una desarrolladora de frontend no es el que descarga el navegador. Entre los dos hay una cadena de herramientas que transpila, empaqueta, sacude, minifica y sirve. Este capítulo la recorre con el proyecto del curso: Olga Montoya arranca el panel de pedidos de Tienda Ejemplo, lo levanta con el servidor de desarrollo de Vite, cambia una línea y la ve aparecer sin perder lo que tenía en pantalla, y después arma el paquete de producción y lo mide, archivo por archivo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/01-frontend-moderno.html.

## Qué hace hoy un desarrollador de frontend

Tienda Ejemplo vende por su web y su app a diez ciudades de Latinoamérica. Cuando un cliente llama porque su pedido no llegó, alguien del equipo de atención tiene que encontrarlo, ver en qué estado está y, a veces, cancelarlo o crear uno nuevo. Hoy lo hacen pidiéndole consultas a sistemas, y tardan. Olga Montoya, desarrolladora de frontend, recibe el encargo de construirles un **panel de pedidos**: una aplicación web que lista, filtra, crea y sigue pedidos. Los datos ya existen: Diego Paz construyó la API de pedidos en el curso [Backend y APIs](https://aaramirez.github.io/backend/01-que-hace-un-servidor.html), y Olga la va a consumir tal como está. El caso que se sigue en todo el curso es el pedido **59521** de Renata Ortiz, entregado en Quito, de 173,70 dólares.

> **Imagínalo así.** Piensa en una cocina de restaurante. El cliente ve un plato servido; no ve la despensa, las tablas de picar, el horno ni la lista de pedidos colgada sobre la mesada. El cocinero trabaja con ingredientes crudos y herramientas, y lo que sale por la ventanilla es otra cosa: cocido, porcionado, emplatado. En frontend pasa lo mismo. Olga escribe en un lenguaje cómodo para ella (componentes, JSX, módulos), y lo que sale hacia el navegador es otro código, preparado para viajar rápido y correr en cualquier pantalla. La cocina es la **cadena de herramientas**; la ventanilla, el servidor web.

Un **desarrollador de frontend** (*frontend developer*) construye la parte de una aplicación que corre en el dispositivo de quien la usa: lo que se ve, lo que se toca y lo que responde. Hace diez años eso era, sobre todo, maquetar páginas y agregar algo de JavaScript. Hoy una aplicación como el panel es un programa completo que vive en el navegador, y quien la construye responde por muchas cosas a la vez:

- **La interfaz como un árbol de componentes.** Piezas que reciben datos y se combinan; el capítulo 2 parte la pantalla del panel en ellas.
- **El estado.** Qué pedido está elegido, qué filtro está puesto, qué llegó del servidor y cuándo vence.
- **Los datos de la API.** Pedirlos, mostrar que están cargando, entender cada error y reintentar sin cobrar dos veces.
- **Los formularios.** El pedido nuevo, validado antes de mandarlo y otra vez en el servidor.
- **La accesibilidad.** Que el panel se use con teclado y con lector de pantalla, porque en el equipo de atención hay quien no usa el ratón.
- **El rendimiento.** Que la primera pantalla aparezca pronto y que cada clic responda sin demora.
- **Las pruebas.** Que un cambio de hoy no rompa lo que funcionaba ayer.

*Diagrama: **El trabajo de frontend alrededor del panel.** En el centro, el panel de pedidos de Tienda Ejemplo. A la izquierda, quien lo usa: el equipo de atención, con ratón, teclado o lector de pantalla. A la derecha, de dónde vienen los datos: la API de pedidos de Diego Paz. Arriba y abajo, las diez tareas de Olga con el capítulo del curso que las trata: herramientas, componentes, estado, datos de la API, formularios, otros frameworks, estilos, accesibilidad, rendimiento, y pruebas, patrones y prompts. La nota de abajo es el tema de este capítulo: todo pasa por la cadena de herramientas antes de llegar al navegador.* ([ver el diagrama](https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-diagrama-1))

Este curso parte de que ya escribes HTML, CSS y JavaScript. El marcado y la cascada están en [Páginas web](https://aaramirez.github.io/paginas-web/temario.html), y el lenguaje (módulos, promesas, el *event loop*) en [JavaScript](https://aaramirez.github.io/javascript/temario.html). Aquí se usan, no se explican. Tampoco se cuenta otra vez cómo se llegó a los frameworks de hoy: esa historia, de jQuery a React y las señales, está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/12-react.html). Lo que sí hace este curso es construir: un mismo proyecto que crece capítulo a capítulo, en React con JavaScript, con laboratorios donde ves cada render, cada petición y cada métrica.

## La cadena: transpilar, empaquetar, minificar y generar mapas de código fuente

El navegador entiende HTML, CSS y JavaScript estándar. Olga escribe algo parecido, pero no igual. Su primer componente, `App.jsx`, tiene esta línea:

```
<li key={p.pedidoId}><b>{p.pedidoId}</b> · {p.estado} · {formatearDinero(p.total)}</li>
```

Eso es **JSX** (*JavaScript XML*), una sintaxis que mezcla etiquetas con JavaScript y que ningún navegador entiende. Antes de llegar a él, la línea se convierte en llamadas a funciones de JavaScript corriente, algo como `jsx("li", { children: [...] }, p.pedidoId)`. Ese paso es el primero de una cadena de cuatro, y cada uno tiene nombre propio.

**Transpilar** (*transpile*) es traducir código de un lenguaje a otro del mismo nivel: de JSX a JavaScript, de TypeScript a JavaScript, o de JavaScript moderno a uno más viejo que entiendan navegadores antiguos. La palabra viene de *translate* y *compile*. Durante años lo hizo **Babel** (2014); hoy lo hacen herramientas escritas en lenguajes compilados, como SWC, esbuild y Oxc, mucho más rápidas. Cómo se transpila TypeScript en particular está en [TypeScript, capítulo 8](https://aaramirez.github.io/typescript/08-herramientas.html).

**Empaquetar** (*bundle*) es seguir cada `import` desde un punto de entrada, armar el **grafo de módulos** (*module graph*), es decir, quién importa a quién, y unir todo en uno o pocos archivos. El panel tiene cinco archivos propios, pero importa React, que a su vez trae `react-dom` y `scheduler`. Sin empaquetar, el navegador tendría que pedir cada archivo por separado y descubrir los siguientes recién al leer el anterior: una cascada de idas y vueltas.

**Sacudir el árbol** (*tree shaking*) es descartar, durante el empaquetado, el código que nadie usa. Como los `import` y `export` de los módulos ES son estáticos, el empaquetador puede saber sin ejecutar nada qué funciones se importan de verdad. Más abajo, un laboratorio lo muestra en detalle.

**Minificar** (*minify*) es reescribir el código para que ocupe menos sin cambiar lo que hace: quitar espacios y comentarios, acortar nombres de variables locales (`pedidos` pasa a ser `e`) y simplificar expresiones. El resultado es ilegible para una persona, pero idéntico para el motor de JavaScript.

*Diagrama: **La cadena de herramientas de `npx vite build`, con cifras medidas.** A la izquierda, lo que escribe Olga en `src/` (unos 5 kB) y las bibliotecas de `node_modules/`, con más de 600 kB de fuente. En el centro, los cuatro pasos en orden: transpilar el JSX (Oxc), resolver los `import` y empaquetar (Rolldown), sacudir el árbol y minificar. A la derecha, la carpeta `dist/`: un `index.html`, un JavaScript de 220,8 kB que viaja comprimido como 69,3 kB, un CSS de 0,38 kB y, si se pide, un mapa de código fuente de 1.049,8 kB que solo descarga DevTools. Las cifras son de esta máquina, con Vite 8.3.8 y React 19.3.1.* ([ver el diagrama](https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-diagrama-2))

Queda un problema. Si el código que corre en el navegador está minificado, ¿cómo se depura? Un error que dice «`e is not a function` en la línea 1, columna 48.213» no sirve de nada. La solución es un **mapa de código fuente** (*source map*): un archivo `.map`, en JSON, que dice para cada trozo del código generado de qué archivo, línea y columna del original vino. Las DevTools del navegador lo leen y te muestran `App.jsx` tal como lo escribiste, con sus nombres y sus comentarios, aunque lo que corre sea la versión minificada. El formato nació en 2009 en herramientas de Google, se difundió con su tercera versión, de 2011, y hoy es una norma de Ecma, la ECMA-426. El navegador solo pide el `.map` cuando abres DevTools: quien usa el panel no lo descarga nunca.

> **Laboratorio interactivo: Un empaquetador simulado: del árbol de módulos al paquete final, con el tamaño de cada parte**
>
> Recorre los seis pasos del empaquetado del panel y mira cuánto pesa cada módulo en cada uno: el grafo que encuentra el empaquetador, el JSX transformado, lo que queda después de sacudir el árbol, el archivo unido, el minificado y el comprimido que viaja por la red. Activa el mapa de código fuente y compara su tamaño con el del paquete. Las cifras de casi todos los pasos son las medidas en el proyecto.
>
> Se usa en la página: https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-lab-1

El laboratorio enseña dos cosas que sorprenden la primera vez. La primera es que el código de Olga casi no pesa: menos de 1,5 kB de los 220,8 kB del paquete. Más del 93 % es `react-dom`, la parte de React que dibuja en el navegador. Eso es normal en una aplicación chica, y se mira con otros ojos en el capítulo 10, cuando el panel crezca. La segunda es que la versión de desarrollo de `react-dom`, que trae advertencias y nombres legibles y pesa 1,18 MB, nunca llega al paquete: el empaquetador reemplaza `process.env.NODE_ENV` por `"production"`, la rama que la carga queda muerta y la sacude junto con todo lo demás que nadie usa.

## Empaquetadores: Webpack, esbuild, Rollup y Vite. Su historia está en Aplicaciones web

Hay muchos empaquetadores, y cada uno nació para resolver un dolor del anterior. Cómo se llegó de las etiquetas `<script>` sueltas a los módulos, y de ahí a Browserify y Webpack, se cuenta paso a paso en [Aplicaciones web, capítulo 9](https://aaramirez.github.io/aplicaciones-web/09-modulos-y-carga-diferida.html). Aquí importa otra pregunta: qué hace bien cada uno hoy y cuál usa el panel.

*Diagrama: **Siete empaquetadores y la idea que trajo cada uno.** Una tabla con el año, el nombre, el lenguaje en que está escrito y su aporte: Browserify (2011), el `require` de Node en el navegador; Webpack (2012), todo archivo es un módulo y la división de código; Rollup (2015), módulos ES y *tree shaking*; Parcel (2017), cero configuración; esbuild (2020, en Go), velocidad; Vite (2020), no empaquetar en desarrollo; y Vite 8 con Rolldown (2026, en Rust), un solo empaquetador para desarrollo y producción, que es el del panel.* ([ver el diagrama](https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-diagrama-3))

**Webpack**, de Tobias Koppers, sigue en miles de proyectos grandes. Su fuerza es la configuración: con **cargadores** (*loaders*) convierte cualquier archivo en módulo (CSS, imágenes, fuentes) y con *plugins* cambia casi cualquier parte del proceso. Su costo es esa misma configuración y la velocidad: en un proyecto grande, arrancar el servidor de desarrollo puede tardar minutos. **Rollup**, de Rich Harris, nació para empaquetar bibliotecas y popularizó el *tree shaking*; su forma de escribir *plugins* se volvió un estándar que heredaron otros. **esbuild**, de Evan Wallace, escrito en Go, demostró que un empaquetador compilado y en paralelo podía ser decenas de veces más rápido que uno en JavaScript, y le cambió la expectativa a todo el ecosistema.

**Vite** (en francés, «rápido»), que Evan You publicó en 2020, partió de una observación: mientras programas no hace falta empaquetar, porque los navegadores ya entienden `import`. Durante años usó dos herramientas: esbuild en desarrollo y Rollup en producción. Esa doble vía traía diferencias sutiles entre lo que veías al programar y lo que se publicaba. **Vite 8**, estable desde el 12 de marzo de 2026, las unificó en **Rolldown**, un empaquetador escrito en Rust y compatible con los *plugins* de Rollup, y en **Oxc**, un compilador de la misma familia que analiza, transforma y minifica. Es la versión que usa el panel (8.3.8).

Otras herramientas del mercado, como ejemplos públicos: **Rspack** y **Turbopack** siguen la línea de Webpack pero escritas en Rust; **Parcel** apuesta a no configurar nada. Y casi nadie elige el empaquetador a mano cuando usa un *metaframework* como Next.js, Remix o Astro: viene incluido. Para una aplicación de una sola página como el panel, la recomendación de la propia documentación de React desde febrero de 2025, cuando dejó de recomendar Create React App, es usar un framework o una herramienta de construcción como Vite.

> **Laboratorio interactivo: *Tree shaking*: importa una función o la biblioteca entera y mira lo que queda en el paquete**
>
> El panel usa una biblioteca de fechas inventada, «fechas-ejemplo», con siete funciones y tres piezas internas. Elige qué funciones usa el panel y cómo las importa (por nombre, con `import *`, como un objeto con todo o con `require()`), y mira qué piezas entran al paquete y cuánto pesan. Los pesos son simulados.
>
> Se usa en la página: https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-lab-2

La regla que deja el laboratorio vale para cualquier empaquetador: el *tree shaking* funciona cuando el análisis puede ser **estático**. Un `import { formatearFecha }` se puede seguir sin ejecutar nada; un `require()` de CommonJS, o una biblioteca que exporta un único objeto con todas sus funciones adentro, no. Por eso, al elegir una biblioteca para el frontend, conviene mirar si publica módulos ES con exportaciones por nombre.

## El servidor de desarrollo y la recarga en caliente (HMR)

Empaquetar todo cada vez que Olga guarda un archivo sería lento. Por eso, mientras se programa, se usa otra herramienta: el **servidor de desarrollo** (*dev server*), un servidor web local que entrega el proyecto al navegador y lo vigila. El de Vite no empaqueta: cuando el navegador pide `/src/App.jsx`, lo transforma en ese momento (JSX a JavaScript) y lo devuelve como un módulo ES suelto. Lo que no cambia casi nunca, las dependencias de `node_modules`, se **preempaqueta** una sola vez y se guarda en una caché.

Lo mejor del servidor de desarrollo es la **recarga en caliente de módulos** (*hot module replacement*, HMR). Al abrir la página, el cliente de Vite abre un **WebSocket** (*WebSocket*, una conexión que queda abierta en los dos sentidos) con el servidor. Cuando Olga guarda un archivo, el vigilante del servidor lo detecta y avisa por esa conexión qué módulo cambió; el navegador pide solo ese módulo y lo reemplaza sin recargar la página. En React, la pieza que hace el reemplazo es **React Refresh** (*Fast Refresh*): cambia el componente y conserva su estado. Si Olga había hecho tres clics en un contador, el contador sigue en 3.

*Diagrama: **El servidor de desarrollo y la recarga en caliente.** Tres participantes: el editor de Olga, el servidor de Vite y el navegador, con el tiempo hacia abajo. ① El navegador pide la página y recibe `index.html` con el cliente de Vite. ② Pide `main.jsx`, `App.jsx` y cada módulo que importan; el servidor transforma cada uno al pedirlo (al cargar el panel fueron 15 peticiones, medidas). ③ Se abre el WebSocket y la consola dice `[vite] connected.` ④ Olga guarda `App.jsx` y el vigilante lo ve. ⑤ El servidor avisa `update /src/App.jsx`. ⑥ El navegador pide solo ese módulo. ⑦ React Refresh cambia `App` sin recargar y el contador sigue en 3 clics. A la derecha, la comparación: en producción la página baja 3 archivos.* ([ver el diagrama](https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-diagrama-4))

Fíjate en la cifra de la figura. En desarrollo, el panel de este capítulo se carga con 15 peticiones: la página, el cliente de Vite, cada archivo de `src/` y los trozos preempaquetados de React. En producción, con 3 basta. Esa diferencia es la razón de ser de las dos herramientas: en desarrollo conviene tener muchos módulos sueltos, porque cambiar uno es barato; en producción conviene tener pocos archivos grandes, porque cada ida y vuelta por la red cuesta. Por eso nunca se mide el rendimiento de una aplicación en el servidor de desarrollo: se mide el paquete de producción, como hace el capítulo 10.

El servidor de desarrollo hace una cosa más que el panel necesita desde el primer día: actúa de **proxy** (*proxy*, un intermediario que reenvía peticiones). El navegador pide `/api/v1/pedidos` a `localhost:5173`, el mismo origen de la página, y el servidor de Vite reenvía la petición a la API simulada en `127.0.0.1:8000`. Así el navegador no ve dos orígenes distintos y no hace falta configurar **CORS** (*Cross-Origin Resource Sharing*, el permiso que da un servidor para que lo llamen páginas de otro origen) mientras se programa. La línea que lo hace está en el `vite.config.js` del proyecto: `server: { proxy: { "/api": "http://127.0.0.1:8000" } }`.

## Gestores de paquetes y monorepos: npm, pnpm, Yarn y workspaces

El panel depende de React, Vite, Vitest y una docena de bibliotecas más, que a su vez dependen de otras. Quien las descarga, las pone en su lugar y recuerda qué versión exacta se usó es el **gestor de paquetes** (*package manager*). El primero y el que viene con Node es **npm**; qué es un paquete, cómo resuelve Node los `import` y cómo se publica en el registro están en [JavaScript](https://aaramirez.github.io/javascript/temario.html). Aquí importa lo que cambia en un proyecto de frontend.

El archivo `package.json` del panel declara las dependencias con su versión. En este curso van fijas (`"react": "19.3.1"`), pero lo común es escribir un **rango**: `"^19.3.1"` acepta cualquier 19.x.y igual o mayor, porque según el versionado semántico un cambio en el primer número es el único que puede romper algo. El versionado semántico y cómo se publican versiones están en [DevOps](https://aaramirez.github.io/devops/temario.html). Como un rango deja margen, la versión exacta que se instaló queda anotada en otro archivo, el **archivo de bloqueo** (*lockfile*): `package-lock.json` en npm. Con el mismo archivo de bloqueo, la computadora de Olga, la de Diego y el servidor de integración continua instalan exactamente los mismos 165 paquetes. En la integración continua se usa `npm ci`, que instala solo lo que dice el archivo de bloqueo y falla si no coincide con `package.json`.

npm instala en `node_modules/` una copia de cada paquete por proyecto, en una estructura casi plana: todas las dependencias, también las indirectas, quedan al mismo nivel. Tiene dos costos. Ocupa disco (161 MB en el panel, en la máquina del autor) y permite un error silencioso, las **dependencias fantasma** (*phantom dependencies*): tu código puede importar un paquete que no declaraste, solo porque otro lo trajo, y el día que ese otro deja de traerlo, tu proyecto se rompe.

**Yarn**, que Facebook publicó en 2016, cuando npm todavía no generaba un archivo de bloqueo por defecto, trajo instalaciones reproducibles y más rápidas, y npm adoptó después esas ideas. **pnpm** atacó los dos costos de la estructura plana: guarda cada archivo de cada versión **una sola vez** en un almacén global del disco, direccionado por contenido, y en cada proyecto lo enlaza con **enlaces duros** (*hard links*) en lugar de copiarlo. Además, cada paquete solo ve las dependencias que declaró, así que las dependencias fantasma fallan enseguida en lugar de esperar al peor momento.

*Diagrama: **Tres formas de guardar las dependencias.** Primera columna, npm: un `node_modules` plano en cada proyecto y un `package-lock.json` que fija cada versión; en el panel, 165 paquetes y unos 161 MB. Segunda, pnpm: un almacén único en el disco, del que cada proyecto toma los archivos con enlaces duros dentro de `node_modules/.pnpm`, y un paquete solo ve lo que declaró. Tercera, un monorepo con *workspaces*: un `package.json` raíz que lista `paquetes/*`, tres paquetes (panel, componentes y cliente de API), un solo archivo de bloqueo y un solo `node_modules`, y el panel usa los componentes por un enlace, sin publicarlos. Abajo, la regla: el `package.json` dice qué rangos se aceptan; el archivo de bloqueo, qué versión exacta se instaló.* ([ver el diagrama](https://aaramirez.github.io/frontend/01-frontend-moderno.html#01-diagrama-5))

Cuando una empresa tiene varios frontends que comparten piezas (el panel de pedidos, la web de la tienda y un panel de inventario que usan los mismos botones y el mismo cliente de la API), aparece la tentación de publicar esas piezas como paquetes y versionarlos. Un **monorepo** (*monorepo*) es la alternativa: todos los proyectos viven en un mismo repositorio. Los tres gestores lo soportan con **workspaces** (*workspaces*): el `package.json` de la raíz declara `"workspaces": ["paquetes/*"]`, cada carpeta de `paquetes/` es un paquete con su propio `package.json`, y el gestor instala todo con un solo archivo de bloqueo y enlaza los paquetes locales entre sí. Si el panel declara que depende de `componentes`, recibe la carpeta local, y un cambio en un botón se ve en el panel al instante, sin publicar nada. Herramientas como Nx o Turborepo se agregan encima para correr solo las pruebas y construcciones de lo que cambió.

El proyecto del curso usa la forma más simple que funciona: un solo `package.json` y un solo `npm install` en la raíz, y una carpeta por capítulo que Vite sirve como si fuera un proyecto aparte. No es un monorepo con *workspaces*, pero se le parece: las carpetas comparten las dependencias y una puede importar de otra, como hace el capítulo 2 con las funciones de formato de este.

## Crear el proyecto del panel de pedidos

Para empezar un proyecto así desde cero, Olga escribiría `npm create vite@latest`, elegiría la plantilla de React con JavaScript y obtendría un esqueleto con `index.html`, `src/main.jsx`, `src/App.jsx`, un `vite.config.js` y un `package.json`. En el curso ese paso ya está hecho: el proyecto `panel-ejemplo` trae las dependencias fijas de todos los capítulos, la API simulada y una carpeta por capítulo. Así todas las prácticas usan las mismas versiones y dan las mismas cifras.

```
panel-ejemplo/
  package.json              dependencias fijas: React 19.3.1, Vite 8.3.8, Vitest 5.1.0…
  vite.config.js            el plugin de React, el proxy de /api y la configuración de Vitest
  api/servidor.mjs          la API simulada de pedidos (npm run api, puerto 8000)
  datos/tienda.json         la muestra de Tienda Ejemplo
  cap01_frontend_moderno/   index.html y src/ de este capítulo
  cap02_componentes/        …una carpeta por capítulo
```

La carpeta de este capítulo es la versión cero del panel. `index.html` carga un solo módulo, `src/main.jsx`, que monta el componente `App` dentro de `<div id="raiz">`. `App` pide los cinco pedidos más recientes a `/api/v1/pedidos?limite=5` y los muestra con dos funciones de `utilidades.js`: `formatearDinero`, que convierte `{"monto": "173.70", "moneda": "USD"}` en «173,70 USD» sin pasar nunca por un número de coma flotante, y `formatearFecha`, que lee la fecha ISO 8601 de la API en la hora de la tienda. Una tercera función, `generarInformeCSV`, existe pero nadie la importa: está para ver el *tree shaking* de verdad. Y un botón con un contador sirve para ver la recarga en caliente. Pedir los datos así, con `useEffect` y `fetch` sueltos dentro del componente, es provisorio: el capítulo 3 explica `useEffect` y el capítulo 5 arma un cliente de API como corresponde.

### Práctica (en la terminal): Levanta el panel y mira la recarga en caliente

Vas a descargar el proyecto del curso, instalar sus dependencias una sola vez, levantar la API simulada y abrir el panel con el servidor de desarrollo de Vite. Necesitas Node 22.18 o más nuevo (`node --version` lo dice) y un navegador. En una primera terminal:

```
# Windows (PowerShell)
curl.exe -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
tar -xf panel-ejemplo.zip
cd panel-ejemplo
npm install
npm run api

# macOS y Linux
curl -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
unzip panel-ejemplo.zip
cd panel-ejemplo
npm install
npm run api
```

Abre una segunda terminal, entra a la carpeta `panel-ejemplo` y escribe:

```
npx vite cap01_frontend_moderno --config vite.config.js
```

1. Abre `http://localhost:5173` en el navegador, abre las DevTools (F12) en la pestaña **Red** (*Network*) y recarga la página. Cuenta las peticiones.
2. Haz tres clics en «Contador de prueba».
3. Abre `cap01_frontend_moderno/src/App.jsx` en tu editor, cambia el texto «Tienda Ejemplo · equipo de atención» por otro y guarda. Mira el navegador, la consola de las DevTools y la segunda terminal.
4. Detén los dos servidores con Ctrl+C.

**Qué observar:** el panel muestra cinco pedidos, del más nuevo al más viejo: 59530 (pagado, 48,90 USD), 59521 (entregado, 173,70 USD), 59540, 59538 y 59537. La pestaña Red muestra unas 15 peticiones: la página, `/@vite/client`, cada archivo de `src/` (también `utilidades.js` entero, con su `generarInformeCSV`) y los trozos de React preempaquetados en `node_modules/.vite`. La petición a `/api/v1/pedidos?limite=5` aparece dos veces: es el modo estricto de React, que en desarrollo ejecuta los efectos dos veces a propósito (el capítulo 3 explica por qué). Al guardar, el texto cambia sin recargar, el contador sigue en 3, la consola dice `[vite] hot updated: /src/App.jsx` y la terminal, `hmr update /src/App.jsx`. Sin el `--config vite.config.js`, Vite no carga la configuración de la raíz: la API no responde (no hay proxy) y cada cambio recarga la página entera.

El servidor de desarrollo es para programar. Para entregar, se construye el paquete de producción con `npx vite build`, que escribe la carpeta `dist/`, y se mira con `npx vite preview`, un servidor mínimo que sirve esa carpeta tal como la serviría un servidor web real.

### Práctica (en la terminal): Arma el paquete de producción y búscale lo que falta

Vas a construir el paquete del panel, mirar su tamaño, comprobar que `generarInformeCSV` no llegó al paquete y ver el código original desde la versión minificada. Necesitas el proyecto instalado (la práctica anterior) y la API corriendo en otra terminal con `npm run api`. Desde la carpeta `panel-ejemplo`:

```
npx vite build cap01_frontend_moderno --config vite.config.js
```

Busca el texto de la función que nadie usa en el paquete y en el código fuente:

```
# Windows (PowerShell)
Get-ChildItem cap01_frontend_moderno\dist\assets
Select-String -Path cap01_frontend_moderno\dist\assets\*.js -Pattern "INFORME-CSV" -SimpleMatch
Select-String -Path cap01_frontend_moderno\src\utilidades.js -Pattern "INFORME-CSV" -SimpleMatch

# macOS y Linux
ls -l cap01_frontend_moderno/dist/assets
grep -c "INFORME-CSV" cap01_frontend_moderno/dist/assets/*.js
grep -c "INFORME-CSV" cap01_frontend_moderno/src/utilidades.js
```

Ahora constrúyelo con mapa de código fuente y sírvelo como en producción:

```
npx vite build cap01_frontend_moderno --config vite.config.js --sourcemap
npx vite preview cap01_frontend_moderno --config vite.config.js
```

1. Abre `http://localhost:4173` con la pestaña Red de las DevTools y recarga. Cuenta las peticiones.
2. En la pestaña **Fuentes** (*Sources*), busca `App.jsx`. Ábrelo y compáralo con el archivo `index-….js` que también aparece.
3. Detén el servidor con Ctrl+C.

**Qué observar:** la construcción transforma 17 módulos y escribe tres archivos: `index.html` de 0,52 kB, un CSS de 0,38 kB y un JavaScript con un nombre como `index-sIkIp_QR.js` de 220,79 kB, con 69,25 kB después de gzip (las cifras de la máquina del autor; pueden variar unos bytes). La búsqueda de `INFORME-CSV` no encuentra nada en `dist/` (`grep -c` imprime 0) y sí en `src/utilidades.js`, en la línea 31: el *tree shaking* sacó la función del paquete. Con `--sourcemap` aparece además un `.js.map` de 1.049,77 kB. En `vite preview` el panel baja con 3 archivos más la petición a la API, y en Fuentes aparece `App.jsx` con sus comentarios en español, reconstruido desde el mapa, al lado del `index-….js` minificado en una sola línea.

> **En la práctica.** **Elegir la cadena para un proyecto nuevo, hoy.** Para una aplicación interna de una sola página, como el panel, la opción más común es Vite con la plantilla de React; Create React App, que fue la puerta de entrada de React durante años, dejó de recomendarse el 14 de febrero de 2025. Si la aplicación necesita que el servidor genere el HTML (para buscadores o para que la primera pantalla llegue antes), se elige un *metaframework*, como Next.js o React Router en modo framework, que trae su propia cadena; dónde conviene renderizar cada cosa se discute en [Aplicaciones web, capítulo 14](https://aaramirez.github.io/aplicaciones-web/14-de-vuelta-al-servidor.html). En equipos con varios frontends que comparten piezas, un monorepo con *workspaces* (npm, pnpm o Yarn) y una herramienta como Nx o Turborepo evita publicar paquetes internos. En la integración continua, la regla es la misma en todos los casos: `npm ci` con el archivo de bloqueo versionado, y la construcción de producción como paso que puede fallar. Son ejemplos públicos; las piezas son las de este capítulo: transpilar, empaquetar, sacudir, minificar, servir en desarrollo y fijar las versiones.

## Lo que te llevas

**El código fuente y el código que se entrega son cosas distintas, y una herramienta los separa.** Olga escribe JSX y módulos cómodos de leer; el navegador recibe un archivo transpilado, empaquetado, sacudido y minificado, y un mapa de código fuente une los dos cuando hay que depurar. En el panel, eso es pasar de cinco archivos propios y más de 600 kB de bibliotecas a un JavaScript de 220,8 kB que viaja como 69,3 kB, sin `generarInformeCSV` y sin la versión de desarrollo de React. Mientras se programa, el servidor de desarrollo de Vite hace lo contrario: no empaqueta, entrega módulos sueltos y, con la recarga en caliente, cambia un componente sin perder lo que había en pantalla. Entre medio, el gestor de paquetes fija las versiones con un archivo de bloqueo para que todas las máquinas construyan lo mismo, y los *workspaces* permiten compartir piezas entre proyectos sin publicarlas. El capítulo siguiente abre la carpeta `src/` y parte la pantalla del panel en componentes.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre transpilar y empaquetar?**
  Respuesta: Transpilar traduce el código de cada archivo a otro lenguaje del mismo nivel (JSX o TypeScript a JavaScript). Empaquetar sigue los `import` desde un punto de entrada, arma el grafo de módulos y une todo en uno o pocos archivos.
- **¿Por qué el paquete del panel no trae la versión de desarrollo de `react-dom`, si su entrada importa las dos?**
  Respuesta: Porque al construir para producción el empaquetador reemplaza `process.env.NODE_ENV` por `"production"`; la rama que carga la versión de desarrollo queda muerta y el *tree shaking* la descarta.
- **¿Por qué `import { formatearFecha } from "…"` permite sacudir el árbol y `require("…")` no?**
  Respuesta: Porque los `import` de los módulos ES son estáticos: se pueden analizar sin ejecutar nada. `require()` es una llamada que corre en tiempo de ejecución y su argumento o lo que se lee del resultado podrían calcularse, así que el empaquetador deja el módulo entero.
- **¿Quién descarga el mapa de código fuente?**
  Respuesta: Solo las DevTools, cuando las abres, para mostrar el código original. Quien usa la aplicación no lo baja.
- **¿Por qué el servidor de desarrollo no empaqueta, si el paquete de producción carga con menos peticiones?**
  Respuesta: Porque en desarrollo lo importante es que cada cambio se vea al instante: transformar y reemplazar un solo módulo es barato. En producción importa la red, y pocos archivos grandes cuestan menos idas y vueltas que muchos chicos.
- **¿Qué problema resuelve el archivo de bloqueo y cuál resuelve pnpm?**
  Respuesta: El archivo de bloqueo fija la versión exacta de cada paquete instalado, para que todas las máquinas instalen lo mismo. pnpm, además, guarda cada archivo una sola vez en un almacén global y hace que cada paquete vea solo sus dependencias declaradas, lo que ahorra disco y evita las dependencias fantasma.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los *import maps* del navegador y podrían reemplazar al empaquetador en algunos proyectos?
   Pista: busca «import maps MDN» y «importmap without bundler».
2. ¿Qué diferencia hay entre gzip y Brotli, y cómo decide el servidor cuál usar con la cabecera `Accept-Encoding`?
   Pista: busca «Brotli vs gzip Accept-Encoding Content-Encoding».
3. ¿Qué son las `peerDependencies` y por qué un paquete como `react-dom` declara a `react` como una?
   Pista: busca «npm peerDependencies react-dom».
4. ¿Qué es un ataque a la cadena de suministro en npm y qué aportan `npm audit` y la procedencia firmada (*provenance*)?
   Pista: busca «npm supply chain attack provenance».
5. ¿Qué es Corepack y cómo fija qué gestor de paquetes, y qué versión, usa un proyecto?
   Pista: busca «Corepack packageManager field».

## Para saber más

### Para saber más

- [Why Vite](https://vite.dev/guide/why) · por qué el servidor de desarrollo de Vite no empaqueta y por qué la producción sí, en inglés
- [Vite 8.0 is out!](https://vite.dev/blog/announcing-vite8) · el anuncio de Vite 8, del 12 de marzo de 2026, con Rolldown y Oxc, en inglés
- [What are source maps?](https://web.dev/articles/source-maps) · cómo funcionan los mapas de código fuente y cómo los usan las DevTools, en inglés
- [ECMA-426: Source map format](https://tc39.es/ecma426/) · la norma del formato de los mapas de código fuente, en inglés
- [Motivation · pnpm](https://pnpm.io/motivation) · el almacén direccionado por contenido y la estructura de node_modules de pnpm, en inglés
- [Sunsetting Create React App](https://react.dev/blog/2025/02/14/sunsetting-create-react-app) · por qué React dejó de recomendar Create React App y qué propone en su lugar, en inglés
