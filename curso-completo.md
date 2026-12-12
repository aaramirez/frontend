# Frontend

> Construir interfaces hoy: empaquetadores, componentes, React a fondo, estado, consumo de APIs, formularios, estilos, accesibilidad, rendimiento, pruebas y los patrones de arquitectura del frontend.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/frontend/

---

# Tabla de contenido

*Los 13 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/temario.html.

## Parte 1 · Herramientas y componentes

La cadena de herramientas que convierte el código en lo que baja el navegador, y el componente como unidad de la interfaz.

### 01. El frontend moderno y su cadena de herramientas

Del código que escribes al que descarga el navegador: transpilar, empaquetar, minificar y servir en desarrollo.

- Qué hace hoy un desarrollador de frontend
- La cadena: transpilar, empaquetar, minificar y generar mapas de código fuente
- Empaquetadores: Webpack, esbuild, Rollup y Vite. Su historia está en Aplicaciones web
- El servidor de desarrollo y la recarga en caliente (HMR)
- Gestores de paquetes y monorepos: npm, pnpm, Yarn y workspaces
- Crear el proyecto del panel de pedidos

**Laboratorios**

- Un empaquetador simulado: del árbol de módulos al paquete final, con el tamaño de cada parte
- *Tree shaking*: importa una función o la biblioteca entera y mira lo que queda en el paquete

**Lo que te llevas:** El código fuente y el código que se entrega son cosas distintas, y una herramienta los separa.

### 02. Componentes: props, composición y ciclo de vida

La interfaz como un árbol de piezas que reciben datos, se combinan y se vuelven a dibujar cuando algo cambia.

- Qué es un componente y cómo partir una pantalla en componentes
- Props: datos que bajan por el árbol
- Eventos: avisos que suben
- Composición: `children` y espacios para contenido (*slots*)
- El ciclo de vida: montar, actualizar y desmontar
- Listas y claves. La reconciliación por dentro está en Aplicaciones web
- Props tipadas: el detalle está en TypeScript

**Laboratorios**

- Parte una pantalla del panel en componentes arrastrando recuadros, y mira el árbol que resulta
- Un árbol de componentes que se vuelve a dibujar: cambia una prop y mira qué ramas se iluminan

**Lo que te llevas:** Datos hacia abajo, eventos hacia arriba.

### 03. React a fondo: hooks, efectos y contexto

`useState`, `useEffect`, `useMemo` y `useContext`, cuándo se vuelve a dibujar un componente y cómo evitarlo.

- `useState` y por qué el estado no cambia al instante
- Qué provoca un nuevo render
- `useEffect`: sincronizar con el mundo exterior, y cuándo no hace falta
- `useRef`, `useMemo` y `useCallback`
- Contexto: datos para todo un subárbol
- Hooks propios
- Suspense, transiciones y el compilador de React
- Next.js y los *metaframeworks*. Dónde se renderiza (SSR, SSG, islas) está en Aplicaciones web

**Laboratorios**

- Visualizador de renders: interactúa con el panel y mira cuántas veces se dibuja cada componente y por qué
- Un efecto con dependencias mal puestas: el bucle infinito y cómo arreglarlo

**Lo que te llevas:** Derivar en lugar de sincronizar: calcular del estado lo que se pueda y usar efectos solo para el exterior.

## Parte 2 · Estado y datos

Dónde vive cada dato, cómo llega del servidor y cómo vuelve desde un formulario.

### 04. Estado: local, global y del servidor

Tres clases de estado que piden herramientas distintas: Redux, Zustand, TanStack Query y máquinas de estado.

- Las tres clases: estado local, estado global de la interfaz y estado del servidor
- Subir el estado y cuándo deja de alcanzar
- Redux Toolkit: acciones, reductores y una sola tienda
- Zustand y las tiendas pequeñas
- TanStack Query: caché, revalidación y reintentos del estado del servidor
- Máquinas de estado con XState
- El estado en la URL: filtros y páginas que se pueden compartir

**Laboratorios**

- El mismo carrito en `useState`, Redux y Zustand, con el código y los renders de cada uno
- La caché de TanStack Query animada: datos frescos, viejos y revalidándose

**Lo que te llevas:** Separar el estado del servidor del estado de la interfaz, y darle a cada uno su herramienta.

### 05. Consumir APIs REST con los lineamientos de referencia

El sobre de respuesta, los errores con `traceId`, la paginación, la idempotencia y los avisos por SSE, del lado del cliente.

- Un cliente HTTP para toda la aplicación
- El sobre de respuesta: `data` en el éxito y errores con `traceId`
- Cada código de estado y qué ve la persona
- Paginación, filtros y orden en la interfaz
- Reintentos seguros con clave de idempotencia
- Operaciones asíncronas con `202 Accepted` y avisos por SSE
- El token de sesión y su renovación. El diseño de las APIs y la autenticación están en Backend y APIs
- Estados de carga, vacío y error

**Laboratorios**

- Un cliente que maneja cada código de estado: elige la respuesta del servidor y mira cómo reacciona el panel
- Un pedido que tarda: síguelo con `202 Accepted` y SSE hasta que termina

**Lo que te llevas:** Un solo cliente de API que traduce el contrato del servidor a estados que la interfaz entiende.

### 06. Formularios y validación

Controlados o no, validación en el cliente y en el servidor, y esquemas compartidos.

- Componentes controlados y no controlados
- React Hook Form y los formularios de Angular
- Validar con esquemas: Zod
- Validar en el cliente y en el servidor, siempre en los dos
- Mostrar errores: cuándo y dónde
- Formularios largos y de varios pasos
- Acciones del servidor y actualizaciones optimistas

**Laboratorios**

- El formulario de nuevo pedido con validación en el cliente y en el servidor: rompe cada regla y mira quién la atrapa
- Actualización optimista: crea un pedido con la red lenta o caída y mira cómo se revierte

**Lo que te llevas:** Un esquema de validación como fuente única, usado en el cliente y en el servidor.

## Parte 3 · Otros frameworks y estilos

El mismo panel en Angular, Vue y Svelte, y las formas de darle estilo a una aplicación entera.

### 07. Angular, Vue y Svelte comparados

El mismo componente en cuatro frameworks, con su forma de manejar plantillas, estado y reactividad.

- Angular: componentes, servicios, inyección de dependencias y señales
- Vue: componentes de un solo archivo y la API de composición
- Svelte: un compilador y las runas
- Plantillas frente a JSX
- Reactividad: DOM virtual frente a señales. El origen de cada idea está en Aplicaciones web
- Cómo elegir: equipo, tamaño del proyecto y ecosistema

**Laboratorios**

- Cuatro implementaciones lado a lado: el mismo filtro de pedidos en React, Angular, Vue y Svelte, con el código y el tamaño del paquete

**Lo que te llevas:** Los frameworks cambian; los conceptos (componentes, estado, reactividad) se transfieren.

### 08. Estilos y sistemas de diseño

CSS Modules, Tailwind, CSS-in-JS y tokens de diseño: cómo mantener una aplicación grande coherente.

- El problema: CSS global en una aplicación con cientos de componentes
- CSS Modules y el alcance por componente
- Tailwind y las clases utilitarias
- CSS-in-JS y su costo en ejecución
- Tokens de diseño, temas y modo oscuro
- Sistemas de diseño y bibliotecas de componentes
- Storybook: catálogo de componentes
- La cascada, el modelo de caja y el diseño adaptable están en Páginas web

**Laboratorios**

- El mismo botón con cada técnica: el código, el CSS generado y lo que pesa
- Cambia un token de diseño y mira cómo se propaga a todo el panel, en modo claro y oscuro

**Lo que te llevas:** Tokens de diseño como fuente única de la apariencia.

## Parte 4 · Calidad y arquitectura

Una aplicación que todos pueden usar, que carga rápido, que se prueba y que crece sin desordenarse.

### 09. Accesibilidad de aplicaciones

ARIA, foco, teclado y lectores de pantalla en componentes interactivos: menús, diálogos y avisos.

- Lo que cambia en una aplicación: contenido que aparece, desaparece y se actualiza
- La primera regla de ARIA: no usar ARIA si hay un elemento nativo
- Roles, estados y propiedades
- Manejo del foco: diálogos, menús y cambios de pantalla
- Navegar solo con el teclado
- Regiones vivas: avisos para el lector de pantalla
- Auditar con axe y Lighthouse. La accesibilidad del marcado está en Páginas web

**Laboratorios**

- Navega el panel solo con el teclado: encuentra dónde se pierde el foco y arréglalo
- Un lector de pantalla simulado: mira lo que oye una persona al abrir un diálogo, con y sin ARIA

**Lo que te llevas:** Usar elementos nativos primero y manejar el foco en cada cambio de pantalla.

### 10. Rendimiento: Core Web Vitals

LCP, INP y CLS, y las técnicas para mejorarlos: dividir el código, cargar después, optimizar imágenes.

- Las Core Web Vitals: LCP, INP y CLS
- Medir en el laboratorio y medir con usuarios reales
- Presupuestos de tamaño del paquete
- División de código y carga diferida
- Imágenes y fuentes
- Listas largas: virtualización
- Evitar renders de más

**Laboratorios**

- Medidor de LCP, INP y CLS: activa y desactiva optimizaciones y mira cómo cambian las métricas
- Una lista de 10 000 pedidos con y sin virtualización

**Lo que te llevas:** Medir primero, y optimizar lo que ve y siente la persona.

### 11. Pruebas de interfaz

Testing Library para componentes, Playwright de punta a punta y servidores simulados con MSW.

- Qué probar en el frontend. La pirámide y TDD están en Ingeniería de software
- Vitest y Jest
- Testing Library: probar como lo usa una persona
- Simular la API con MSW
- Playwright: pruebas de punta a punta
- Regresión visual
- Pruebas en la integración continua

**Laboratorios**

- Una prueba de punta a punta grabada: crea un pedido y mira cada paso con su captura
- Rompe un componente y mira qué pruebas fallan y por qué

**Lo que te llevas:** Probar el comportamiento que ve la persona, no los detalles de la implementación.

### 12. Patrones y arquitectura del frontend

Contenedor y presentación, hooks propios, máquinas de estado, arquitectura por funcionalidades y micro frontends.

- Componentes contenedores y de presentación
- Composición frente a herencia
- Hooks propios, *render props* y componentes de orden superior
- Flux y Redux como patrón
- Máquinas de estado para flujos complejos
- Arquitectura por funcionalidades (*feature-sliced*) y la estructura de carpetas
- Micro frontends: cuándo valen la pena
- Una forma recomendada según algunos lineamientos de referencia: estado, formularios, pruebas y *quality gates*

**Laboratorios**

- Reorganiza el panel de carpetas por tipo a carpetas por funcionalidad, y mira las dependencias entre módulos
- Un flujo de pago modelado como máquina de estados: dispara eventos y mira las transiciones

**Lo que te llevas:** Organizar por funcionalidad y separar la lógica de la presentación.

### 13. Prompts para generar un frontend de producción

Qué pedirle a un asistente para que los componentes que genera manejen sus estados, sean accesibles, rápidos y estén probados.

- La demo que solo funciona con datos perfectos: lo que el asistente omite si no se pide
- El archivo de instrucciones del frontend: estructura por funcionalidades, librerías permitidas, sistema de diseño y comandos (el método general está en Ingeniería de software)
- Prompt para un componente: estados vacío, cargando, error y éxito, y sus pruebas
- Prompt para un formulario: validación en cliente y servidor, mensajes accesibles y envío idempotente
- Prompt para consumir la API: tipos generados, caché, reintentos y errores con los lineamientos de referencia
- Prompt para la accesibilidad y el rendimiento: teclado, lector de pantalla, Core Web Vitals y presupuesto de peso
- Revisar lo generado: las pruebas, la auditoría y la lista de criterios

**Laboratorios**

- El mismo listado de pedidos con un prompt corto y con uno completo: corta la API, vacía la lista y navega solo con el teclado
- Arma el prompt por piezas: activa cada criterio y mira el código, las pruebas y la nota de Lighthouse que resultan

**Prácticas**

- Pide a un asistente el formulario de pago con el prompt del capítulo y audítalo con Lighthouse y el teclado. Qué observar: qué criterios cumplió solo y cuáles tuviste que volver a pedir

**Lo que te llevas:** Un componente no está terminado hasta que maneja sus cuatro estados, se usa con teclado y tiene pruebas.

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

---

# Componentes: props, composición y ciclo de vida

*Una pantalla de una aplicación no se escribe de una pieza: se arma con piezas que reciben datos, se combinan y se vuelven a dibujar cuando algo cambia. Este capítulo parte la pantalla del panel de pedidos de Tienda Ejemplo en componentes: la lista, la fila, el filtro y el detalle. Muestra cómo bajan los datos por props, cómo suben los avisos por eventos, cómo un componente deja huecos para que otro los llene, qué pasa cuando se monta, se actualiza y se desmonta, y por qué cada fila de una lista necesita una clave que diga quién es.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/02-componentes.html.

## Qué es un componente y cómo partir una pantalla en componentes

La versión cero del panel, la del capítulo 1, cabe en un solo archivo: un título, una lista de cinco pedidos y un contador. El equipo de atención de Tienda Ejemplo necesita más. Quiere ver los pedidos recientes, filtrarlos por estado, elegir uno y ver su detalle: el cliente, las líneas y el total. Olga Montoya podría escribir todo eso en `App.jsx`, y funcionaría. Pero ese archivo crecería con cada capítulo hasta tener cientos de líneas en las que todo toca todo. Antes de escribir, Olga dibuja la pantalla en un papel y empieza a encerrar partes en recuadros.

> **Imagínalo así.** Piensa en una cocina de muebles modulares. Nadie la fabrica como un bloque: se arma con módulos (un bajo mesada, una alacena, un cajonero) que se hacen una vez y se repiten. Cada módulo tiene medidas estándar y unos pocos puntos de contacto con los demás: dónde se atornilla, por dónde pasa el caño. Puedes cambiar el color de las puertas sin tocar el resto, y si necesitas cuatro cajoneros, no diseñas cuatro: fabricas el mismo cuatro veces. Una pantalla hecha de componentes funciona igual. Los módulos son los componentes; las medidas estándar, sus props; y el plano que dice qué va dentro de qué, el árbol de componentes.

Un **componente** (*component*) es una pieza de interfaz con nombre propio, que recibe datos y devuelve lo que debe verse. En React, un componente es una función de JavaScript que empieza con mayúscula y devuelve JSX:

```
export default function FilaPedido({ pedido, seleccionado = false, onSeleccionar }) {
  return (
    <li className={seleccionado ? "fila fila-elegida" : "fila"}>
      <button type="button" aria-pressed={seleccionado} onClick={() => onSeleccionar(pedido.pedidoId)}>
        <b>{pedido.pedidoId}</b>
        <span>{formatearFecha(pedido.creadoEn)}</span>
        <span className={`estado estado-${pedido.estado}`}>{pedido.estado}</span>
        <span className="total">{formatearDinero(pedido.total)}</span>
      </button>
    </li>
  );
}
```

Una vez escrito, se usa como si fuera una etiqueta nueva de HTML: `<FilaPedido pedido={p} onSeleccionar={elegir} />`. La mayúscula no es un capricho: así distingue JSX un componente propio (`<FilaPedido>`) de una etiqueta del navegador (`<li>`). La idea de describir la interfaz como una función de los datos, `UI = f(estado)`, y su historia están en [Aplicaciones web, capítulo 12](https://aaramirez.github.io/aplicaciones-web/12-react.html); aquí se usa para construir.

¿Dónde se trazan los recuadros? La guía oficial de React, «Pensar en React», propone empezar por la maqueta y tres criterios que Olga aplica uno por uno:

- **Una responsabilidad por componente.** Si para describir lo que hace una pieza necesitas un «y», probablemente son dos. El filtro elige un estado; la lista muestra pedidos; el detalle muestra un pedido. Son tres.
- **Lo que se repite, una vez.** Las filas de la lista son todas iguales salvo por sus datos: una sola `FilaPedido`, usada tantas veces como pedidos haya.
- **Lo que cambia junto, junto.** El título del detalle, sus líneas y su total cambian a la vez cuando eliges otro pedido: van en el mismo componente, `DetallePedido`.

*Diagrama: **La pantalla del panel partida en componentes.** Toda la pantalla es `App`, con el título y el botón «Ocultar el panel». Adentro, `PanelPedidos` reúne dos tarjetas. La de la izquierda es una `Tarjeta` con el título «Pedidos»: arriba a la derecha lleva `FiltroEstado`, y adentro, `ListaPedidos`, que repite `FilaPedido` una vez por pedido (59530, 59521, 59540 y 59538). La de la derecha es `DetallePedido`, con el pedido 59521: cliente 1042, sus dos líneas y el total de 173,70 USD. A la derecha, el árbol que resulta, con seis componentes distintos.* ([ver el diagrama](https://aaramirez.github.io/frontend/02-componentes.html#02-diagrama-1))

Partir así tiene un costo: más archivos, y datos que hay que pasar de una pieza a otra. A cambio, cada pieza se entiende sola, se prueba sola y se reutiliza. Los capítulos siguientes del curso usan estos mismos componentes, que viven en `cap02_componentes/src/componentes/`: el 3 los mide con el visualizador de renders, el 5 les conecta la API de verdad y el 11 les escribe más pruebas. No hay una partición única correcta: el laboratorio te deja probar la tuya.

> **Laboratorio interactivo: Parte una pantalla del panel en componentes arrastrando recuadros, y mira el árbol que resulta**
>
> Dibuja recuadros sobre la maqueta del panel para decidir qué es un componente. El laboratorio reconoce las piezas conocidas (una fila, la lista, el filtro, el detalle), rechaza los recuadros que cortan una pieza por la mitad o se cruzan con otro, y dibuja el árbol que resulta. Compara tu partición con la de Olga.
>
> Arrastra sobre la pantalla para dibujar un recuadro alrededor de cada pieza que quieras convertir en componente. Un recuadro puede ir dentro de otro, pero no puede cortar una pieza por la mitad. El número de cada recuadro es el mismo que tiene en el árbol.
>
> Se usa en la página: https://aaramirez.github.io/frontend/02-componentes.html#02-lab-1

## Props: datos que bajan por el árbol

Un componente recibe sus datos en un solo objeto, las **props** (de *properties*, propiedades). Cuando escribes `<FilaPedido pedido={p} seleccionado={true} />`, React llama a la función `FilaPedido` con el objeto `{ pedido: p, seleccionado: true }`. Por eso las funciones de componente suelen desarmar ese objeto en la propia firma, como en el código de arriba: `function FilaPedido({ pedido, seleccionado = false, onSeleccionar })`. El `= false` es un parámetro por defecto de JavaScript, y es la forma de dar valores por defecto a una prop; el viejo `FilaPedido.defaultProps` dejó de funcionar en los componentes de función con React 19.

Las props tienen una regla que no se negocia: **son de solo lectura**. Un componente nunca modifica sus props, igual que una función bien escrita no modifica sus argumentos. `FilaPedido` no puede decidir que ahora el pedido está cancelado escribiendo `pedido.estado = "cancelado"`. Si algo tiene que cambiar, cambia en el componente que es dueño del dato, y la prop nueva baja otra vez. Gracias a esa regla, un componente con las mismas props dibuja siempre lo mismo: es predecible, y por eso se puede probar sin levantar toda la aplicación.

Las props pueden ser cualquier valor de JavaScript: textos, números, objetos como el `pedido`, arreglos como la lista de pedidos, otros elementos de JSX y funciones. Así es `ListaPedidos`, que recibe los pedidos y le pasa a cada fila lo suyo:

```
export default function ListaPedidos({ pedidos, seleccionadoId = null, onSeleccionar }) {
  if (pedidos.length === 0) {
    return <p className="vacio">No hay pedidos con este filtro.</p>;
  }
  return (
    <ul className="lista" aria-label="Pedidos">
      {pedidos.map((pedido) => (
        <FilaPedido key={pedido.pedidoId} pedido={pedido}
          seleccionado={pedido.pedidoId === seleccionadoId} onSeleccionar={onSeleccionar} />
      ))}
    </ul>
  );
}
```

Dos detalles de ese código se repiten en todo el curso. `ListaPedidos` decide qué mostrar cuando no hay datos, en lugar de dejar una lista vacía en blanco: el estado vacío es parte del componente, y el capítulo 5 le suma los estados de carga y de error. Y no sabe de dónde vienen los pedidos: los recibe ya filtrados. Que la lista no sepa nada de la API ni del filtro es justamente lo que permite reutilizarla.

## Eventos: avisos que suben

Si las props solo bajan, ¿cómo le dice la fila al resto del panel que la persona hizo clic en ella? Con una función que bajó como prop. `PanelPedidos` le pasa a la lista `onSeleccionar`, la lista se la pasa a cada fila, y la fila la llama con el número del pedido cuando alguien hace clic. El dato baja como prop; el aviso sube como una llamada a esa función. Esa llamada es un **evento** (*event*) del componente, y por costumbre su prop empieza con `on`: `onSeleccionar`, `onCambiar`, igual que los eventos del navegador (`onClick`, `onChange`).

`FiltroEstado` muestra la idea en su forma más pura: no guarda nada. Recibe el valor actual y avisa cuando la persona elige otro:

```
export default function FiltroEstado({ valor, onCambiar, estados = ESTADOS_PEDIDO }) {
  return (
    <label className="filtro">
      Estado{" "}
      <select value={valor} onChange={(e) => onCambiar(e.target.value)}>
        <option value="">Todos</option>
        {estados.map((estado) => <option key={estado} value={estado}>{estado}</option>)}
      </select>
    </label>
  );
}
```

¿Quién guarda entonces el filtro y el pedido elegido? El componente que los necesita a los dos: `PanelPedidos`. Es el único con **estado** (*state*), la memoria propia de un componente, que se crea con `useState`. Con el estado calcula qué pedidos se ven y cuál va al detalle, y pasa a sus hijos los datos y las funciones que lo cambian:

```
export default function PanelPedidos({ pedidos }) {
  const [estado, setEstado] = useState("");
  const [seleccionadoId, setSeleccionadoId] = useState(null);
  const visibles = estado ? pedidos.filter((p) => p.estado === estado) : pedidos;
  const seleccionado = pedidos.find((p) => p.pedidoId === seleccionadoId) ?? null;
  return (
    <div className="panel-pedidos">
      <Tarjeta titulo="Pedidos" acciones={<FiltroEstado valor={estado} onCambiar={setEstado} />}>
        <ListaPedidos pedidos={visibles} seleccionadoId={seleccionadoId} onSeleccionar={setSeleccionadoId} />
      </Tarjeta>
      <DetallePedido pedido={seleccionado} />
    </div>
  );
}
```

*Diagrama: **Datos hacia abajo, eventos hacia arriba.** Arriba, `PanelPedidos` con su estado: `estado = "pagado"` y `seleccionadoId = 59521`. Las flechas azules son props que bajan: `valor` y `onCambiar` a `FiltroEstado`; `pedidos`, `seleccionadoId` y `onSeleccionar` a `ListaPedidos`; `pedido` a `DetallePedido`; y de la lista a cada `FilaPedido`, su `pedido`, si está `seleccionado` y `onSeleccionar`. Las flechas naranjas son eventos que suben: `onCambiar("pagado")` desde el filtro y `onSeleccionar(59521)` desde una fila. Las dos llegan a `PanelPedidos`, que cambia su estado y vuelve a pasar props nuevas hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/frontend/02-componentes.html#02-diagrama-2))

Ese ciclo es el **flujo de datos en un solo sentido** (*one-way data flow*): el dato tiene un solo dueño, baja por props y cambia solo cuando el dueño recibe un aviso. Fíjate en lo que no pasa: el filtro no le habla a la lista ni la lista al detalle. Hablan con su padre, que decide. Cuando algo se ve mal en la pantalla, eso acota la búsqueda: el dato viene de un solo lugar. Mover el estado al antepasado común de quienes lo usan se llama **subir el estado** (*lifting state up*); cuándo deja de alcanzar, porque el antepasado común queda muy arriba, es el tema del capítulo 4.

## Composición: `children` y espacios para contenido (*slots*)

El panel tiene dos recuadros con la misma forma: un borde, un título arriba a la izquierda, algo arriba a la derecha y contenido abajo. En la tarjeta «Pedidos», arriba a la derecha va el filtro y abajo la lista; en la del detalle, una insignia con el estado y abajo la tabla de líneas. Olga podría hacer dos componentes casi iguales, o uno con una prop para cada caso posible (`mostrarFiltro`, `mostrarInsignia`…) que crecería con cada pantalla nueva. Hace otra cosa: un componente `Tarjeta` que no sabe qué lleva adentro.

```
export default function Tarjeta({ titulo, acciones = null, children }) {
  return (
    <section className="tarjeta" aria-label={titulo}>
      <header className="tarjeta-cabecera">
        <h2>{titulo}</h2>
        {acciones && <div className="tarjeta-acciones">{acciones}</div>}
      </header>
      {children}
    </section>
  );
}
```

`children` es una prop especial: React pone en ella lo que escribas entre la etiqueta de apertura y la de cierre. En `<Tarjeta titulo="Pedidos"><ListaPedidos … /></Tarjeta>`, la lista llega como `children`. Y `acciones` es una prop común que recibe un elemento de JSX: un segundo hueco, con nombre. A esos huecos con nombre se les llama **espacios para contenido** (*slots*), por la etiqueta `<slot>` de los Web Components, y Vue y Angular los tienen como parte de su sintaxis (el capítulo 7 los compara). La técnica entera se llama **composición** (*composition*): armar componentes grandes metiendo unos dentro de otros, en lugar de crear variantes de cada uno.

*Diagrama: **Composición con `children` y un espacio con nombre.** A la izquierda, `Tarjeta` como un molde con tres huecos punteados: `{titulo}` arriba a la izquierda, `{acciones}` arriba a la derecha y `{children}` adentro. A la derecha, el mismo molde usado dos veces: la tarjeta «Pedidos», con `<FiltroEstado />` en acciones y `<ListaPedidos />` como contenido, y la tarjeta «Pedido 59521», con la insignia «entregado» en acciones y la tabla de líneas como contenido. Abajo, la regla: `Tarjeta` no sabe qué lleva adentro, solo dónde va cada cosa.* ([ver el diagrama](https://aaramirez.github.io/frontend/02-componentes.html#02-diagrama-3))

La composición resuelve también un problema que aparece pronto: pasar una prop por tres niveles de componentes que no la usan, solo para que llegue al de abajo. En `PanelPedidos`, el filtro se arma ahí mismo y se entrega a la tarjeta ya listo; la tarjeta nunca ve `estado` ni `setEstado`. `DetallePedido` hace lo mismo con su propio `children`: lo pone al final del detalle, y así, cuando el capítulo 5 agregue el botón «Cancelar pedido», el detalle no tendrá que saber nada de cancelaciones. Cuando ni la composición alcanza, React tiene el contexto, que el capítulo 3 explica.

## El ciclo de vida: montar, actualizar y desmontar

Un componente no está siempre en pantalla. Cuando `App` muestra el panel, `PanelPedidos` aparece; cuando la persona pulsa «Ocultar el panel», desaparece. Entre una cosa y la otra, se vuelve a dibujar cada vez que cambia el filtro o el pedido elegido. Esas tres fases son su **ciclo de vida** (*lifecycle*).

**Montar** (*mount*) es la primera vez. React llama a la función del componente, recibe el JSX que debe verse y crea los nodos del DOM correspondientes. Llamar a la función se llama **renderizar** (*render*); escribir el resultado en el DOM, **confirmar** (*commit*). Después de confirmar corren los **efectos** (*effects*): el código que sincroniza el componente con algo de afuera, como pedir datos, suscribirse a avisos o poner un temporizador. **Actualizar** (*update*) pasa cada vez que cambian sus props o su estado: React vuelve a llamar a la función, compara el resultado nuevo con el anterior y toca en el DOM solo lo que cambió. Cómo hace esa comparación por dentro, la **reconciliación** (*reconciliation*), está en [Aplicaciones web, capítulo 12](https://aaramirez.github.io/aplicaciones-web/12-react.html). **Desmontar** (*unmount*) es la salida: React corre la **limpieza** (*cleanup*) de cada efecto (cancelar la suscripción, borrar el temporizador) y quita los nodos del DOM.

*Diagrama: **El ciclo de vida de un componente.** Tres fases de izquierda a derecha. Montar, en verde: React llama a la función, crea los nodos del DOM y corren los efectos. Actualizar, en azul, cero o más veces: cambian props o estado, React vuelve a llamar y compara, toca solo lo que cambió y, si cambiaron las dependencias de un efecto, lo limpia y lo repite. Desmontar, en naranja: corre la limpieza de cada efecto y React quita los nodos. Abajo, las líneas que escribe en la consola el componente `RegistroCiclo` del proyecto, incluido el montar, desmontar y volver a montar del modo estricto, y el «actualizar» cuando llegan los 20 pedidos.* ([ver el diagrama](https://aaramirez.github.io/frontend/02-componentes.html#02-diagrama-4))

En los componentes de clase, la forma vieja de escribir React, cada fase tenía su método: `componentDidMount`, `componentDidUpdate` y `componentWillUnmount`. Con los componentes de función y los *hooks* (2019), las tres se expresan con un solo `useEffect`: el cuerpo corre después de montar y de cada actualización en la que cambien sus dependencias, y la función que devuelve es la limpieza. El componente `RegistroCiclo` del proyecto no dibuja nada; solo anota las fases en la consola:

```
export default function RegistroCiclo({ nombre, valor }) {
  useEffect(() => {
    console.log(`montar ${nombre}`);
    return () => console.log(`desmontar ${nombre}`);
  }, [nombre]);
  useEffect(() => {
    console.log(`actualizar ${nombre}: ${valor}`);
  }, [nombre, valor]);
  return null;
}
```

Cómo se eligen las dependencias de un efecto, y por qué muchos efectos sobran, es el corazón del capítulo 3. Aquí importa otra distinción, que el laboratorio muestra: **volver a renderizar no es lo mismo que cambiar el DOM**. Cuando eliges un pedido, `PanelPedidos` cambia su estado y, por defecto, React vuelve a llamar a la función de cada componente que cuelga de él: el filtro, la lista, cada fila y el detalle. Pero después de comparar, el DOM real cambia solo en tres lugares: la fila que deja de estar elegida, la que pasa a estarlo y el detalle. Renderizar es barato; tocar el DOM es lo caro, y React lo hace lo menos posible.

> **Laboratorio interactivo: Un árbol de componentes que se vuelve a dibujar: cambia una prop y mira qué ramas se iluminan**
>
> El árbol del panel con sus contadores de render. Elige un pedido, cambia el filtro o haz que `App` vuelva a pedir los datos, y mira qué componentes se vuelven a dibujar, cuáles se montan y cuáles se desmontan, y en cuántos lugares cambió de verdad el DOM. Después envuelve `FilaPedido` en `memo` y compara. El React del laboratorio es una simulación que sigue sus reglas.
>
> Se usa en la página: https://aaramirez.github.io/frontend/02-componentes.html#02-lab-2

La casilla de `memo` adelanta una herramienta del capítulo 3: `memo` envuelve un componente para que React se lo salte si sus props no cambiaron. Con él, elegir otro pedido vuelve a dibujar solo dos filas en lugar de cuatro. Pero si `App` vuelve a pedir los datos, llegan objetos nuevos aunque digan lo mismo, las props cambian de identidad y `memo` no ahorra nada. Por eso no se envuelve todo en `memo` por las dudas: primero se mide.

### Práctica (en el navegador): Mira el ciclo de vida y los cambios del DOM con las DevTools

Vas a abrir el panel de este capítulo, ver en la consola las fases de `RegistroCiclo` y ver en la pestaña Elementos qué nodos del DOM cambian de verdad con cada clic. Necesitas el proyecto instalado (capítulo 1). En una terminal, desde la carpeta `panel-ejemplo`, levanta la API con `npm run api`, y en otra:

```
npx vite cap02_componentes --config vite.config.js
```

1. Abre `http://localhost:5173` con las DevTools en la pestaña **Consola** y recarga. Lee las líneas que empiezan con «montar», «actualizar» y «desmontar».
2. Pasa a la pestaña **Elementos** (*Elements*) y despliega el `<ul aria-label="Pedidos">` y la sección del detalle, para verlos a la vez.
3. Haz clic en la fila del 59521 y después en la del 59530. Mira qué nodos destella el panel Elementos.
4. Elige «pagado» en el filtro y mira qué pasa con los `<li>`.
5. Vuelve a la Consola y pulsa «Ocultar el panel». Después detén los servidores con Ctrl+C.

**Qué observar:** al cargar, la consola muestra `montar PanelPedidos`, `actualizar PanelPedidos: 0 pedidos`, `desmontar PanelPedidos` y otra vez `montar` y `actualizar … 0 pedidos`: es el modo estricto de React, que en desarrollo monta, desmonta y vuelve a montar cada componente para que se note un efecto sin limpieza. Cuando llegan los datos aparece `actualizar PanelPedidos: 20 pedidos`. Al elegir un pedido, Elementos destella solo los atributos `aria-pressed` y `class` de dos filas y el contenido del detalle: las demás filas se renderizaron, pero su DOM no cambió. Con el filtro «pagado» se quitan los `<li>` que no corresponden y quedan seis pedidos: 59530, 59538, 59531, 59532, 59528 y 59523. Al ocultar el panel, la consola dice `desmontar PanelPedidos`.

## Listas y claves. La reconciliación por dentro está en Aplicaciones web

Una lista de componentes se arma con `map` sobre un arreglo, como en `ListaPedidos`. Cada elemento de la lista lleva una prop especial, `key`, la **clave** (*key*): `<FilaPedido key={pedido.pedidoId} … />`. Si la olvidas, React lo advierte en la consola. La clave no llega al componente como prop; es para React. Le dice quién es cada elemento, para que entre un render y el siguiente pueda reconocerlo aunque haya cambiado de lugar: si la lista se reordena, se agregan pedidos o el filtro saca algunos, React mueve el elemento con su estado y su DOM en lugar de destruirlo y crearlo otra vez. Cómo usa las claves la reconciliación por dentro está en [Aplicaciones web, capítulo 12](https://aaramirez.github.io/aplicaciones-web/12-react.html).

La tentación es usar el índice del arreglo, `key={i}`, porque siempre está a mano. Funciona mientras la lista nunca cambie de orden ni de largo. En cuanto cambia, la clave ya no dice quién es cada elemento, sino dónde está, y React reutiliza el elemento de una posición para otro pedido. Lo que el elemento guardaba por su cuenta, como el texto escrito en un campo, se queda en el lugar equivocado.

*Diagrama: **Por qué importan las claves.** La persona escribe la nota «llamar a Renata» en la fila del pedido 59521, que está en la posición 1, y después sale el 59530 de la lista. A la izquierda, con `key` igual al índice: React ve que siguen las claves 0 y 1 y que se fue la 2; reutiliza el elemento con `key=1`, con su campo y su texto, para el 59540, y la nota queda en el pedido equivocado. A la derecha, con `key` igual a `pedidoId`: React ve que se fue la clave 59530 y mueve los otros con su estado; la nota sigue en el 59521. Abajo, la regla: la clave dice quién es cada elemento, no dónde está.* ([ver el diagrama](https://aaramirez.github.io/frontend/02-componentes.html#02-diagrama-5))

La regla práctica: la clave es el identificador estable del dato, el que viene de la base o de la API (`pedidoId`, en el panel). Sirve el índice solo en listas que nunca cambian, y nunca sirve un valor aleatorio como `Math.random()`, porque cambia en cada render y obliga a React a destruir y recrear todo. El proyecto trae las dos versiones como pruebas, para que veas la falla de verdad.

### Práctica (en la terminal): Corre las pruebas de los componentes y la que falla a propósito

Vas a correr las pruebas de Vitest y Testing Library de este capítulo y después la prueba roja, que demuestra el error de usar el índice como clave. Necesitas el proyecto instalado (capítulo 1); no hace falta la API, porque las pruebas usan cuatro pedidos de prueba. Desde la carpeta `panel-ejemplo`:

```
npx vitest run cap02_componentes
npx vitest run --config cap02_componentes/vitest.rojo.config.js
```

1. En la primera salida, cuenta los archivos de prueba y las pruebas.
2. Abre `cap02_componentes/src/componentes/componentes.test.jsx` y busca cómo se prueba que `FilaPedido` avisa hacia arriba.
3. En la segunda salida, lee el mensaje de la falla y compáralo con el comentario de `cap02_componentes/src/claves/rojo_claves.test.jsx`.

**Qué observar:** la primera corrida pasa completa: 3 archivos y 14 pruebas. La prueba de `FilaPedido` le pasa una función falsa (`vi.fn()`) como `onSeleccionar`, hace clic con `userEvent` y comprueba que se llamó con 59521: el componente se prueba solo, con props, sin el resto del panel. La segunda corrida falla con `expect(element).toHaveValue(llamar a Renata)` y `Received:` vacío: después de quitar el 59530, el campo del 59521 quedó vacío porque su texto se fue al elemento que ahora muestra el 59540. La prueba hermana, `claves.test.jsx`, hace lo mismo con `key={pedido.pedidoId}` y pasa. `npm test` no corre la roja: el `vite.config.js` del proyecto excluye los archivos `rojo_*`.

## Props tipadas: el detalle está en TypeScript

Una prop mal pasada falla en silencio. Si alguien escribe `<FilaPedido pedido={59521} />`, con el número en lugar del objeto, el editor no dice nada y el error aparece recién al abrir el panel, como `Cannot read properties of undefined`. En una aplicación grande, saber qué props espera cada componente, y de qué forma, se vuelve indispensable.

Durante años, React ofreció **PropTypes**, una verificación de las props en tiempo de ejecución que avisaba en la consola. Se marcó como obsoleta en abril de 2017 (React 15.5) y React 19 dejó de verificarla: si un componente la declara, se ignora en silencio. La recomendación oficial es **TypeScript**, que comprueba los tipos de las props antes de ejecutar nada, en el editor y en la integración continua. Cómo se tipan las props, el estado, los eventos y los *hooks* de React está en [TypeScript, capítulo 10](https://aaramirez.github.io/typescript/10-frontend.html).

El código de este curso está en JavaScript, para no mezclar dos temas, pero cada componente documenta sus props con **JSDoc** (*JSDoc*, comentarios con un formato que entienden los editores):

```
/**
 * @param {object} props
 * @param {{pedidoId: number, creadoEn: string, estado: string, total: {monto: string, moneda: string}}} props.pedido
 * @param {boolean} [props.seleccionado]          si es el pedido que se ve en el detalle
 * @param {(pedidoId: number) => void} props.onSeleccionar   se llama con el número del pedido
 */
```

Con eso, un editor como Visual Studio Code muestra qué props espera `FilaPedido` al escribir `<FilaPedido`, y cuáles son opcionales (las que van entre corchetes). No es una verificación estricta, pero es un contrato escrito al lado del código, y el paso natural hacia TypeScript cuando el proyecto lo pida.

> **En la práctica.** **Una biblioteca de componentes compartida.** En una empresa con varias aplicaciones, los componentes genéricos como `Tarjeta`, los botones o las tablas suelen salir de cada proyecto y pasar a una **biblioteca de componentes** (*component library*) común, a veces dentro de un monorepo como el del capítulo 1. Para desarrollarlos aislados se usa una herramienta como Storybook, que muestra cada componente con distintas props, una «historia» por caso: la fila elegida, la lista vacía, el detalle sin pedido. Hay también bibliotecas públicas listas para usar, como Material UI, Chakra UI o Radix y shadcn/ui, que traen componentes accesibles y se adaptan con estilos propios. Los componentes de dominio, como `FilaPedido` o `DetallePedido`, se quedan en la aplicación: saben de pedidos y no tienen sentido en otro lado. Son ejemplos públicos; la regla es la de este capítulo: componentes pequeños, con props claras y sin saber de dónde vienen sus datos.

## Lo que te llevas

**Datos hacia abajo, eventos hacia arriba.** Una pantalla se parte en componentes con tres criterios: una responsabilidad cada uno, lo que se repite una sola vez y lo que cambia junto en el mismo lugar. En el panel de Tienda Ejemplo eso da `PanelPedidos`, `Tarjeta`, `FiltroEstado`, `ListaPedidos`, `FilaPedido` y `DetallePedido`. Las props bajan y son de solo lectura; los avisos suben como llamadas a funciones que también bajaron como props; el estado vive en un solo dueño, `PanelPedidos`, que decide. Con `children` y espacios con nombre, un componente como `Tarjeta` deja huecos que otros llenan, sin saber qué llevan. Cada componente se monta, se actualiza y se desmonta, y volver a renderizar no es lo mismo que tocar el DOM. Las listas necesitan claves que digan quién es cada elemento, no dónde está. En el capítulo siguiente, React a fondo: qué provoca cada render, `useEffect` sin efectos de más, `useMemo`, el contexto y los *hooks* propios.

## Pruébate

### Pruébate

- **¿Qué tres criterios usa Olga para decidir dónde termina un componente?**
  Respuesta: Una responsabilidad por componente; lo que se repite se escribe una vez (una sola `FilaPedido`); y lo que cambia junto va junto (el título, las líneas y el total del detalle).
- **¿Por qué `FilaPedido` no puede hacer `pedido.estado = "cancelado"`?**
  Respuesta: Porque las props son de solo lectura. El dato tiene un dueño; si debe cambiar, cambia en el dueño y la prop nueva baja otra vez.
- **¿Cómo se entera `PanelPedidos` de que la persona eligió un pedido?**
  Respuesta: Le pasó a la lista una función como prop (`onSeleccionar`), la lista se la pasó a cada fila y la fila la llama con el número del pedido al hacer clic. El aviso sube por la función que bajó.
- **¿Qué recibe un componente en `children`?**
  Respuesta: Lo que se escribe entre su etiqueta de apertura y la de cierre. `Tarjeta` lo pone en su cuerpo sin saber qué es.
- **Si al elegir un pedido React vuelve a renderizar todas las filas, ¿cambia el DOM de todas?**
  Respuesta: No. React compara el resultado nuevo con el anterior y toca en el DOM solo lo que cambió: la fila que dejó de estar elegida, la que pasó a estarlo y el detalle.
- **¿Por qué `key={i}` falla cuando el filtro saca un pedido de la lista?**
  Respuesta: Porque la clave pasa a decir la posición y no la identidad: React reutiliza el elemento de cada posición para otro pedido, con lo que ese elemento guardaba (por ejemplo, el texto de un campo).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué anuncia un lector de pantalla cuando un botón tiene `aria-pressed`, y por qué la fila elegida lo usa además del color de fondo?
   Pista: busca «aria-pressed toggle button MDN».
2. ¿Qué es un componente de orden superior (*higher-order component*) y por qué los *hooks* lo reemplazaron casi por completo?
   Pista: busca «higher-order components React hooks».
3. ¿Qué son las *render props* y qué problema resolvían antes de los *hooks*?
   Pista: busca «render props pattern React».
4. ¿Qué son los fragmentos (`<>…</>`) y por qué un componente no puede devolver dos elementos sueltos sin ellos?
   Pista: busca «React Fragment».
5. ¿Qué son los *portales* de React y cuándo hace falta dibujar un componente fuera de su padre en el DOM?
   Pista: busca «createPortal modal».

## Para saber más

### Para saber más

- [Pensar en React](https://es.react.dev/learn/thinking-in-react) · la guía oficial para partir una maqueta en componentes y decidir dónde vive el estado
- [Pasar props a un componente](https://es.react.dev/learn/passing-props-to-a-component) · las props, los valores por defecto y children, en la documentación oficial
- [Renderizado de listas](https://es.react.dev/learn/rendering-lists) · map, las claves y por qué no conviene usar el índice
- [Compartir estado entre componentes](https://es.react.dev/learn/sharing-state-between-components) · subir el estado al antepasado común
- [Ciclo de vida de los efectos reactivos](https://es.react.dev/learn/lifecycle-of-reactive-effects) · cómo se sincroniza y se limpia un efecto al montar, actualizar y desmontar
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) · la biblioteca que usan las pruebas de los componentes del panel, en inglés

---

# React a fondo: hooks, efectos y contexto

*Olga Montoya ya partió el panel de pedidos en componentes. Ahora el panel tiene que reaccionar: filtrar mientras alguien de atención escribe, abrir el detalle del pedido 59521 de Renata, recordar el tema elegido. Para eso React ofrece los hooks, y con ellos llegan las preguntas que todo el que empieza se hace: por qué el estado no cambia en la línea siguiente, por qué un componente se dibujó cuatro veces, por qué un efecto pide la lista sin parar. Este capítulo responde cada una con el panel delante, un contador de renders y un mini React propio en los laboratorios, y termina con lo nuevo: Suspense, las transiciones, el compilador de React y los frameworks que se arman encima.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/03-react-a-fondo.html.

## `useState` y por qué el estado no cambia al instante

En el [capítulo 2](https://aaramirez.github.io/frontend/02-componentes.html), Olga Montoya armó el panel de pedidos de Tienda Ejemplo como un árbol de componentes que reciben props. Un árbol así dibuja siempre lo mismo. El panel real tiene que cambiar: el equipo de atención escribe en el buscador, elige un estado, abre un pedido. Cada uno de esos datos que cambian con el tiempo y que la pantalla tiene que reflejar es **estado** (*state*), y en React se guarda con un **hook** (*hook*, gancho), una función que empieza con `use` y que le da a un componente algo que una función común no tiene: memoria entre una llamada y la siguiente. La idea de los hooks, de 2019, y por qué reemplazaron a las clases se cuenta en [Aplicaciones web, cap. 12](https://aaramirez.github.io/aplicaciones-web/12-react.html); aquí se usan a fondo.

El más básico es `useState`. Devuelve un par: el valor actual y una función para pedir uno nuevo.

```
const [cantidad, setCantidad] = useState(0);
```

La palabra importante es *pedir*. `setCantidad(1)` no cambia `cantidad`: le dice a React «en el próximo render, `cantidad` vale 1». Y ese próximo render no ocurre en la línea siguiente, sino después de que termina el manejador del evento.

> **Imagínalo así.** Una foto de una pizarra. Cuando el componente se dibuja, React le entrega una foto del estado tomada en ese instante. Puedes escribir en la pizarra («que la cantidad sea 1») todas las veces que quieras, pero la foto que tienes en la mano no cambia. Solo en el render siguiente recibes una foto nueva, con lo que quedó escrito.

La documentación de React llama a esto *el estado como una foto* (*state as a snapshot*). Se ve en `cap03_react_a_fondo/src/errores/SumarTres.jsx`, un botón que intenta sumar tres Parlantes modelo D de una vez:

```
function sumarMal() {
  setCantidad(cantidad + 1); // 0 + 1
  setCantidad(cantidad + 1); // 0 + 1 otra vez: en esta foto, cantidad sigue siendo 0
  setCantidad(cantidad + 1); // 0 + 1
}
function sumarBien() {
  setCantidad((c) => c + 1); // función actualizadora: recibe el valor pendiente
  setCantidad((c) => c + 1);
  setCantidad((c) => c + 1);
}
```

`sumarMal` deja la cantidad en 1, no en 3: las tres llamadas leen la misma foto, donde `cantidad` es 0, y las tres piden «reemplázalo por 1». `sumarBien` le pasa a `setCantidad` una **función actualizadora** (*updater function*), que React pone en una cola y aplica en orden sobre el valor pendiente: 0 → 1 → 2 → 3. La regla práctica: si el nuevo valor depende del anterior, usa la función.

*Diagrama: **El estado es una foto.** A la izquierda, el render 1 con la foto `cantidad = 0`. Arriba, las tres llamadas con `cantidad + 1` leen esa misma foto: la cola de React recibe tres veces «reemplazar por 1» y el render 2 muestra 1, en naranja. Abajo, con `c => c + 1`, la cola recibe tres funciones que React aplica en cadena (0 → 1, 1 → 2, 2 → 3) y el render 2 muestra 3, en verde. Al centro, la nota que explica por qué hay un solo render 2: las tres llamadas son del mismo evento y React las agrupa.* ([ver el diagrama](https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-diagrama-2))

Hay un segundo detalle en la figura: tres llamadas a `setCantidad` producen **un solo** render nuevo, no tres. React agrupa las actualizaciones que ocurren en el mismo evento; a eso se le llama **agrupamiento** (*batching*). Desde React 18 (marzo de 2022) el agrupamiento es automático también dentro de promesas, temporizadores y respuestas de `fetch`, no solo en los manejadores de eventos. Por eso, cuando la lista de pedidos llega de la API y el hook hace `setPedidos(data)` y luego `setCargando(false)`, el panel se dibuja una sola vez.

Dos reglas más completan `useState`:

- **El estado se reemplaza, no se modifica.** Si el estado es un arreglo o un objeto, se crea uno nuevo (`[...lineas, nueva]`, `{ ...pedido, estado: "cancelado" }`). React compara el valor viejo con el nuevo con `Object.is`: si le pasas el mismo arreglo después de hacerle `push`, para React no cambió nada y no vuelve a dibujar. El [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html) tiene una prueba roja que lo muestra.
- **El valor inicial se usa una sola vez.** `useState(valorInicial)` solo mira su argumento en el primer render. Si calcularlo cuesta (leer `localStorage`, por ejemplo), se pasa una función: `useState(() => leerGuardado())`, el **inicializador perezoso** (*lazy initializer*), que React llama solo al montar. El hook `useLocalStorage` del proyecto lo hace así.

Por último, las **reglas de los hooks** (*Rules of Hooks*): se llaman siempre en el nivel superior del componente o de otro hook, nunca dentro de un `if`, un bucle o una función anidada. La razón es mecánica: React no sabe los nombres de tus variables, sabe que el primer `useState` de este componente es el primero, el segundo es el segundo, y así. Si un `if` salta uno, todos los que siguen reciben el estado equivocado. El paquete `eslint-plugin-react-hooks` revisa esta regla mientras escribes.

## Qué provoca un nuevo render

**Renderizar** (*render*), en React, no significa pintar la pantalla. Significa que React llama a la función de tu componente para obtener el JSX nuevo. Que eso termine cambiando algo en la pantalla es un paso aparte. El ciclo completo tiene cuatro fases:

1. **Disparo.** Algo pide un render: el montaje inicial o un cambio de estado.
2. **Render.** React llama a los componentes afectados y obtiene un árbol nuevo. Esta fase debe ser **pura** (*pure*): mismas props y mismo estado, mismo resultado, sin tocar nada de afuera.
3. **Confirmación** (*commit*). React compara el árbol nuevo con el anterior y aplica en el DOM solo las diferencias. Cómo compara, la **reconciliación** (*reconciliation*), se explica por dentro en [Aplicaciones web, cap. 12](https://aaramirez.github.io/aplicaciones-web/12-react.html).
4. **Efectos.** Después de que el navegador pinta, corren los efectos cuyas dependencias cambiaron.

*Diagrama: **El ciclo de un render.** A la izquierda, los tres disparadores: un `set` de estado propio, el padre que se dibujó y un contexto que cambió. Llevan a las cuatro fases en fila: ① render (React llama a la función, sin tocar la pantalla), ② confirmación (aplica en el DOM solo las diferencias), ③ pintado del navegador y ④ efectos, en verde. Una flecha naranja vuelve de los efectos al principio: si un efecto llama a `set`, empieza otro ciclo. Abajo, el caso del panel: elegir el pedido 59521 dibuja Panel y la fila elegida, cambia una clase en el DOM y no corre ningún efecto, porque ninguna dependencia cambió.* ([ver el diagrama](https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-diagrama-1))

¿Qué dispara un render? Solo tres cosas:

- **Su propio estado cambió.** Un `set` con un valor distinto (según `Object.is`) del que había. Si es el mismo, React se salta el render.
- **Su padre se dibujó.** Cuando un componente se dibuja, React vuelve a dibujar **todos** sus hijos, cambien o no sus props. Este es el punto que más sorprende: las props no son las que disparan el render, es el padre.
- **Un contexto que lee cambió.** Lo verás en la sección de contexto.

En el panel, cada tecla en el buscador cambia el estado `texto` de `Panel`, y Panel se dibuja con `Encabezado`, `FiltroEstado`, `Buscador` y `ListaPedidos`, aunque `FiltroEstado` no tenga nada que ver con el texto. ¿Es grave? Casi nunca: dibujar es llamar a una función y comparar árboles pequeños, y la confirmación solo toca el DOM donde algo cambió. El problema aparece con componentes caros (una lista de miles de filas, un gráfico) o que se dibujan muchísimas veces. Para eso están las herramientas de la sección siguiente, y el [capítulo 10](https://aaramirez.github.io/frontend/10-rendimiento.html) enseña a medir antes de optimizar.

Un aviso para cuando mires los números en desarrollo. El modo estricto, `<StrictMode>`, dibuja cada componente **dos veces** y monta los efectos dos veces (montar, limpiar, montar) para delatar código impuro y efectos sin limpieza. Solo pasa en desarrollo. El proyecto del capítulo lo saca a propósito en `main.jsx`, con un comentario, para que el contador de renders muestre números simples; en un proyecto real, déjalo puesto.

## `useEffect`: sincronizar con el mundo exterior, y cuándo no hace falta

Un componente es una función pura que devuelve JSX. Pero el panel tiene que hacer cosas que no son devolver JSX: pedir los pedidos a la API, poner el foco en el buscador al abrirse, guardar el tema en `localStorage`. Esas cosas son **efectos secundarios** (*side effects*), y React tiene un lugar para ellos: `useEffect`, que corre código **después** de la confirmación, cuando la pantalla ya está al día.

> **Imagínalo así.** Un termostato. Tú le dices la temperatura que quieres (el estado) y él se encarga de mantener la casa sincronizada con ese número: prende la calefacción, la apaga, la vuelve a prender. Si cambias el número, ajusta. Y cuando te vas de la casa, la apaga. Un efecto es eso: mantener algo de afuera sincronizado con el estado del componente, y deshacerlo cuando ya no hace falta.

El efecto del panel está dentro del hook `usePedidos` (`src/hooks/usePedidos.js`):

```
useEffect(() => {
  const control = new AbortController();
  setCargando(true);
  pedirPedidos({ estado, signal: control.signal })
    .then((data) => setPedidos(data))
    .catch((e) => { if (e.name !== "AbortError") setError(e.message); })
    .finally(() => { if (!control.signal.aborted) setCargando(false); });
  return () => control.abort(); // limpieza
}, [estado]); // dependencias
```

Tres piezas:

- **El cuerpo** hace el trabajo: pedir `GET /api/v1/pedidos?estado=…` y guardar el resultado.
- **El arreglo de dependencias** (*dependency array*) dice cuándo volver a correrlo: después del primer render y cada vez que `estado` cambie (comparado con `Object.is`). Sin arreglo, corre después de **cada** render. Con `[]`, solo al montar.
- **La función de limpieza** (*cleanup*), la que devuelve el efecto, deshace lo que hizo. React la llama antes de volver a correr el efecto y al desmontar el componente. Aquí cancela la petición vieja con un `AbortController`: si alguien elige «pagado» y enseguida «entregado», la respuesta de «pagado» que llega tarde no pisa a la de «entregado».

Esa última situación tiene nombre: una **condición de carrera** (*race condition*), dos operaciones en vuelo cuyo resultado depende de cuál termina primero. Sin limpieza, el panel puede quedar con el filtro en «entregado» y la lista de «pagado». Los errores con efectos casi siempre son de tres tipos, y el laboratorio los provoca todos:

> **Laboratorio interactivo: Un efecto con dependencias mal puestas: el bucle infinito y cómo arreglarlo**
>
> Elige cómo está escrito el efecto del panel (sin arreglo de dependencias, con un objeto que se crea en cada render, con `[]` o con `[estado]`) y si tiene limpieza. Luego abre el panel, elige «pagado» o elige «pagado» y enseguida «entregado». Mira la línea de tiempo con cada render, cada vez que corre el efecto y cada respuesta, y lo que ve la persona. Corre en un mini React propio del curso, con una red simulada.
>
> El mismo componente `Panel` con cuatro formas de escribir su efecto. Corre en un **mini React escrito para este curso** (no es React) con una red simulada: cada respuesta tarda 900 ms, salvo la de «entregado», que tarda 300 ms. Los totales son los de la API del proyecto: 40 pedidos, 8 pagados y 14 entregados. El bucle se corta a los 25 renders para no colgar tu navegador.
>
> Se usa en la página: https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-lab-2

El bucle infinito tiene dos formas. Sin arreglo, el efecto corre después de cada render; la respuesta llama a `setPedidos` con un arreglo nuevo, eso provoca un render, el render corre el efecto, el efecto pide otra vez. Con `[filtros]`, donde `filtros = { estado }` se crea en cada render, pasa lo mismo de forma más sutil: `Object.is` compara referencias, y un objeto nuevo nunca es igual al anterior. La solución es depender de valores primitivos (`[estado]`) o crear el objeto dentro del efecto. El tercer error, `[]` cuando el efecto usa `estado`, no cuelga nada, pero deja datos viejos: el panel nunca vuelve a pedir. La regla `exhaustive-deps` del linter lo avisa: *React Hook useEffect has a missing dependency: 'estado'*.

### Cuándo no hace falta

El error más común con `useEffect` no es ponerlo mal: es ponerlo donde no va. La guía oficial de React tiene un artículo entero con ese título, *You Might Not Need an Effect*, y su idea cabe en una frase: **los efectos son para sincronizarse con sistemas externos**; si no hay nada externo, no hace falta un efecto.

El caso típico en el panel es el filtro por texto. La versión con efecto copia el resultado a otro estado:

```
const [visibles, setVisibles] = useState(pedidos);      // estado redundante
useEffect(() => {
  setVisibles(filtrarPorTexto(pedidos, texto));        // un segundo render
}, [pedidos, texto]);
```

La versión derivada lo calcula en el mismo render:

```
const visibles = filtrarPorTexto(pedidos, texto);
```

Las dos muestran lo mismo. Pero la primera dibuja **dos veces por tecla**: una con el texto nuevo y la lista vieja, y otra cuando el efecto actualiza `visibles`. Durante un instante, la pantalla muestra una lista que no corresponde al texto. La prueba `estado.test.jsx` lo mide con el `<Profiler>` de React: escribir «reloj» (cinco teclas) cuesta 10 confirmaciones con efecto y 5 derivando.

*Diagrama: **¿Necesitas un efecto?** Un árbol de decisión que empieza con «quiero que algo pase». Si se puede calcular con las props o el estado, se calcula en el render (en verde, el filtro por texto; con `useMemo` si es caro). Si pasa porque la persona hizo algo, va en el manejador del evento (en verde, cancelar el pedido en el `onClick`). Solo si hay que sincronizarse con algo de afuera de React (la red, un temporizador, el DOM) toca `useEffect` con dependencias y limpieza (en azul, `usePedidos`). Si no es ninguna de las tres, en naranja: probablemente no necesitas un efecto. A la derecha, tres efectos que sobran: copiar props a otro estado, reiniciar estado cuando cambia una prop (se hace con `key`) y efectos que disparan efectos.* ([ver el diagrama](https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-diagrama-3))

Pedir datos con un efecto, como `usePedidos`, es correcto y enseña el mecanismo, pero en una aplicación grande se repite la misma lógica (cargando, error, cancelar, caché, reintentar); para eso el [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html) usa TanStack Query.

### Práctica (en la terminal): Las pruebas del capítulo y la prueba que falla a propósito

Vas a bajar el proyecto del curso, instalar sus dependencias una sola vez y correr las pruebas del capítulo: la foto de `useState`, los renders del efecto frente a la versión derivada, el hook `usePedidos` con una API falsa y el panel completo. Necesitas Node 22.18 o más nuevo. Si ya tienes `panel-ejemplo` instalado de un capítulo anterior, empieza por la línea de `npx vitest`.

```
# Windows (PowerShell)
curl.exe -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
tar -xf panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap03_react_a_fondo
npx vitest run --config cap03_react_a_fondo/vitest.rojo.config.js

# macOS y Linux
curl -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
unzip panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap03_react_a_fondo
npx vitest run --config cap03_react_a_fondo/vitest.rojo.config.js
```

1. Lee el resumen de la primera corrida de Vitest.
2. Abre `cap03_react_a_fondo/src/estado.test.jsx` y busca los números 10 y 5.
3. Lee el mensaje de error de la segunda corrida, la prueba roja.

**Qué observar:** la primera corrida termina con `Test Files 3 passed (3)` y `Tests 10 passed (10)`; ninguna necesita la API, porque las pruebas cambian `fetch` por uno falso. Los números 10 y 5 son las confirmaciones al escribir «reloj» con un efecto y derivando. La prueba roja, `rojo_sumar_tres.test.jsx`, espera que tres `setCantidad(cantidad + 1)` dejen la cantidad en 3 y falla con `Expected element to have text content: 3` y `Received: 1`: es la foto de `useState`, atrapada por una prueba.

## `useRef`, `useMemo` y `useCallback`

Tres hooks completan la caja de herramientas. Los tres guardan algo entre renders, y los tres se confunden entre sí.

**`useRef`** guarda un valor que **no** provoca renders al cambiar. Devuelve un objeto `{ current }` que es el mismo en todos los renders del componente. Tiene dos usos:

- **Apuntar a un elemento del DOM.** En `Buscador.jsx`, `const entrada = useRef(null)` y `<input ref={entrada}>` dejan en `entrada.current` el `<input>` real, y un efecto le pone el foco al montar: `entrada.current.focus()`. Es el puente con las APIs del DOM que React no maneja (el foco, medir un tamaño, un reproductor de video).
- **Guardar algo que no se dibuja**: el identificador de un temporizador, la respuesta anterior, un contador interno.

La diferencia con el estado es esa: cambiar `ref.current` no avisa a nadie. Por eso un ref no se lee ni se escribe **durante** el render (el resultado del render dejaría de depender solo de props y estado); se usa en manejadores y efectos.

**`useMemo`** guarda el **resultado de un cálculo** y lo recalcula solo si cambian sus dependencias. **`useCallback`** guarda **una función** y devuelve la misma mientras no cambien sus dependencias; es `useMemo` especializado (`useCallback(fn, deps)` equivale a `useMemo(() => fn, deps)`). La palabra técnica es **memorización** (*memoization*): recordar un resultado para no rehacerlo.

¿Para qué sirve que una función sea «la misma»? Para que funcione **`memo`**, la tercera pieza. `memo(Componente)` le dice a React: «si mi padre se dibuja pero mis props son las mismas, sáltame». En el panel, `FilaPedido` está envuelta en `memo`. Cuando alguien elige el pedido 59521, Panel se dibuja y le pasa a cada fila tres props: `pedido`, `elegido` y `alElegir`. Si `alElegir` fuera una función nueva en cada render, `memo` vería props distintas en las 40 filas y no podría saltarse ninguna. Con `useCallback`, la función es la misma, y solo se dibujan las filas cuyo `elegido` cambió:

```
const alElegir = useCallback(
  (id) => setSeleccionado((actual) => (actual === id ? null : id)),
  [], // no depende de nada: usa la función actualizadora
);
```

`memo` compara las props una por una con `Object.is`: una comparación **superficial** (*shallow*). Un objeto o un arreglo creado en el render (`style={{ color: "red" }}`, `pedidos.filter(…)`) es nuevo cada vez y rompe la comparación; por eso el panel envuelve `filtrarPorTexto` en `useMemo`, para que `visibles` sea el mismo arreglo mientras no cambien los pedidos ni el texto.

> **Laboratorio interactivo: Visualizador de renders: interactúa con el panel y mira cuántas veces se dibuja cada componente y por qué**
>
> Haz una acción en el panel (escribir en el buscador, cambiar el filtro, elegir un pedido, cambiar el tema o volver a elegir el mismo filtro) y mira el árbol de componentes: cuáles se dibujaron, cuántas veces y por qué. Activa y desactiva `memo` en las filas, `useCallback` en `alElegir` y que las filas lean el tema del contexto, y compara. Corre en un mini React propio del curso, con seis pedidos.
>
> Un **mini React escrito para este curso** (no es React): imita los renders, el estado, `memo`, `useCallback` y el contexto con el panel de pedidos en pequeño (seis pedidos). Haz una acción y mira qué componentes se dibujaron y por qué. Los números son renders confirmados desde el montaje o desde el último «Poner en cero».
>
> Se usa en la página: https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-lab-1

¿Se envuelve todo en `memo`, `useMemo` y `useCallback`? No. Memorizar también cuesta, complica el código y se rompe con una sola prop que sea un objeto nuevo. La documentación de React los recomienda ante un problema medido, no por las dudas, y el compilador (más abajo) los vuelve cada vez menos necesarios a mano.

### Práctica (en el navegador): El contador de renders del panel

Vas a levantar la API simulada y el panel del capítulo, y a mirar el contador de renders mientras usas el panel. Necesitas dos terminales en la carpeta `panel-ejemplo`. En la primera, la API:

```
npm run api
```

En la segunda, el servidor de desarrollo del capítulo:

```
npx vite cap03_react_a_fondo --config vite.config.js
```

1. Abre http://localhost:5173 en el navegador. A la derecha está el recuadro «Renders».
2. Presiona «Poner en cero», escribe `reloj` en el buscador y anota los números.
3. Presiona «Poner en cero» y cambia el tema con el botón «Tema: claro».
4. Presiona «Poner en cero» y elige el pedido 59521 en la tabla.
5. Abre las DevTools (F12) en la pestaña Red (*Network*), recarga la página y elige el pedido 59530: mira qué se pide y cuándo.

**Qué observar:** al escribir `reloj`, Panel y sus cuatro hijos sin `memo` suman 10 renders cada uno (dos por tecla: uno urgente con el texto y otro con la lista, por `useDeferredValue`), quedan 21 filas y **FilaPedido no se dibuja ni una vez**: las filas que siguen tienen las mismas props y las que no coinciden se desmontan. Al cambiar el tema, Panel, Encabezado, FiltroEstado, Buscador y ListaPedidos se dibujan una vez y ninguna fila: el contexto llegó a Panel y a Encabezado, y `memo` frenó a las filas. Al elegir un pedido, FilaPedido sube en 1. En la pestaña Red, después de recargar, elegir el 59530 pide dos cosas: el archivo `DetallePedido.jsx`, que no se había descargado (es la carga diferida de la sección de Suspense), y `GET /api/v1/pedidos/59530`.

## Contexto: datos para todo un subárbol

El panel tiene un tema claro u oscuro. Lo necesitan el encabezado (para el botón) y el contenedor del panel (para la clase). Con props, el tema tendría que bajar desde arriba, pasando por componentes que no lo usan y solo lo pasan de mano en mano; a eso se le llama **perforación de props** (*prop drilling*).

> **Imagínalo así.** El altavoz de un edificio. En lugar de que el portero suba piso por piso a avisar «se corta el agua a las tres», lo dice por el altavoz y lo escucha quien está en su departamento. Nadie en el medio tiene que repetir el mensaje. El contexto es el altavoz: un componente arriba anuncia un valor y cualquier componente de abajo lo escucha directamente.

Un **contexto** (*context*) tiene tres partes: se crea con `createContext`, un **proveedor** (*provider*) pone el valor para todo su subárbol y cada componente que lo necesita lo lee con `useContext`. En `TemaContexto.jsx`:

```
const TemaContexto = createContext({ tema: "claro", alternar: () => {} });

export function ProveedorTema({ children }) {
  const [tema, setTema] = useLocalStorage("panel-tema", "claro");
  const valor = useMemo(
    () => ({ tema, alternar: () => setTema((t) => (t === "claro" ? "oscuro" : "claro")) }),
    [tema, setTema],
  );
  return <TemaContexto value={valor}>{children}</TemaContexto>;
}

export const useTema = () => useContext(TemaContexto);
```

Desde React 19, el contexto mismo hace de proveedor (`<TemaContexto value={…}>`); antes se escribía `<TemaContexto.Provider value={…}>`, que sigue funcionando. `Encabezado` llama a `useTema()` y obtiene el tema y la función para cambiarlo, sin que `Panel` se los pase.

*Diagrama: **Contexto: datos para todo un subárbol.** A la izquierda, sin contexto, el tema baja de App a Panel, a ListaPedidos y a cada FilaPedido como prop, aunque Panel y ListaPedidos no lo usen. A la derecha, con contexto, `ProveedorTema` envuelve el árbol y Panel y Encabezado (en naranja) lo leen con `useTema`, sin intermediarios. Las filas, con `memo` y sin leer el tema, se saltan. Abajo, la regla del `useMemo` en el valor del proveedor.* ([ver el diagrama](https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-diagrama-4))

Dos reglas para que el contexto no se vuelva un problema de renders:

- **Cuando el valor cambia, se dibujan todos los que lo leen**, aunque estén dentro de un `memo`. Un contexto atraviesa `memo`. Si cada fila llamara a `useTema()`, cambiar el tema dibujaría las 40 filas. El laboratorio tiene esa opción.
- **El valor del proveedor se memoriza.** Si `ProveedorTema` creara el objeto `{ tema, alternar }` en cada render, sería un valor nuevo cada vez y todos los consumidores se dibujarían aunque el tema no hubiera cambiado. Por eso el `useMemo`.

El contexto es para datos que cambian poco y que necesita mucha gente: el tema, el idioma, quién inició sesión. No es una herramienta de estado global para datos que cambian a cada rato (un carrito, una lista que se edita): cada cambio dibuja a todos los consumidores y no hay forma de que uno lea solo una parte. Para eso existen las tiendas como Zustand y Redux, en el [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html).

## Hooks propios

`usePedidos` no es un hook de React: lo escribió Olga. Un **hook propio** (*custom hook*) es una función común cuyo nombre empieza con `use` y que llama a otros hooks. Sirve para sacar lógica con estado de un componente y reutilizarla en otros, sin envoltorios ni componentes extra. El panel tiene dos:

- **`usePedidos(estado)`** junta tres estados (los pedidos, si está cargando, el error) y el efecto que los llena. El componente solo escribe `const { pedidos, cargando, error } = usePedidos(estado)`.
- **`useLocalStorage(clave, inicial)`** es un `useState` que además guarda su valor en `localStorage`. `ProveedorTema` lo usa para que el tema sobreviva a la recarga.

Dos cosas que conviene saber. **Cada llamada tiene su propio estado**: si dos componentes llaman a `usePedidos("pagado")`, cada uno pide y guarda su lista; un hook propio comparte la *lógica*, no los *datos*. Y el prefijo `use` no es estético: le dice a React y al linter que la función sigue las reglas de los hooks.

Un hook propio también se prueba solo, sin pantalla. `usePedidos.test.jsx` usa `renderHook` de Testing Library con un `fetch` falso y comprueba tres cosas: que pide la URL correcta, que al cambiar el estado la limpieza cancela la petición vieja (`signal.aborted` en `true`) y que convierte un `503` de la API en un mensaje. Las pruebas de interfaz a fondo son el tema del [capítulo 11](https://aaramirez.github.io/frontend/11-pruebas.html), y los hooks propios como patrón de arquitectura (junto a las *render props* y los componentes de orden superior) vuelven en el [capítulo 12](https://aaramirez.github.io/frontend/12-patrones.html).

## Suspense, transiciones y el compilador de React

Las herramientas de esta sección resuelven dos problemas que los hooks básicos dejan abiertos: esperar algo (código o datos) sin escribir a mano cada «cargando…», y mantener la interfaz ágil mientras se hace un trabajo pesado.

### Suspense: esperar sin congelar el resto

**Suspense** (*suspensión*) es un componente que muestra un **respaldo** (*fallback*) mientras algo de su interior no está listo. En el panel envuelve el detalle del pedido:

```
const DetallePedido = lazy(() => import("./DetallePedido.jsx"));
// …
<Suspense fallback={<p role="status">Cargando el detalle…</p>}>
  <DetallePedido pedidoId={seleccionado} />
</Suspense>
```

Esperan dos cosas. La primera es **código**: `lazy` hace que `DetallePedido.jsx` se descargue la primera vez que se muestra, no al abrir el panel; es la **carga diferida** (*lazy loading*), y `npx vite build cap03_react_a_fondo --config vite.config.js` lo confirma con un archivo aparte para el detalle (en esta máquina, `DetallePedido-….js` de 0,77 kB frente a 226,26 kB del resto). La segunda son **datos**: dentro del detalle, `use(leerPedido(pedidoId))` lee una promesa. `use` llegó con React 19 (diciembre de 2024): si la promesa no se resolvió, el componente se *suspende* y React muestra el respaldo del `Suspense` más cercano; cuando se resuelve, dibuja el detalle en su lugar. Mientras tanto, la lista y los filtros siguen funcionando.

Una condición: la promesa tiene que ser la misma entre renders. Si el componente creara una nueva en cada render, `use` nunca terminaría de esperar. Por eso `DetallePedido.jsx` guarda las promesas en un `Map` por pedido. En una aplicación real, esa caché la da una biblioteca de datos o el framework.

### Transiciones: lo urgente primero

Escribir en un campo es **urgente**: la persona espera ver su letra al instante. Filtrar una lista de miles de filas no lo es: puede llegar un momento después. Desde React 18, se puede marcar una actualización como **transición** (*transition*), de prioridad baja, que React puede interrumpir si llega algo urgente:

- **`startTransition(() => setFiltro(x))`** o el hook `useTransition`, que además da `isPending`, marcan un `set` como no urgente.
- **`useDeferredValue(valor)`** devuelve una copia del valor que «se queda atrás»: primero se dibuja con el valor viejo y, cuando hay tiempo, con el nuevo.

El panel usa la segunda: `const textoDiferido = useDeferredValue(texto)`. El `<input>` muestra `texto` al instante y la lista se filtra con `textoDiferido`. Si llega otra tecla mientras la lista se está dibujando, React descarta ese render a medias y empieza con el texto nuevo. Por eso, en la práctica, cada tecla cuesta dos renders de Panel: uno urgente y uno diferido. Mientras `texto !== textoDiferido`, el panel atenúa la lista con una clase, una forma barata de decir «actualizando».

*Diagrama: **Suspense y transiciones.** Arriba, dos líneas de tiempo para escribir «reloj» con una lista pesada. Sin prioridades, cada tecla espera a que se filtre la lista y el campo se traba (naranja). Con `useDeferredValue` o `startTransition`, cada tecla se dibuja al instante (verde) y el filtrado se hace con prioridad baja (azul); los renders a medias se descartan. Abajo, el árbol del panel con un borde `Suspense` punteado alrededor de `DetallePedido`: mientras la promesa está pendiente se ve «Cargando el detalle…»; cuando se resuelve, el pedido 59521 con sus 173,70 USD. El resto del panel no espera.* ([ver el diagrama](https://aaramirez.github.io/frontend/03-react-a-fondo.html#03-diagrama-5))

Las versiones más recientes siguieron por ese camino. React 19.2 (octubre de 2025) agregó `<Activity>`, que esconde una parte de la interfaz sin desmontarla y conserva su estado, y `useEffectEvent`, para separar del efecto la parte que reacciona a un evento. React 19.3 (septiembre de 2026), la versión del proyecto, dejó estables `<ViewTransition>`, que anima los cambios marcados como transición con la API de transiciones de vista del navegador, y las *Fragment refs*.

### El compilador de React

¿Y si una herramienta pusiera `memo`, `useMemo` y `useCallback` por ti? Eso hace el **compilador de React** (*React Compiler*): analiza los componentes al compilar y agrega la memorización que hace falta, incluso donde a mano no se puede, como después de un `return` condicional. La versión 1.0 salió el 7 de octubre de 2025, según el blog oficial, tras un trabajo que empezó con Prepack en 2017. Es un complemento de Babel (`babel-plugin-react-compiler`, 1.0.0 en npm al escribir esto), sirve para React y React Native, y Vite, Next.js y Expo lo ofrecen en sus plantillas. También revisa las reglas de React, que llegan como reglas de lint en `eslint-plugin-react-hooks`.

El compilador no cambia lo que enseña este capítulo: supone componentes puros que siguen las reglas de los hooks (si no, se salta ese componente) y no arregla la lógica, así que un efecto mal escrito sigue siendo un bucle. Lo que cambia es que casi no se escriben `useMemo` y `useCallback` a mano. El proyecto no lo activa, para que veas cada herramienta por separado.

## Next.js y los *metaframeworks*. Dónde se renderiza (SSR, SSG, islas) está en Aplicaciones web

React es una biblioteca para dibujar interfaces. No trae enrutador, ni forma de pedir datos en el servidor, ni empaquetador, ni decide dónde se genera el HTML. Un **metaframework** (*meta-framework*) es un framework que se arma encima de React y resuelve todo eso de una vez. La documentación de React ya no recomienda empezar una aplicación con React solo, sino con uno de estos (*Creating a React App*, en react.dev):

- **Next.js**, mantenido por Vercel, con su *App Router* (versión 16.5 en npm al escribir este capítulo).
- **React Router** en su modo framework, mantenido por Shopify, que absorbió a Remix.
- **Expo**, para aplicaciones nativas y web con React Native.
- **TanStack Start**, todavía en beta, construido sobre TanStack Router.

La misma página aclara que no exigen un servidor: todos pueden generar una SPA o un sitio estático y activar el render en el servidor ruta por ruta. Qué significa generar el HTML en el servidor (SSR), de antemano (SSG), con islas o con *Server Components*, y qué cuesta la hidratación, se explica en [Aplicaciones web, cap. 14](https://aaramirez.github.io/aplicaciones-web/14-de-vuelta-al-servidor.html). El panel de Tienda Ejemplo es una herramienta interna detrás de un inicio de sesión, sin necesidad de buscadores, y por eso el curso lo arma como una SPA con Vite: todo lo de este capítulo vale igual dentro de Next.js, donde los hooks solo corren en los componentes de cliente (los que empiezan con la directiva `"use client"`).

> **En la práctica.** «Cuándo no hace falta» es la postura del equipo de React desde su documentación nueva de 2023 (*You Might Not Need an Effect*): muchos errores con efectos, como renders dobles, datos viejos por un instante o cadenas de efectos, desaparecen al calcular en el render y mover la lógica a los manejadores. Olga lo convierte en una regla de revisión de código: cada `useEffect` nuevo tiene que nombrar el sistema externo con el que se sincroniza (la API, `localStorage`, el foco del DOM). Si no puede nombrarlo, sobra.

## Lo que te llevas

**Derivar en lugar de sincronizar: calcular del estado lo que se pueda y usar efectos solo para el exterior.** El estado es una foto: `set` pide un render nuevo y no cambia la variable del render actual, y si el valor nuevo depende del anterior se usa la función actualizadora. Un componente se vuelve a dibujar por tres razones (su estado, su padre, un contexto que lee), y renderizar no es pintar: la confirmación toca el DOM solo donde algo cambió. `useEffect` mantiene algo de afuera sincronizado con el estado, con dependencias exactas y limpieza; todo lo que se puede calcular de props y estado se calcula en el render. `useRef` guarda sin provocar renders, `useMemo` y `useCallback` guardan resultados y funciones para que `memo` pueda saltarse componentes, y el compilador de React ya las escribe por ti. El contexto lleva datos que cambian poco a todo un subárbol; los hooks propios reutilizan lógica, no datos. Suspense espera código y datos sin congelar el resto, las transiciones separan lo urgente de lo que puede esperar, y los metaframeworks como Next.js le agregan a React enrutador, datos y servidor. El capítulo siguiente ordena el estado según quién es su dueño.

## Pruébate

### Pruébate

- **¿Por qué tres `setCantidad(cantidad + 1)` seguidos suman uno y no tres?**
  Respuesta: Porque las tres leen la misma foto del estado, donde `cantidad` vale 0, y las tres piden «reemplázalo por 1». Con la función actualizadora `c => c + 1`, React las encadena sobre el valor pendiente.
- **Un componente con props que no cambiaron se volvió a dibujar. ¿Qué pudo pasar?**
  Respuesta: Que su padre se dibujó: React vuelve a dibujar a todos los hijos, cambien o no sus props, salvo que estén envueltos en `memo` y sus props sean las mismas. También puede ser que lea un contexto que cambió.
- **¿Por qué un efecto con `[filtros]`, donde `filtros = { estado }`, entra en un bucle?**
  Respuesta: Porque `filtros` es un objeto nuevo en cada render y `Object.is` compara referencias: el efecto cree que la dependencia cambió, corre, actualiza el estado, provoca otro render y vuelve a empezar.
- **¿Para qué sirve la función de limpieza del efecto de `usePedidos`?**
  Respuesta: Para cancelar la petición vieja cuando cambia el filtro o se desmonta el componente. Sin ella, una respuesta lenta de un filtro anterior puede llegar última y pisar la lista del filtro actual.
- **¿Por qué `memo(FilaPedido)` no sirve si `alElegir` no usa `useCallback`?**
  Respuesta: Porque sin `useCallback` `alElegir` es una función nueva en cada render de Panel, y `memo` compara las props con `Object.is`: ve una prop distinta en todas las filas y no puede saltarse ninguna.
- **Si dos componentes llaman al mismo hook propio, ¿comparten los datos?**
  Respuesta: No. Cada llamada tiene su propio estado; un hook propio comparte la lógica. Para compartir datos hace falta un contexto o una tienda.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una clausura (*closure*) en JavaScript y por qué un manejador de eventos «recuerda» los valores del render en que se creó?
   Pista: busca «JavaScript closures stale closure React».
2. ¿En qué se diferencia `useLayoutEffect` de `useEffect`, y en qué casos se nota un parpadeo si se usa el equivocado?
   Pista: busca «useLayoutEffect vs useEffect visual flicker».
3. ¿Cómo hace React con Fiber para interrumpir un render a medias y retomarlo después?
   Pista: busca «React Fiber architecture work loop lanes».
4. ¿Qué son los React Server Components y qué cambia entre las directivas `"use client"` y `"use server"`?
   Pista: busca «React Server Components use client use server directives».
5. ¿Qué hace la API View Transitions del navegador, en qué navegadores está disponible y qué tiene que ver con `<ViewTransition>`?
   Pista: busca «View Transition API MDN document.startViewTransition».

## Para saber más

### Para saber más

- [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot) · la foto del estado y la cola de actualizaciones, en la documentación oficial de React, en inglés
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) · los casos en que un efecto sobra y qué escribir en su lugar, en inglés
- [useDeferredValue](https://react.dev/reference/react/useDeferredValue) · la referencia del hook que usa el buscador del panel, con ejemplos de transiciones, en inglés
- [React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1) · el anuncio del 7 de octubre de 2025: qué hace el compilador y cómo adoptarlo, en inglés
- [Creating a React App](https://react.dev/learn/creating-a-react-app) · los frameworks que recomienda la documentación de React y por qué, en inglés

---

# Estado: local, global y del servidor

*El panel de pedidos ya filtra, busca y abre el detalle. Ahora crece: el equipo de atención arma desde ahí el pedido nuevo de Renata, una Cafetera modelo A y una Olla modelo E por 90,80 USD; cancela pedidos que otro agente puede estar mirando, y comparte por chat el enlace de una lista filtrada. Cada uno de esos datos tiene un dueño distinto, y meterlos todos en el mismo useState termina en un componente gigante que pide la lista una y otra vez. Este capítulo separa tres clases de estado (local, global de la interfaz y del servidor), muestra cuándo subir el estado deja de alcanzar y le da a cada clase su herramienta: Redux Toolkit, Zustand, TanStack Query, una máquina de estados de XState y la propia URL.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/04-estado.html.

## Las tres clases: estado local, estado global de la interfaz y estado del servidor

En el [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html), todo el estado del panel vivía en `useState`: el texto del buscador, el filtro, el pedido elegido y la lista de pedidos que trae la API. Funciona mientras el panel es una sola pantalla. Pero Olga Montoya tiene tres pedidos nuevos del equipo de atención: armar desde el panel el pedido nuevo de Renata Ortiz, cancelar pedidos y poder mandarle a un compañero el enlace de una lista filtrada. Con cada pedido aparece un dato que no se parece a los otros.

> **Imagínalo así.** Lo que hay en tu escritorio, en la pizarra de la oficina y en el archivo central. La nota que garabateas mientras atiendes una llamada es tuya y la tiras cuando cuelgas. La pizarra la ven todos los de la oficina, y cualquiera puede escribir en ella. El archivo central no es de la oficina: tú tienes una fotocopia de un expediente, que sirve mientras nadie lo actualice en el archivo. Si la fotocopia tiene una semana, conviene pedir otra antes de decidir algo. El estado de una aplicación se reparte igual.

Las tres clases de estado son estas:

- **Estado local** (*local state*): vive en un componente y nadie más lo necesita. Si se pierde al desmontar, no pasa nada. En el panel: la pestaña elegida, si un menú está abierto. Herramienta: `useState` o `useReducer`.
- **Estado global de la interfaz** (*global UI state*): lo comparten componentes lejanos entre sí, y nace y vive en el navegador. En el panel: el carrito del pedido nuevo, que se arma en una columna y se resume en otra, el tema, quién inició sesión. Herramientas: el contexto del capítulo 3, o una tienda como Zustand o Redux Toolkit.
- **Estado del servidor** (*server state*): su dueño es la API. El navegador solo tiene una copia, que envejece en el momento en que llega, porque otro agente puede cancelar el pedido 59530 mientras tú lo miras. En el panel: la lista de pedidos, el pedido 59521, los productos. Herramienta: TanStack Query.

Hay un cuarto lugar que no es una clase aparte sino un lugar donde guardar: **la URL**. Los filtros de una lista son estado de la interfaz, pero conviene guardarlos en `?estado=pagado&q=bloques` para poder compartirlos y recargarlos. Es la última sección.

*Diagrama: **Las tres clases de estado.** Tres columnas con ejemplos del panel. ① Estado local, neutro: la pestaña elegida, si un menú está abierto; `useState` y `useReducer`. ② Estado global de la interfaz, en azul: el carrito del pedido nuevo, el tema, quién inició sesión; contexto, Zustand o Redux Toolkit. ③ Estado del servidor, en verde: la lista de pedidos, el pedido 59521, los productos; TanStack Query, con caché, revalidación y reintentos. Debajo, una franja para la URL con `/pedidos?estado=pagado&q=bloques`. Al pie, la pregunta que decide: ¿quién es el dueño del dato y quién más lo necesita?* ([ver el diagrama](https://aaramirez.github.io/frontend/04-estado.html#04-diagrama-1))

La distinción que más importa, y la que más tardó la industria en hacer, es entre el estado de la interfaz y el del servidor. Durante años se guardó todo junto en Redux: la lista de pedidos al lado del tema y del carrito. Pero una lista de pedidos no se comporta como un carrito. Hay que pedirla, puede fallar, puede tardar, otra pantalla puede estar pidiendo la misma, envejece, hay que volver a pedirla después de cancelar un pedido. Eso es una **caché** (*cache*), y escribir una caché correcta a mano, con reducers y efectos, es mucho más trabajo del que parece. TanStack Query nació para eso.

## Subir el estado y cuándo deja de alcanzar

La primera herramienta para compartir estado no es una biblioteca: es **subir el estado** (*lifting state up*). Si dos componentes necesitan el mismo dato, el estado se mueve a su ancestro común más cercano, que lo baja como prop y recibe los cambios con una función. Es la regla del [capítulo 2](https://aaramirez.github.io/frontend/02-componentes.html): datos hacia abajo, eventos hacia arriba.

Al principio, el carrito vive en `PedidoNuevo`. Cuando el encabezado del panel quiere mostrar «Pedido nuevo de Renata Ortiz · 2 productos», el carrito sube a `App`, que le pasa `carrito` a `PedidoNuevo` y la cantidad a `Encabezado`. Para eso alcanza, y es lo que conviene hacer primero: no hace falta ninguna biblioteca para compartir un dato entre dos o tres componentes cercanos.

Deja de alcanzar por dos razones, y las dos se ven en el proyecto:

- **Los intermediarios.** Cuando el dato hace falta cuatro niveles más abajo, en tres pantallas, `App` tiene que pasarlo por `Layout`, `Columna` y `Tarjeta`, que no lo usan. Es la perforación de props del capítulo 3: cada componente del medio queda atado a un dato que no le importa, y mover una pieza obliga a tocar todas las firmas.
- **Los renders.** Cuando el estado vive en un ancestro, cada cambio dibuja al ancestro y, con él, a todos sus hijos. En `CarritoUseState`, escribir una letra en la nota interna del pedido dibuja también las líneas y el total, que no tienen nada que ver con la nota.

*Diagrama: **Subir el estado y cuándo deja de alcanzar.** Tres paneles. ① Local: el carrito vive en `PedidoNuevo` y solo él lo usa. ② Subido al ancestro común: `App` guarda el carrito, baja `carrito` a `PedidoNuevo` y la cantidad a `Encabezado`, y recibe el aviso `alAgregar(p)`. ③ Deja de alcanzar: el carrito baja por `Layout`, `Columna` y `Tarjeta` hasta `ResumenCarrito`, con flechas naranjas, y cada cambio dibuja todo lo que cuelga de `App`. Abajo, en verde, la salida: una tienda que cada componente lee sin intermediarios.* ([ver el diagrama](https://aaramirez.github.io/frontend/04-estado.html#04-diagrama-2))

La salida es sacar el estado del árbol de componentes y ponerlo en una **tienda** (*store*): un objeto fuera de React que guarda el estado, avisa cuando cambia y deja que cada componente se suscriba solo a la parte que le interesa. El contexto del capítulo 3 resuelve los intermediarios pero no los renders (todo consumidor se dibuja con cualquier cambio del valor). Las tiendas resuelven las dos cosas. Las dos más usadas en React son Redux Toolkit y Zustand.

## Redux Toolkit: acciones, reductores y una sola tienda

**Redux** apareció en 2015 (Dan Abramov y Andrew Clark), como una forma más simple de la arquitectura **Flux** que Facebook había presentado un año antes. Su origen, y cómo nació de la programación funcional, se cuenta en [Aplicaciones web, cap. 12](https://aaramirez.github.io/aplicaciones-web/12-react.html); aquí interesa cómo se usa hoy. Redux propone tres reglas:

1. **Una sola tienda** guarda todo el estado global de la aplicación.
2. **El estado solo cambia con acciones.** Una **acción** (*action*) es un objeto que describe qué pasó: `{ type: "carrito/productoAgregado", payload: { productoId: 40, … } }`. Los componentes no cambian el estado: lo **despachan** (*dispatch*).
3. **Un reductor** (*reducer*) calcula el estado nuevo: una función pura `(estado, acción) => estadoNuevo`. El nombre viene de `Array.prototype.reduce`: el estado es el resultado de «reducir» la lista de todas las acciones que ocurrieron.

> **Imagínalo así.** Un libro contable. Nadie borra el saldo y escribe otro número: se anota un asiento («entraron 22,90 por una cafetera») y el saldo se calcula aplicando los asientos en orden. Con el libro a mano, puedes saber cuál era el saldo en cualquier momento del pasado y quién lo cambió. Las acciones son los asientos y el reductor es la regla que los aplica.

El Redux original pedía mucho código repetido: constantes para cada tipo de acción, funciones que creaban acciones, reductores con `switch` y copias a mano de cada objeto anidado. **Redux Toolkit** (RTK), la forma oficial de escribir Redux desde 2019, reduce todo eso. En `cap04_estado/src/carrito/tiendaRedux.js`:

```
const carrito = createSlice({
  name: "carrito",
  initialState: { lineas: [], nota: "" },
  reducers: {
    productoAgregado(estado, accion) {
      estado.lineas = agregar(estado.lineas, accion.payload);
    },
    notaCambiada(estado, accion) {
      estado.nota = accion.payload;
    },
  },
});
export const { productoAgregado, notaCambiada } = carrito.actions;
export const crearTienda = () => configureStore({ reducer: { carrito: carrito.reducer } });
```

`createSlice` arma de una vez el **trozo** (*slice*) del estado, sus reductores y las funciones que crean las acciones: `productoAgregado(cafetera)` devuelve `{ type: "carrito/productoAgregado", payload: cafetera }`. Los reductores parecen mutar el estado (`estado.nota = …`), y no lo hacen: RTK usa por dentro **Immer**, que les entrega un borrador y produce un objeto nuevo con los cambios. La regla de Redux (nunca mutar) sigue intacta; solo cambia cómo se escribe.

Los componentes leen con `useSelector` y escriben con `useDispatch`, de `react-redux`:

```
function Total() {
  const centavos = useSelector(selectTotal);
  return <VistaTotal centavos={centavos} />;
}
function Nota() {
  const despachar = useDispatch();
  return <VistaNota nota={useSelector(selectNota)} alCambiar={(t) => despachar(notaCambiada(t))} />;
}
```

Un **selector** (*selector*) es una función que lee una parte del estado. Lo importante es lo que hace `useSelector` cuando la tienda cambia: vuelve a correr el selector y compara el resultado con el anterior (con `Object.is`). Si es igual, el componente **no** se dibuja. Así, escribir en la nota dibuja `Nota` y nada más. Los selectores que calculan algo, como la cantidad o el total, se escriben con `createSelector`, que además memoriza el resultado.

*Diagrama: **El flujo de Redux en un solo sentido.** ① El componente `Lineas`, al tocar «Agregar Cafetera modelo A», despacha la acción `{ type: "carrito/productoAgregado", payload: { productoId: 40, precioCentavos: 2290 } }`. ② La tienda le pasa al reductor el estado y la acción. ③ El reductor, una función pura, devuelve el estado nuevo (con Immer se escribe como si mutara). ④ La tienda avisa a los suscriptores. ⑤ Cada componente corre su selector y compara: Encabezado (0 → 1) y Total (0 → 2290) se dibujan; Nota (`""` → `""`) se salta. Abajo, las Redux DevTools, con el registro de acciones para ir atrás y adelante en el tiempo.* ([ver el diagrama](https://aaramirez.github.io/frontend/04-estado.html#04-diagrama-3))

¿Por qué tanta ceremonia? Por lo que da a cambio. Como cada cambio es un objeto con nombre que pasa por un solo lugar, las **Redux DevTools**, una extensión del navegador, muestran la lista de todas las acciones con el estado antes y después de cada una, y permiten «viajar en el tiempo» por ella. En una aplicación grande, con muchas personas tocando el mismo estado, saber exactamente qué acción dejó el carrito así vale mucho. RTK trae además **RTK Query**, su propia herramienta para el estado del servidor, con ideas parecidas a las de TanStack Query; si un equipo ya usa Redux, suele preferirla para no sumar otra biblioteca. Redux como patrón (Flux, el flujo en un solo sentido) vuelve en el [capítulo 12](https://aaramirez.github.io/frontend/12-patrones.html).

## Zustand y las tiendas pequeñas

**Zustand** («estado», en alemán) es una biblioteca de 2019 del colectivo de código abierto Poimandres, y su versión 5 es de octubre de 2024. Su idea es quedarse con lo bueno de una tienda (estado fuera del árbol, suscripción con selectores) y sacar lo demás: no hay proveedor, ni acciones con tipo, ni reductor. La tienda es un hook que se crea con una función:

```
export const useCarrito = create((set) => ({
  lineas: [],
  nota: "",
  agregar: (producto) => set((s) => ({ lineas: agregar(s.lineas, producto) })),
  cambiarNota: (nota) => set({ nota }),
  vaciar: () => set({ lineas: [], nota: "" }),
}));
```

Las acciones son funciones comunes que viven junto al estado y llaman a `set`, que **mezcla** el objeto que recibe con el estado actual (por eso `set({ nota })` no borra `lineas`). Los componentes la usan importando el hook, con un selector:

```
function Total() {
  const centavos = useCarrito((s) => totalCentavos(s.lineas));
  return <VistaTotal centavos={centavos} />;
}
```

El selector funciona igual que en Redux: si el resultado no cambió, el componente no se dibuja. Hay una trampa que conviene conocer. Si el selector **crea** un objeto o un arreglo (`(s) => ({ lineas: s.lineas, nota: s.nota })`), devuelve uno nuevo cada vez que React le pregunta, y React concluye que la tienda cambió sin parar: con Zustand 5 el componente ni siquiera llega a mostrarse y React corta con el error *Maximum update depth exceeded* (lo probamos en esta máquina con la versión del proyecto). Para esos casos Zustand trae `useShallow`, que compara el contenido en lugar de la referencia.

¿Cuándo una y cuándo la otra? Ninguna es «la correcta», y las dos resuelven el mismo problema con el mismo mecanismo. Zustand pide menos código y se aprende en una tarde; Redux Toolkit pide más estructura y a cambio da el registro de acciones, sus DevTools y un ecosistema más grande. Una regla razonable para el panel: si el estado global es chico (un carrito, unas preferencias), Zustand o incluso el contexto; si es grande, lo tocan muchos equipos y hace falta poder auditar cada cambio, Redux Toolkit. El proyecto usa Zustand para el carrito del pedido nuevo, y mantiene las tres versiones lado a lado para compararlas.

> **Laboratorio interactivo: El mismo carrito en `useState`, Redux y Zustand, con el código y los renders de cada uno**
>
> Agrega la Cafetera modelo A y la Olla modelo E y escribe en la nota interna. Cada acción se aplica a los tres carritos a la vez, y cada uno muestra cuántas veces se dibujó cada pieza (encabezado, líneas, total y nota). Elige qué código ver y mira el registro: la acción con tipo que despacha Redux, la función que llama Zustand y el `set` del padre en la versión con `useState`.
>
> El carrito del pedido nuevo de Renata (la Cafetera modelo A y la Olla modelo E) escrito tres veces, como en `cap04_estado/src/carrito/Carritos.jsx`. Cada acción se aplica a los tres a la vez. Cada carrito tiene cuatro piezas: el encabezado con la cantidad, las líneas, el total y una nota interna. Mira cuántas veces se dibuja cada una. El conteo sigue las reglas de React (simulado aquí, sin React) y da las mismas cifras que las pruebas del proyecto.
>
> Se usa en la página: https://aaramirez.github.io/frontend/04-estado.html#04-lab-1

### Práctica (en la terminal): Tres carritos, las pruebas y un estado mutado

Vas a correr las pruebas del capítulo (las tres versiones del carrito, la máquina del envío, la caché de TanStack Query y los filtros en la URL), la prueba que falla a propósito y, después, el panel, para ver los tres carritos en el navegador. Necesitas el proyecto `panel-ejemplo` con `npm install` hecho (la primera práctica del [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html) dice cómo bajarlo). Desde la carpeta `panel-ejemplo`:

```
npx vitest run cap04_estado
npx vitest run --config cap04_estado/vitest.rojo.config.js
npm run api
```

Deja la API corriendo y, en una segunda terminal en la misma carpeta, levanta el panel del capítulo:

```
npx vite cap04_estado --config vite.config.js
```

1. Lee el resumen de las pruebas y el error de la prueba roja.
2. Abre http://localhost:5173 y entra en la pestaña «Tres carritos».
3. Presiona «Poner en cero». En cada uno de los tres carritos, agrega la Cafetera modelo A, la Olla modelo E y escribe `ok` en la nota interna.
4. Compara los números del recuadro «Renders».

**Qué observar:** las pruebas terminan con `Test Files 5 passed (5)` y `Tests 19 passed (19)`. La roja, `rojo_carrito_mutado.test.jsx`, falla con `Unable to find an accessible element with the role "listitem"`: el componente hizo `lineas.push(…)` y luego `setLineas(lineas)`, el mismo arreglo, así que `Object.is` dice que nada cambió y React no dibuja. En el navegador, cada pieza del carrito con `useState` se dibuja 4 veces (dos clics y dos teclas: cualquier cambio dibuja a todos), y cada pieza de Redux y de Zustand se dibuja 2 veces, solo cuando cambia lo que selecciona. Son las mismas cifras de `carritos.test.jsx` y del laboratorio.

## TanStack Query: caché, revalidación y reintentos del estado del servidor

Con el capítulo 3, la lista de pedidos se pedía en un efecto. Funcionaba, pero cada componente que la necesitara la pediría por su cuenta, al volver a una lista ya vista se mostraba «Cargando…» otra vez, y después de cancelar un pedido había que acordarse de volver a pedir la lista. **TanStack Query** (antes React Query, de Tanner Linsley; v5 desde octubre de 2023) trata al estado del servidor como lo que es: una caché de copias que envejecen.

> **Imagínalo así.** El diario del quiosco. Lo compras a la mañana y durante un rato lo das por bueno. A media tarde todavía lo puedes leer, pero ya sabes que puede haber noticias nuevas: si pasas por el quiosco, compras la edición de la tarde. Y si nadie en casa lo lee en varios días, va a la basura. TanStack Query decide lo mismo por cada dato: cuándo está fresco, cuándo conviene pedir otro y cuándo tirarlo.

Cada dato del servidor es una **consulta** (*query*) identificada por una **clave** (*query key*), un arreglo que describe qué se pidió. En `src/consultas/pedidos.js`:

```
export const consultaPedidos = (filtros) =>
  queryOptions({
    queryKey: ["pedidos", filtros],                  // ["pedidos", { estado: "pagado", q: "" }]
    queryFn: ({ signal }) => pedirPedidos(filtros, signal),
  });

// en ListaPedidos.jsx
const { data, isPending, isError, error, isFetching } = useQuery(consultaPedidos(filtros));
```

El componente ya no tiene estado de carga ni efecto: pide «los pedidos con estos filtros» y recibe los datos y en qué situación están. `isPending` es verdadero cuando todavía no hay datos (la primera vez); `isFetching`, cuando hay una petición en vuelo, aunque se estén mostrando datos viejos. La diferencia permite mostrar «Cargando…» solo la primera vez y un discreto «Actualizando…» las siguientes.

La caché decide con unas pocas reglas, y conviene saber sus valores por defecto, que la documentación llama *Important Defaults*:

- **`staleTime`**, cuánto tiempo un dato se considera **fresco** (*fresh*). Por defecto es **0**: viejo apenas llega. El panel usa 30 segundos. Mientras está fresco, montar otro componente con la misma clave no pide nada.
- Un dato **viejo** (*stale*) se sigue mostrando, pero se **revalida** en segundo plano cuando un componente lo monta, cuando la ventana recupera el foco y cuando vuelve la conexión. Es la estrategia que se conoce como *stale-while-revalidate*: mostrar lo que hay y actualizar detrás.
- Cuando ningún componente usa una consulta, queda **inactiva**, y se borra a los **5 minutos** (`gcTime`).
- Si la petición falla, se **reintenta 3 veces**, con esperas que crecen: 1, 2 y 4 segundos (`Math.min(1000 × 2^n, 30000)` milisegundos en el código de la biblioteca). Solo después se muestra el error.

*Diagrama: **La vida de una entrada en la caché de TanStack Query.** Arriba, la clave `["pedidos", { estado: "pagado", q: "" }]`. La entrada empieza sin datos («Cargando…»); con el `GET` queda fresca, en verde, durante `staleTime` (30 s en el panel); después queda vieja, en naranja, y se sigue mostrando. Al montar, al volver el foco o al volver la red pasa a «pidiendo», en azul, sin «Cargando…», y vuelve a fresca. `invalidateQueries`, por ejemplo después de cancelar, la pasa a vieja al instante. Abajo a la izquierda, inactiva cuando se desmonta el último componente: se borra a los 5 minutos (`gcTime`). Abajo a la derecha, en naranja, los 3 reintentos con esperas de 1, 2 y 4 s.* ([ver el diagrama](https://aaramirez.github.io/frontend/04-estado.html#04-diagrama-4))

Escribir también es parte del estado del servidor. Cancelar un pedido es una **mutación** (*mutation*): `POST /api/v1/pedidos/59530/cancelaciones`. Después de una mutación, las listas que mostraban el 59530 como `pagado` están mal, y TanStack Query no lo sabe. Se lo dice el código, **invalidando** las consultas afectadas:

```
export function useCancelarPedido() {
  const cliente = useQueryClient();
  return useMutation({
    mutationFn: cancelarPedido,
    onSuccess: () => cliente.invalidateQueries({ queryKey: ["pedidos"] }),
  });
}
```

`invalidateQueries({ queryKey: ["pedidos"] })` marca como viejas **todas** las consultas cuya clave empieza con `"pedidos"`, con cualquier filtro, y vuelve a pedir solo las que están en pantalla. Las demás se revalidarán cuando alguien las mire. Por eso conviene diseñar las claves como una jerarquía: de lo general a lo particular. Mostrar el cambio antes de que el servidor responda, la **actualización optimista** (*optimistic update*), y cómo revertirla si falla, son del [capítulo 6](https://aaramirez.github.io/frontend/06-formularios.html); el cliente HTTP con cada código de estado, del [capítulo 5](https://aaramirez.github.io/frontend/05-consumir-apis.html).

> **Laboratorio interactivo: La caché de TanStack Query animada: datos frescos, viejos y revalidándose**
>
> Elige el `staleTime` (0, 30 s o 5 minutos) y usa el panel: ver «todos», ver «pagado», ir a otra pantalla, volver a la pestaña, cancelar el 59530, y haz pasar el reloj simulado. Mira cada entrada de la caché con su estado (fresca, vieja, pidiendo, inactiva) y la pestaña Red con cada petición. Activa «La red falla» para ver los tres reintentos antes del error.
>
> La caché de TanStack Query del panel, simulada con sus valores por defecto: `gcTime` de 5 minutos, 3 reintentos con esperas de 1, 2 y 4 s y revalidación al volver a la pestaña. El reloj es simulado: avanza con los botones. Cada petición tarda 0,4 s. Las cifras son las de la API del proyecto: 40 pedidos en total y 8 pagados.
>
> Se usa en la página: https://aaramirez.github.io/frontend/04-estado.html#04-lab-2

### Práctica (en el navegador): La caché en la pestaña Red

Vas a levantar la API con un retraso de 1,5 segundos por respuesta, para que se vean los estados de carga, y a mirar en la pestaña Red cuándo pide el panel y cuándo no. En la primera terminal, desde la carpeta `panel-ejemplo` (detén antes la API si quedó corriendo de la práctica anterior):

```
# Windows (PowerShell)
$env:RETRASO_MS = "1500"
npm run api

# macOS y Linux
RETRASO_MS=1500 npm run api
```

En la segunda terminal, `npx vite cap04_estado --config vite.config.js`, si no quedó corriendo. Luego, en el navegador:

1. Abre http://localhost:5173, las DevTools (F12) y la pestaña Red con el filtro «Fetch/XHR». Recarga.
2. Elige el estado «pagado» y, antes de 30 segundos, vuelve a «todos».
3. Espera más de 30 segundos, cambia a otra pestaña del navegador y vuelve.
4. Toca «Cancelar 59530».
5. En «Pedido nuevo para Renata Ortiz», agrega la Cafetera modelo A y la Olla modelo E, y toca «Crear pedido». Mira la petición `POST` en la pestaña Red, con sus cabeceras.

**Qué observar:** al recargar se ve «Cargando pedidos…» 1,5 s y una petición; «pagado» hace otra. Al volver a «todos» antes de 30 s la lista aparece **al instante y sin petición**: estaba fresca en la caché. Pasados los 30 s, volver a la pestaña dispara una petición nueva (los datos estaban viejos) y, mientras tanto, la lista sigue a la vista con el aviso «Actualizando…». Cancelar hace dos peticiones: el `POST …/59530/cancelaciones` y, por la invalidación, otra vez la lista visible, donde el 59530 aparece `cancelado`. Crear el pedido manda un `POST /api/v1/pedidos` con la cabecera `Idempotency-Key` y la máquina termina en «creado · pedido 60234 creado por 90,80 USD». Si reinicias la API, el próximo pedido vuelve a ser el 60234: los datos viven en memoria.

## Máquinas de estado con XState

Crear el pedido nuevo parece fácil: un botón, un `POST`, un mensaje. Pero la versión con `useState` se llena de banderas: `enviando`, `error`, `creado`, `intentos`. Tres booleanos dan ocho combinaciones, y la mayoría no tienen sentido: ¿qué significa `enviando` y `error` a la vez? ¿Y `creado` con `error`? Cada combinación imposible es un error esperando a pasar, por ejemplo un doble clic que manda el pedido dos veces mientras `enviando` todavía no se había actualizado.

> **Imagínalo así.** Un semáforo. No tiene una luz «verde» que se prende y otra «rojo» que se prende, con alguna regla para que no se prendan las dos: tiene un estado, que es uno solo a la vez, y un orden fijo para pasar de uno a otro. Nadie puede saltar de verde a rojo sin pasar por amarillo, porque esa transición no existe.

Una **máquina de estados** (*state machine*) describe un proceso como un conjunto finito de estados, uno activo a la vez, y las **transiciones** (*transitions*) permitidas entre ellos, cada una disparada por un **evento** (*event*). Las ideas vienen de la teoría de autómatas, y su versión para interfaces, los **diagramas de estados** (*statecharts*), las propuso David Harel en 1987. **XState** (de David Khourshid; la versión 5 es de diciembre de 2023) las lleva a JavaScript. La máquina del envío, en `src/envio/maquinaEnvio.js`:

```
export const maquinaEnvio = setup({
  actors: { crearPedido: fromPromise(({ input }) => crearPedido(input.cuerpo, input.clave)) },
  guards: { hayLineas: ({ event }) => event.lineas.length > 0 },
}).createMachine({
  initial: "editando",
  states: {
    editando: { on: { ENVIAR: { guard: "hayLineas", target: "enviando" } } }, // y genera la clave
    enviando: {
      invoke: { src: "crearPedido", onDone: { target: "creado" }, onError: { target: "fallo" } },
    },
    fallo: { on: { REINTENTAR: "enviando", EDITAR: "editando" } },
    creado: { type: "final" },
  },
});
```

Cuatro estados y nada más. En `editando`, el evento `ENVIAR` solo pasa si hay líneas (una **guarda**, *guard*) y genera la clave de idempotencia. En `enviando`, la máquina **invoca** la petición: si responde bien va a `creado`, si falla va a `fallo`. Y como `enviando` no tiene una transición para `ENVIAR`, un doble clic se ignora sin que nadie escriba un `if`. Desde `fallo`, `REINTENTAR` vuelve a enviar **con la misma clave** (la API reconoce el reintento y no crea dos pedidos, como explica [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html)), y `EDITAR` vuelve a la edición y descarta la clave, porque el pedido editado es otra intención.

*Diagrama: **La máquina del envío del pedido nuevo.** Cuatro estados en cápsulas. `editando`, el inicial; `ENVIAR [hayLineas]` lleva a `enviando` (azul) y genera la clave con `randomUUID()`. De `enviando`, `201 · onDone` lleva a `creado` (verde, final, con «60234 · 90,80 USD») y `503 · onError` a `fallo` (naranja). De `fallo`, `REINTENTAR` vuelve a `enviando` con la misma clave y `EDITAR` vuelve a `editando` y descarta la clave. Arriba de `enviando`, una flecha punteada: un `ENVIAR` por doble clic no tiene transición y se ignora. Abajo, lo que la máquina hace imposible.* ([ver el diagrama](https://aaramirez.github.io/frontend/04-estado.html#04-diagrama-5))

El componente usa la máquina con `useMachine` de `@xstate/react`: `estado.matches("fallo")` decide qué botones mostrar y `estado.can({ type: "ENVIAR", lineas })` deshabilita «Crear pedido» cuando no hay líneas. La máquina se prueba sin React: `maquinaEnvio.test.js` la arranca con una API falsa que falla dos veces y comprueba que, después de dos `REINTENTAR`, llega a `creado` con tres intentos y **una sola clave**. Las máquinas de estado no son para todo: un interruptor de tema no necesita una. Valen la pena en procesos con pasos, esperas y errores (un pago, un asistente de varios pasos, una carga de archivos), y como patrón de arquitectura vuelven en el [capítulo 12](https://aaramirez.github.io/frontend/12-patrones.html).

## El estado en la URL: filtros y páginas que se pueden compartir

Alguien de atención filtra los pedidos pagados que tienen «bloques» y quiere mandarle la lista a un compañero. Si los filtros viven en `useState`, el enlace que copia lleva a la lista sin filtrar, y la recarga los borra. Si viven en la URL, `/?estado=pagado&q=bloques` *es* la lista: se comparte, se guarda en favoritos, sobrevive a la recarga, y los botones Atrás y Adelante del navegador recorren los filtros anteriores.

> **Imagínalo así.** La dirección de una casa frente a las indicaciones para llegar. «Dobla en la segunda, después a la derecha» sirve solo si sales del mismo lugar que quien te las dio. Una dirección sirve desde cualquier parte. Un filtro guardado en el estado son indicaciones; en la URL, una dirección.

El hook `useFiltrosEnUrl` del proyecto lo hace sin enrutador, con la **History API** del navegador. Lee los filtros de `window.location.search` con `useSyncExternalStore` (el hook de React para suscribirse a algo de afuera) y los escribe con `history.pushState` o `history.replaceState`:

```
const [filtros, cambiar] = useFiltrosEnUrl();     // { estado: "pagado", q: "bloques" }
cambiar({ estado: "entregado" });                  // pushState: una entrada nueva en el historial
cambiar({ q: "reloj" }, { reemplazar: true });     // replaceState: reemplaza la entrada actual
```

La diferencia entre los dos importa. Cambiar el estado es una decisión que la persona puede querer deshacer con Atrás: agrega una entrada al historial. Escribir en el buscador agrega una letra por tecla, y nadie quiere apretar Atrás cinco veces para borrar «reloj»: reemplaza la entrada actual. Y como los filtros que salen de la URL son parte de la clave de TanStack Query, `["pedidos", { estado: "pagado", q: "bloques" }]`, abrir el enlace compartido pide exactamente esa lista, y volver Atrás a un filtro ya visto la muestra desde la caché.

En una aplicación con enrutador, esto ya viene hecho: `useSearchParams` de React Router, los parámetros de búsqueda con tipos de TanStack Router, o bibliotecas como `nuqs`, que convierten cada parámetro en algo parecido a un `useState`. La regla de qué va en la URL es simple: lo que alguien querría compartir o recuperar al recargar (filtros, orden, página, la pestaña o el pedido abierto) va en la URL; lo efímero (si un menú está abierto, el texto a medio escribir de un formulario) no.

### Práctica (en el navegador): Una lista filtrada que se comparte

Vas a filtrar el panel, copiar la dirección y abrirla en otra pestaña, y a recorrer los filtros con Atrás. Necesitas la API y el panel del capítulo corriendo, como en la práctica anterior (sin el retraso, si prefieres: `npm run api`).

1. Abre http://localhost:5173 y elige el estado «pagado». Mira la barra de direcciones.
2. Escribe `bloques` en el buscador y vuelve a mirar la barra de direcciones.
3. Copia la dirección y ábrela en una pestaña nueva.
4. En la primera pestaña, presiona Atrás una vez y mira el filtro y la dirección.

**Qué observar:** la dirección pasa a `http://localhost:5173/?estado=pagado` y luego a `?estado=pagado&q=bloques`, y la lista queda en un solo pedido, el 59530. La pestaña nueva abre directamente esa misma lista. Al presionar Atrás no vuelves a `?estado=pagado&q=bloque` ni a ninguna letra intermedia, sino a la dirección sin filtros, con los 40 pedidos: el texto reemplazó la entrada del historial y solo el cambio de estado agregó una. Si volviste antes de 30 segundos, la lista de 40 aparece sin petición nueva.

> **Un caso real.** En muchos equipos de atención al cliente, la herramienta interna más usada es justamente una lista de pedidos o de casos con filtros. Un patrón que se repite cuando esa herramienta crece sin orden es el de una sola tienda global (Redux, en la época en que era la opción por defecto) que guarda todo: las listas que llegan de la API, las banderas de carga de cada una, los filtros, el tema y el formulario abierto. Cada lista nueva suma un reductor con sus tres acciones (pedir, éxito, error), y nadie sabe cuándo una lista guardada está vieja. La migración típica, documentada en la guía de TanStack Query y en la de Redux Toolkit, es la de este capítulo: sacar el estado del servidor a una caché (TanStack Query o RTK Query), dejar en la tienda solo el estado de la interfaz, que suele quedar en una fracción de lo que era, y mover los filtros a la URL.

## Lo que te llevas

**Separar el estado del servidor del estado de la interfaz, y darle a cada uno su herramienta.** El estado local vive en el componente con `useState`. Cuando dos componentes cercanos lo necesitan, se sube al ancestro común; cuando hay intermediarios que solo lo pasan o cada cambio dibuja demasiado, se saca a una tienda. Redux Toolkit ordena los cambios en acciones con nombre que pasan por un reductor puro, con un registro que se puede auditar; Zustand da la misma suscripción con selectores en una tienda pequeña sin ceremonia, y en las dos un componente se dibuja solo si cambia lo que selecciona. El estado del servidor es una caché: TanStack Query la maneja con claves, datos frescos y viejos, revalidación al montar y al volver el foco, invalidación después de las mutaciones y reintentos con espera creciente. Un proceso con pasos y errores se describe mejor como una máquina de estados, que hace imposibles las combinaciones absurdas. Y lo que alguien querría compartir o recuperar, como los filtros, va en la URL. En el capítulo siguiente, el cliente HTTP que está debajo de todas estas consultas, con cada código de estado de la API.

## Pruébate

### Pruébate

- **¿Por qué la lista de pedidos es estado del servidor y el carrito del pedido nuevo es estado de la interfaz?**
  Respuesta: Porque el dueño de la lista es la API y el navegador solo tiene una copia que puede envejecer (otro agente puede cancelar un pedido); el carrito nace y vive en el navegador hasta que se envía.
- **¿Qué dos problemas aparecen cuando subir el estado deja de alcanzar?**
  Respuesta: Los intermediarios que reciben y pasan props que no usan, y los renders: cada cambio en el ancestro dibuja a todos sus hijos, aunque no usen el dato que cambió.
- **Con Redux, escribir en la nota interna no dibuja el total. ¿Qué lo impide?**
  Respuesta: `useSelector` vuelve a correr el selector del total cuando la tienda cambia y compara el resultado con el anterior; como el total es el mismo, el componente no se dibuja.
- **Con `staleTime` de 30 s, ¿qué pasa al volver a una lista vista hace 10 s, y qué pasa si se vio hace 2 minutos?**
  Respuesta: A los 10 s está fresca: se muestra desde la caché y no se pide nada. A los 2 minutos está vieja: se muestra igual al instante y se revalida en segundo plano.
- **¿Por qué después de cancelar un pedido se llama a `invalidateQueries({ queryKey: ["pedidos"] })`?**
  Respuesta: Porque TanStack Query no sabe que la cancelación cambió las listas. Invalidar marca como viejas todas las consultas cuya clave empieza con «pedidos» y vuelve a pedir las que están en pantalla.
- **En la máquina del envío, ¿por qué un doble clic en «Crear pedido» no manda dos pedidos?**
  Respuesta: Porque el primer `ENVIAR` lleva la máquina a `enviando`, y en ese estado no hay ninguna transición para `ENVIAR`: el segundo evento se ignora.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «compartición estructural» (*structural sharing*) que hace TanStack Query al recibir datos nuevos, y por qué ayuda a evitar renders?
   Pista: busca «TanStack Query structural sharing replaceEqualDeep».
2. ¿En qué se diferencian Jotai y Valtio de Zustand, aunque los tres sean del mismo colectivo?
   Pista: busca «Jotai atoms vs Zustand store vs Valtio proxy».
3. ¿Qué son los estados jerárquicos y paralelos de los *statecharts* de Harel, y qué problema de las máquinas planas resuelven?
   Pista: busca «Harel statecharts 1987 hierarchy orthogonality state explosion».
4. ¿Qué límites de largo tiene una URL en los navegadores y servidores, y qué conviene hacer si los filtros no caben?
   Pista: busca «maximum URL length browsers servers».
5. ¿Cómo funcionan las señales (*signals*) de Preact o de Angular como estado global, y en qué se parecen a una tienda con selectores?
   Pista: busca «Preact signals global state» y compara con el capítulo 13 de Aplicaciones web.

## Para saber más

### Para saber más

- [Important Defaults](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults) · los valores por defecto de TanStack Query: staleTime, gcTime, reintentos y revalidación, en inglés
- [Redux Essentials](https://redux.js.org/tutorials/essentials/part-1-overview-concepts) · el tutorial oficial de Redux con Redux Toolkit, desde los conceptos, en inglés
- [Zustand](https://zustand.docs.pmnd.rs/) · la documentación de Zustand, con las guías de selectores y useShallow, en inglés
- [XState](https://stately.ai/docs/xstate) · la documentación de XState 5: máquinas, actores, guardas e invocaciones, en inglés
- [Sharing State Between Components](https://react.dev/learn/sharing-state-between-components) · subir el estado al ancestro común, en la documentación de React, en inglés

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

---

# Formularios y validación

*El equipo de atención de Tienda Ejemplo quiere cargar pedidos desde el panel, y el formulario es donde una aplicación se pone seria: la persona escribe, se equivoca, corrige, toca «Crear» dos veces y espera que nada se rompa. Este capítulo construye el formulario de pedido nuevo de Olga Montoya: campos controlados y no controlados, React Hook Form (y los formularios reactivos de Angular para comparar), un esquema de Zod como fuente única de las reglas, la validación repetida en el servidor y una prueba que impide que las dos se separen, los errores en el momento y el lugar correctos, un formulario de tres pasos, y las acciones del servidor y las actualizaciones optimistas, con el pedido 60234 apareciendo en la lista antes de que la API conteste.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/06-formularios.html.

## Componentes controlados y no controlados

El panel de Olga Montoya ya lista y sigue pedidos con el cliente único del [capítulo 5](https://aaramirez.github.io/frontend/05-consumir-apis.html). Ahora el equipo de atención quiere crearlos: cuando una clienta llama porque la app no le deja comprar, la persona que atiende tiene que poder cargar el pedido por ella. El caso de prueba es el de siempre, el pedido nuevo de Renata Ortiz: una «Cafetera modelo A» y una «Olla modelo E», 90,80 USD, que la API numerará 60234. Antes de las reglas y los pasos, hay una decisión de base: quién es el dueño del valor de cada campo.

> **Imagínalo así.** Piensa en dos formas de tomar un pedido por teléfono. En la primera, la persona que atiende escribe en una planilla de papel y, al final, lee la hoja completa y la pasa al sistema: el papel guarda lo escrito y nadie lo mira hasta el final. En la segunda, repite en voz alta cada dato apenas lo oye, «cafetera, una unidad», y el cliente la corrige al instante si se equivocó. La primera es más rápida; la segunda permite corregir sobre la marcha. Así se diferencian un campo no controlado y uno controlado.

Un **componente controlado** (*controlled component*) es un campo cuyo valor vive en el estado de React. El `<input>` muestra lo que dice el estado (`value={texto}`) y cada tecla pasa por un manejador que actualiza ese estado (`onChange`), lo que provoca un nuevo render. React es la única fuente de verdad: puede validar, transformar o bloquear lo que se escribe mientras se escribe. Un **componente no controlado** (*uncontrolled component*) deja el valor en el DOM, como un formulario HTML de siempre: React le da un valor inicial (`defaultValue`) y lo lee cuando lo necesita, por ejemplo al enviar, con una referencia (`useRef`). No hay un render por tecla.

```
// Controlado: el estado manda y se puede limpiar mientras se escribe.
const [texto, setTexto] = useState("");
const limpio = texto.replace(/\D/g, "");   // solo dígitos: el número de pedido
<input value={limpio} onChange={(e) => setTexto(e.target.value)} />

// No controlado: el navegador guarda el valor; React lo lee al enviar.
const campo = useRef(null);
<input ref={campo} defaultValue="" pattern="\d{5}" required />
// al enviar: campo.current.value
```

El proyecto tiene los dos buscadores de número de pedido en `cap06_formularios/src/componentes/Buscadores.jsx`. El controlado no deja escribir letras y habilita «Buscar» solo con cinco dígitos, porque lo calcula en cada render. El no controlado acepta cualquier tecla y deja la validación al navegador, con `pattern` y `required`, al enviar.

*Diagrama: **Controlado y no controlado, tecla por tecla.** Dos columnas. A la izquierda, controlado: la persona teclea «5», el evento `onChange` llama a `setTexto("5")`, el estado cambia, React vuelve a dibujar el componente y el `<input>` muestra el valor del estado; el ciclo se repite en cada tecla (cinco teclas, cinco renders). A la derecha, no controlado: las cinco teclas quedan en el DOM sin pasar por React (cero renders); al tocar «Buscar», React lee `ref.current.value`. Debajo, una tabla corta: dónde vive el valor (estado de React o DOM), cuándo se valida (en cada tecla o al enviar), renders por tecla (uno o ninguno) y cuándo conviene (formato en vivo, campos que dependen de otros; formularios grandes, archivos).* ([ver el diagrama](https://aaramirez.github.io/frontend/06-formularios.html#06-diagrama-1))

¿Cuál conviene? Los controlados son la forma idiomática de React y la que permite cosas como dar formato en vivo, habilitar un botón según otros campos o mostrar el total del pedido mientras se agregan líneas. Su costo es el render por tecla: en un formulario con cincuenta campos, cada letra puede volver a dibujar todo el formulario si el estado vive arriba. Los no controlados son más rápidos y obligatorios en un caso: `<input type="file">`, cuyo valor solo puede leerse. La respuesta práctica de la mayoría de los equipos es no elegir a mano, sino usar una biblioteca que combine lo mejor de cada uno.

## React Hook Form y los formularios de Angular

**React Hook Form** es la biblioteca de formularios más usada en React, y su idea central es justamente esa combinación: registra los campos como **no controlados**, con referencias, para que escribir no provoque renders, y aun así le da al componente lo que necesita de uno controlado (los valores, los errores, si el formulario se está enviando) a través de su estado de formulario. El formulario de pedido nuevo del proyecto empieza así:

```
const { register, control, handleSubmit, trigger, setError,
  formState: { errors, isSubmitting } } = useForm({
  // las reglas vienen del esquema (sección siguiente)
  resolver: zodResolver(esquemaNuevoPedido),
  defaultValues: {
    clienteId: "", canal: "web", lineas: [{ productoId: "", cantidad: 1 }],
  },
  mode: "onTouched",   // cuándo mostrar errores (sección de los errores)
});
const { fields, append, remove } = useFieldArray({ control, name: "lineas" });

<select {...register("clienteId")}>…</select>
<input type="number" {...register(`lineas.${i}.cantidad`)} />
<form onSubmit={handleSubmit(alEnviar)} noValidate>
```

`register("clienteId")` devuelve las propiedades que el campo necesita (`name`, `ref`, `onChange`, `onBlur`) y se esparcen sobre el `<select>`. Los nombres con puntos (`lineas.0.cantidad`) describen datos anidados, y **`useFieldArray`** maneja las listas de largo variable, como las líneas del pedido: agregar, quitar y reordenar sin perder lo escrito. `handleSubmit` valida todo antes de llamar a `alEnviar` y, si algo falla, pone el foco en el primer campo con error. `noValidate` apaga los globos de validación del navegador para que los mensajes sean los del panel, todos con el mismo estilo; la validación nativa de HTML, con `required`, `min` o `pattern`, está en [Páginas web](https://aaramirez.github.io/paginas-web/temario.html). Hay otras bibliotecas en el mismo espacio, como Formik, muy popular antes de que llegara React Hook Form, y TanStack Form, del mismo grupo que TanStack Query.

Angular resuelve el mismo problema dentro del framework, con el paquete `@angular/forms`, y ofrece dos estilos. Los **formularios basados en plantillas** (*template-driven forms*) declaran todo en el HTML con `ngModel`. Los **formularios reactivos** (*reactive forms*) declaran el modelo del formulario en la clase del componente, con `FormGroup`, `FormControl` y `FormArray`, y la plantilla solo se enlaza. Son el equivalente de `useForm` y `useFieldArray`, y el estilo que la mayoría de los equipos usa en formularios grandes. Angular trae además, en sus versiones recientes, formularios basados en señales (*Signal Forms*), con su propia guía. El proyecto incluye el mismo formulario de pedido con formularios reactivos, como código para leer, en `cap06_formularios/angular/nuevo-pedido.component.ts`:

```
form = this.fb.group({
  clienteId: [null as number | null, [Validators.required]],
  canal: ["web", [Validators.required, Validators.pattern(/^(web|app)$/)]],
  lineas: this.fb.array([this.nuevaLinea()], [Validators.minLength(1)]),
});
nuevaLinea() {
  return this.fb.group({
    productoId: [null as number | null, Validators.required],
    cantidad: [1, [Validators.required, Validators.min(1), Validators.max(20)]],
  });
}
```

La diferencia de fondo no es la sintaxis: en Angular las reglas son **validadores** pegados a cada control, y en el proyecto de React son un **esquema** aparte que el formulario consulta. Angular también admite validar con un esquema externo, pero lo idiomático es lo anterior. El resto del framework, con sus servicios, su inyección de dependencias y sus señales, está en el [capítulo 7](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html).

## Validar con esquemas: Zod

Las reglas del pedido nuevo son pocas: un cliente, un canal que sea `web` o `app`, al menos una línea, y en cada línea un producto y una cantidad entera de 1 a 20. Se podrían escribir como funciones sueltas en cada campo. Pero esas mismas reglas hacen falta en otros lugares: en el formulario de varios pasos, en las pruebas, en el resumen antes de enviar y, como verás en la sección siguiente, del lado del servidor. Un **esquema** (*schema*) las escribe una vez, como un valor de JavaScript que sabe comprobar si un dato tiene cierta forma. **Zod**, la biblioteca de esquemas que trae el proyecto en su versión 4, se presentó en [TypeScript, capítulo 12](https://aaramirez.github.io/typescript/12-punta-a-punta.html), donde también deduce los tipos. Aquí se usa sin tipos, desde JavaScript, en `cap06_formularios/src/esquemas/pedido.js`:

```
import { z } from "zod";

export const esquemaLinea = z.object({
  productoId: z.coerce.number({ error: "Elige un producto." })
    .int().positive("Elige un producto."),
  cantidad: z.coerce.number({ error: "Escribe un número." })
    .int("La cantidad es un número entero.")
    .min(1, "La cantidad mínima es 1.")
    .max(20, "La cantidad máxima es 20 por línea."),
});

export const esquemaNuevoPedido = z.object({
  clienteId: z.coerce.number({ error: "Elige el cliente." })
    .int().positive("Elige el cliente."),
  canal: z.enum(["web", "app"], { error: "Elige el canal: web o app." }),
  lineas: z.array(esquemaLinea).min(1, "Agrega al menos una línea."),
});
```

Tres cosas del esquema conviene notar. Los **mensajes** están en el esquema, en el idioma de la persona y diciendo qué hacer («Elige el cliente»), no qué falló («required»). La **coerción** (`z.coerce.number`) convierte el texto que entrega todo campo de un formulario en número: un `<select>` devuelve `"1042"`, y el pedido que viaja a la API tiene que llevar `1042`. Y el resultado de validar no es solo sí o no: `esquemaNuevoPedido.safeParse(datos)` devuelve los datos ya convertidos o una lista de problemas, cada uno con su ruta (`["lineas", 0, "cantidad"]`) y su mensaje. El **resolutor** (*resolver*) de `@hookform/resolvers` es el puente: traduce esa lista al formato de errores de React Hook Form, campo por campo.

Zod no es la única opción. **Valibot** hace lo mismo con funciones pequeñas que se pueden descartar del paquete final, **Yup** es la biblioteca clásica que usaba Formik y **ArkType** usa una sintaxis parecida a la de los tipos de TypeScript. Zod, Valibot y ArkType implementan **Standard Schema**, una interfaz común que sus autores acordaron para que una herramienta como un resolutor de formularios acepte cualquier esquema sin un adaptador para cada uno.

## Validar en el cliente y en el servidor, siempre en los dos

Con el esquema en el formulario, el panel no deja enviar un pedido con cantidad 25. Es tentador pensar que entonces el servidor ya no necesita revisarlo. Es un error, y de los graves: la validación del cliente **se puede saltar**. Cualquiera puede abrir las herramientas de desarrollador y quitar el `max`, editar la petición antes de reenviarla o escribirla con `curl`, sin abrir el panel. Otra app, la de mañana, puede usar la misma API sin tu esquema. El servidor no tiene forma de saber si la petición pasó por tu formulario.

Por eso cada validación tiene un trabajo distinto:

- La **validación del cliente** es para la persona: responde al instante, sin un viaje por la red, con el mensaje junto al campo. Es una comodidad.
- La **validación del servidor** es para el sistema: es la única que garantiza que a la base no entre un pedido imposible. Es una barrera.
- Y hay reglas que **solo el servidor puede comprobar**, porque dependen de datos que el navegador no tiene o que cambiaron después de cargar la página: si el cliente 9999 existe, si un producto se retiró del catálogo hace un minuto, si quedan unidades. El panel ofrece los productos en una lista, pero entre que la cargó y que Olga toca «Crear», alguien pudo retirar uno.

*Diagrama: **Validar en el cliente y en el servidor.** Tres participantes: la persona, el formulario con el esquema de Zod y la API de pedidos con su propia validación. Arriba, el camino del error que atrapa el cliente: ① la persona escribe cantidad 25 y sale del campo; ② el esquema marca «La cantidad máxima es 20 por línea» junto al campo, y no viaja nada (la línea hacia la API aparece apagada). En el medio, el camino del error que solo atrapa el servidor: ③ con todo válido para el esquema, el formulario manda el `POST` con un producto que se retiró del catálogo; ④ la API responde `422 pedido-invalido` con `detalles: [{"campo": "lineas[1].productoId", "problema": "producto-no-encontrado"}]`; ⑤ el formulario traduce `lineas[1].productoId` a `lineas.1.productoId`, pinta el error en ese campo y le pone el foco. Abajo, en naranja, el atajo: alguien con `curl` o las herramientas de desarrollador salta el formulario y manda cantidad 25 directo a la API, que responde `422` igual. A la derecha, la regla: el cliente ayuda, el servidor decide.* ([ver el diagrama](https://aaramirez.github.io/frontend/06-formularios.html#06-diagrama-2))

Cuando el servidor rechaza, su respuesta tiene que volver a la interfaz igual de bien que un error del cliente. Los lineamientos de referencia ayudan: el `422` trae `detalles`, un problema por campo, con el nombre del campo y un código estable. El formulario convierte cada uno en un error de React Hook Form, en el mismo lugar donde habría aparecido el del esquema:

```
if (e.estado === 422 && e.detalles?.length) {
  for (const d of e.detalles) {
    // "lineas[1].productoId" → "lineas.1.productoId"
    // "producto-no-encontrado" → «Ese producto ya no está en el catálogo.»
    setError(campoDelServidor(d.campo), {
      type: "servidor", message: mensajeDelProblema(d.problema),
    });
  }
}
```

¿Y cómo se garantiza que el cliente y el servidor sigan teniendo las mismas reglas? Cuando el servidor también está escrito en JavaScript (un backend en Node, o las funciones del servidor de Next.js que verás al final del capítulo), la respuesta es literal: **el mismo archivo** de esquema se importa en los dos lados, la idea que TypeScript, capítulo 12, lleva hasta los tipos. La API de Diego no comparte código con el panel: en [Backend y APIs](https://aaramirez.github.io/backend/temario.html) está escrita en Python, y aquí la simula un servidor en Node sin dependencias. Entonces la fuente única no puede ser un archivo; tiene que ser **un contrato que se prueba**. Eso hace `contrato.test.js`: pasa cada caso por el esquema de Zod y por la API simulada, y exige tres cosas. Que el cliente nunca rechace un pedido que el servidor aceptaría (sería una persona bloqueada sin motivo). Que el servidor rechace todo lo que rechaza el cliente (la validación del cliente se puede saltar). Y que solo difieran las reglas que el cliente no puede saber, marcadas como tales. Si mañana Diego sube el máximo a 50 unidades y nadie le avisa a Olga, la prueba falla antes de que un cliente se queje. Con una API descrita en OpenAPI, el mismo papel lo cumplen los esquemas generados desde el contrato ([Backend y APIs, capítulo 15](https://aaramirez.github.io/backend/15-openapi.html)).

> **Laboratorio interactivo: El formulario de nuevo pedido con validación en el cliente y en el servidor: rompe cada regla y mira quién la atrapa**
>
> Un formulario de pedido con el cliente, el canal y una línea. Rompe una regla a mano o con los atajos (cantidad 0, cantidad 25, sin líneas, canal «tienda», un cliente que no existe, un producto retirado) y envía. Mira en dos columnas qué atrapa el esquema del cliente y qué atrapa el servidor, y la respuesta HTTP que vuelve. Apaga la validación del cliente, como si alguien mandara la petición con `curl` o con las herramientas de desarrollador, y mira cómo el servidor atrapa lo mismo. Las reglas son las del esquema y las de la API del proyecto.
>
> Se usa en la página: https://aaramirez.github.io/frontend/06-formularios.html#06-lab-1

### Práctica (en la terminal): Salta el formulario y comprueba que el servidor atrapa lo mismo

Vas a mandar a la API, sin pasar por el formulario, un pedido que rompe tres reglas, y después a correr la prueba de contrato entre el esquema y la API. En una terminal, desde `panel-ejemplo`, levanta la API con `npm run api`. En otra, también desde `panel-ejemplo`:

```
# Windows (PowerShell)
Get-Content cap06_formularios/pedido-malo.json
curl.exe -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap06_formularios/pedido-malo.json"
npx vitest run cap06_formularios/src/contrato.test.js

# macOS y Linux
cat cap06_formularios/pedido-malo.json
curl -i -X POST http://localhost:8000/api/v1/pedidos -H "Content-Type: application/json" -d "@cap06_formularios/pedido-malo.json"
npx vitest run cap06_formularios/src/contrato.test.js
```

1. Lee el pedido malo y adivina cuántos problemas va a encontrar la API.
2. En la respuesta, cuenta los elementos de `detalles` y une cada `campo` con su `problema`.
3. En la salida de las pruebas, busca los dos casos que dicen «solo el servidor lo sabe». Al terminar, detén la API con Ctrl+C.

**Qué observar:** el pedido trae el cliente 9999, el canal «tienda» y una cantidad de 25. La API responde `422` con `pedido-invalido` y tres detalles: `clienteId` con `cliente-no-encontrado`, `lineas[0].cantidad` con `fuera-de-rango` y `canal` con `valor-no-permitido`, más un `traceId`. Node escribe la primera línea como `422 Unprocessable Entity`, el nombre viejo del código; la semántica actual de HTTP ([RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)) lo llama *Unprocessable Content*. La prueba de contrato levanta su propia API en un puerto libre y termina con `Tests 9 passed (9)`: ocho casos que el esquema y la API juzgan igual, salvo el cliente y el producto inexistentes, que solo marca la API, y una prueba de la coerción de texto a número.

## Mostrar errores: cuándo y dónde

Un mensaje de error correcto en el momento equivocado es casi tan malo como no tener mensaje. Si el campo «Cantidad» grita «La cantidad mínima es 1» apenas Olga borra el 1 para escribir un 2, el formulario la está regañando por algo que estaba a punto de hacer bien. Si en cambio solo avisa al tocar «Crear», después de tres pasos, la manda de vuelta a buscar el error. React Hook Form llama **modos** a esas políticas:

- `onSubmit` (el de omisión): valida solo al enviar. Silencioso, pero tardío.
- `onChange`: valida en cada tecla. Inmediato, pero regaña antes de tiempo.
- `onBlur`: valida al salir del campo.
- `onTouched`: valida al salir del campo la primera vez y, desde entonces, en cada cambio. Es el que usa el proyecto.

`onTouched` aplica una idea que circula entre diseñadores de interfaces como «premiar pronto, castigar tarde»: no se marca un error mientras la persona está escribiendo por primera vez, pero una vez marcado, se borra en cuanto lo corrige, sin esperar a que salga del campo. Después del primer intento de enviar, `reValidateMode`, que por omisión es `onChange`, mantiene ese comportamiento en todo el formulario.

*Diagrama: **Cuándo aparece el error, según el modo.** Una línea de tiempo con seis momentos en el campo «Cantidad»: entra al campo, borra el 1 (queda vacío), escribe 25, sale del campo, corrige a 2 y toca «Crear». Cuatro filas, una por modo, con un punto naranja donde se ve el error y uno verde donde desaparece. `onChange`: error ya al borrar (regaña antes de tiempo), sigue con 25, se va al escribir 2. `onSubmit`: ningún error en todo el recorrido (si hubiera dejado el 25, lo vería recién al tocar «Crear», marcado con un círculo punteado). `onBlur`: error al salir con 25, y no se va al escribir 2 hasta volver a salir, al tocar «Crear». `onTouched`, resaltada: error al salir con 25 y se va en cuanto escribe 2. Debajo, «dónde»: el mensaje junto al campo, con `aria-invalid` y `aria-describedby`, y el foco en el primer campo con error al enviar.* ([ver el diagrama](https://aaramirez.github.io/frontend/06-formularios.html#06-diagrama-3))

El **dónde** importa tanto como el cuándo. El mensaje va pegado al campo, debajo, en texto y no solo en color (una persona daltónica no distingue un borde rojo de uno gris). Y tiene que estar conectado para quien usa un lector de pantalla: el campo lleva `aria-invalid="true"` y `aria-describedby` con el `id` del mensaje, así al enfocarlo se oye la etiqueta y el problema. El componente `Campo` del formulario hace esa conexión una vez para todos:

```
function Campo({ id, etiqueta, error, children }) {
  const a11y = {
    id,
    "aria-invalid": error ? "true" : "false",
    "aria-describedby": error ? `${id}-error` : undefined,
  };
  return (
    <div className="campo">
      <label htmlFor={id}>{etiqueta}</label>
      {children(a11y)}
      {error && <p id={`${id}-error`} className="error-campo">{error.message}</p>}
    </div>
  );
}
```

Al enviar con errores, el foco va al primer campo que falla (React Hook Form lo hace solo con `shouldFocusError`), y un error que no es de un campo, como un `503` o un `409`, va en un aviso arriba o abajo del formulario con `role="alert"`, con el `traceId` si el problema es del servidor. La guía de Nielsen Norman Group sobre errores en formularios, en «Para saber más», resume las mismas reglas con ejemplos. Los avisos para lectores de pantalla y el manejo del foco tienen su capítulo, el [9](https://aaramirez.github.io/frontend/09-accesibilidad.html).

## Formularios largos y de varios pasos

Un pedido con cliente, canal, varias líneas y una revisión final cabe en una pantalla, pero en un celular se vuelve una columna interminable, y la persona pierde de vista dónde está. Un **formulario de varios pasos** (*multi-step form* o *wizard*) parte el trabajo en pantallas cortas con un indicador de progreso. El del proyecto tiene tres: «Cliente y canal», «Productos» y «Revisar y crear».

La decisión técnica más importante es que **los tres pasos son un solo formulario**. No son tres formularios que se pasan datos: es un `useForm` con todos los campos, y cada paso solo muestra los suyos. Así, volver atrás no pierde nada, el esquema valida el pedido completo al final y los errores del servidor pueden aparecer en cualquier paso. Para avanzar, el botón «Siguiente» valida solo los campos del paso actual con `trigger`:

```
export const CAMPOS_POR_PASO = [["clienteId", "canal"], ["lineas"], []];

async function siguiente() {
  const ok = await trigger(CAMPOS_POR_PASO[paso], { shouldFocus: true });
  if (ok) setPaso(paso + 1);   // si no, el foco ya está en el error
}
```

*Diagrama: **Un formulario, tres pasos.** Arriba, una sola caja grande, «useForm: un estado para todo el pedido», con los campos agrupados en tres colores: `clienteId` y `canal`; `lineas[]`; nada que llenar en la revisión. Debajo, los tres pasos como pantallas en fila, unidas por flechas «Siguiente» que pasan por un rombo «trigger(campos del paso)»: si falla, la flecha vuelve al mismo paso con el foco en el error. Desde «Revisar y crear» sale el `POST` a la API. Una flecha naranja vuelve desde la respuesta `422` con `lineas[1].productoId` hasta el paso 2, con el texto «el error del servidor te devuelve al paso de ese campo». Al pie, tres reglas: un solo formulario, validar por paso al avanzar, validar todo al enviar.* ([ver el diagrama](https://aaramirez.github.io/frontend/06-formularios.html#06-diagrama-4))

Tres detalles más hacen que un formulario largo no castigue a quien lo llena. El indicador de pasos usa una lista con `aria-current="step"` en el actual, y el título dice «paso 2 de 3», para que se sepa cuánto falta. Si el servidor devuelve un error de un campo de otro paso, el formulario vuelve a ese paso y le pone el foco: la prueba «un 422 del servidor vuelve a su paso y a su campo» lo comprueba. Y un formulario muy largo puede guardar un borrador en `sessionStorage` cada pocos segundos, para que una recarga accidental no borre diez minutos de trabajo; el del pedido es corto y no lo necesita.

## Acciones del servidor y actualizaciones optimistas

React 19, publicado el 5 de diciembre de 2024, convirtió en parte de la biblioteca una idea que antes resolvía cada equipo: las **acciones** (*Actions*), funciones asíncronas que se pasan directo a un formulario (`<form action={crearPedido}>`) y que React ejecuta dentro de una transición, con el estado de «enviando» y los errores manejados por él. Vienen con tres hooks: **`useActionState`**, que guarda el resultado de la última acción; **`useFormStatus`**, que le dice a un botón si su formulario se está enviando; y **`useOptimistic`**, que muestra un estado provisional mientras la acción termina.

Un paso más allá están las **funciones del servidor** (*Server Functions*), que React llamaba *Server Actions* hasta septiembre de 2024: funciones marcadas con la directiva `"use server"` que viven en el servidor y que un formulario llama como si fueran locales; el *metaframework* (Next.js, por ejemplo) arma la petición por debajo. Como la función corre en el servidor, puede usar el mismo esquema de Zod que el formulario, y la fuente única pasa a ser un archivo de verdad. También funcionan sin JavaScript en el navegador, con el envío clásico de HTML. Dónde corre cada parte de una aplicación así está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/14-de-vuelta-al-servidor.html), y Next.js, en el [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html). El panel de Olga es una aplicación que corre en el navegador contra una API REST ajena, así que usa el camino de este capítulo: un `fetch` con el cliente único.

Lo que sí usa es la otra mitad de la idea: la **actualización optimista** (*optimistic update*). En lugar de esperar la respuesta del servidor para mostrar el pedido nuevo en «Pedidos recientes», el panel lo agrega al instante, marcado como provisional («enviando…»), y espera. Si el servidor confirma, cambia la fila provisional por el pedido real, el 60234. Si falla, la quita y explica por qué. Se apuesta a que casi todas las peticiones salen bien, y así la interfaz se siente inmediata aunque la red tarde. Con TanStack Query, la mutación lo hace en tres momentos:

```
return useMutation({
  mutationFn: ({ pedido, clave }) =>
    api.crear(pedido, clave).then((r) => r.data),
  onMutate: async ({ pedido }) => {
    // que una lectura vieja no pise la fila provisional
    await qc.cancelQueries({ queryKey: CLAVE_RECIENTES });
    const antes = qc.getQueryData(CLAVE_RECIENTES);   // la foto, para volver
    const provisional = { pedidoId: "nuevo", estado: "enviando…",
      total: totalLocal(pedido), provisional: true };
    qc.setQueryData(CLAVE_RECIENTES, (lista = []) => [provisional, ...lista]);
    return { antes };
  },
  // si falla, se revierte a la foto
  onError: (_e, _v, ctx) => qc.setQueryData(CLAVE_RECIENTES, ctx?.antes),
  // si sale bien, la fila provisional pasa a ser el pedido real
  onSuccess: (creado) => qc.setQueryData(CLAVE_RECIENTES,
    (l = []) => l.map((p) => (p.provisional ? creado : p))),
  // y al final, la verdad del servidor
  onSettled: () => qc.invalidateQueries({ queryKey: CLAVE_RECIENTES }),
});
```

*Diagrama: **Una actualización optimista que sale bien y una que se revierte.** Tres participantes: el formulario, la caché de TanStack Query con la lista «Pedidos recientes» y la API. Arriba, con la red lenta: ① Olga toca «Crear» y `onMutate` guarda la foto de la lista y agrega la fila provisional «Pedido nuevo (enviando…) · 90.80 USD» en gris; la persona la ve en 0 ms. ② El `POST` viaja con su `Idempotency-Key` y tarda 3 s. ③ La API responde `201` con el pedido 60234; `onSuccess` cambia la fila provisional por la real. ④ `onSettled` vuelve a pedir la lista. Abajo, con la API caída: la misma fila aparece al instante; el cliente reintenta con la misma clave (tres esperas de 2 s); al rendirse, `onError` restaura la foto (la fila provisional se tacha y desaparece) y el formulario muestra «Algo falló de nuestro lado» con el `traceId`. A la derecha, qué no se hace optimista: un pago o algo que no se puede deshacer.* ([ver el diagrama](https://aaramirez.github.io/frontend/06-formularios.html#06-diagrama-5))

No todo merece ser optimista. Funciona bien para lo que casi siempre sale bien y es fácil de deshacer a la vista: marcar un favorito, agregar un comentario, crear un pedido que todavía no cobra nada. No conviene para lo que tiene consecuencias que la persona no debe creer cumplidas antes de tiempo: un pago, una transferencia, borrar algo para siempre. Y una actualización optimista sin idempotencia es una trampa: si el panel reintenta el `POST` mientras la fila provisional está a la vista, sin clave podría terminar creando dos pedidos detrás de una sola fila. Por eso el formulario genera la clave una vez por pedido intentado, la guarda en un `useRef` y la cambia solo cuando el servidor confirmó; si la persona vuelve a tocar «Crear» después de un error, es la misma intención y viaja la misma clave.

> **Laboratorio interactivo: Actualización optimista: crea un pedido con la red lenta o caída y mira cómo se revierte**
>
> Crea el pedido 60234 de Renata y elige la red: normal (0,3 s), lenta (3 s, como `RETRASO_MS=3000`) o caída (cuatro intentos con `Retry-After: 2`, como `FALLAR=100`). Compara la actualización optimista con la pesimista, que espera la respuesta para mostrar algo. Mueve el tiempo o tócalo con «Reproducir» y mira la lista «Pedidos recientes», el botón, el aviso y la línea de tiempo de las peticiones: cuándo ve la persona su pedido, cuánto tiempo mira algo que todavía no es verdad y cuándo se revierte. Simulado, con los tiempos de la API del proyecto.
>
> Se usa en la página: https://aaramirez.github.io/frontend/06-formularios.html#06-lab-2

### Práctica (en la terminal): Mira la fila provisional, y cómo se revierte cuando la API cae

Vas a crear pedidos desde el formulario con la API lenta y después con la API caída. En una terminal, desde `panel-ejemplo`:

```
# Windows (PowerShell)
$env:RETRASO_MS="3000"
npm run api

# macOS y Linux
RETRASO_MS=3000 npm run api
```

En otra, desde `panel-ejemplo`, escribe `npx vite cap06_formularios --config vite.config.js`, abre `http://localhost:5173` y espera a que cargue el catálogo.

1. Llena el formulario con el pedido de Renata (Renata Ortiz, web, una «Cafetera modelo A» y una «Olla modelo E») y toca «Crear pedido». Mira «Pedidos recientes».
2. Sin cerrar la página, detén la API con Ctrl+C y vuelve a levantarla caída: en PowerShell, `Remove-Item Env:RETRASO_MS`, `$env:FALLAR="100"` y `npm run api`; en macOS y Linux, `FALLAR=100 npm run api`.
3. Crea otro pedido igual, con la pestaña **Consola** de las herramientas de desarrollador abierta.
4. Detén todo con Ctrl+C. Para terminar, corre las pruebas del capítulo con `npx vitest run cap06_formularios` y, en PowerShell, borra la variable con `Remove-Item Env:FALLAR`.

**Qué observar:** con la API lenta, la fila «Pedido nuevo (enviando…) · 90.80 USD» aparece en cuanto tocas «Crear», en gris y cursiva, y unos tres segundos después se convierte en «Pedido 60234 · creado · 90.80 USD», mientras el formulario dice «Pedido 60234 creado por 90.80 USD.» y vuelve al paso 1. Con la API caída, la fila provisional aparece igual, pero se queda unos seis segundos: el cliente reintenta el `POST` con la misma clave de idempotencia tres veces, esperando los 2 s que pide `Retry-After` (la consola anota cada reintento con su `503`). Al rendirse, la fila desaparece y el formulario muestra «Algo falló de nuestro lado. No es tu culpa. Si llamas a soporte, dicta este código:» con el `traceId`. Los datos del formulario siguen ahí para volver a intentar. Al reiniciar la API, el pedido 60234 de la primera parte desaparece: los datos viven en memoria. Las pruebas terminan con `Test Files 3 passed (3)` y `Tests 15 passed (15)`.

> **En la práctica.** Las tiendas en línea cuidan sus formularios como cuidan sus precios, porque cada campo de más o cada error mal explicado es una venta que no se cierra. Cuando un equipo rehace el formulario que usa su centro de atención para cargar pedidos telefónicos, las piezas que aparecen son las de este capítulo: un solo esquema con los mensajes en el idioma del equipo, la misma validación repetida en la API, los errores del servidor devueltos a su campo con un código estable y un `traceId` para soporte, y una clave de idempotencia por pedido para que un doble clic durante una llamada no genere dos despachos. La parte optimista se reserva para lo reversible, como agregar una nota al pedido; el cobro espera siempre la confirmación de la pasarela, con el `202` y el seguimiento del capítulo anterior. Las bibliotecas cambian (React Hook Form o TanStack Form, Zod o Valibot), pero la división del trabajo entre el cliente que ayuda y el servidor que decide se repite en todos lados.

## Lo que te llevas

**Un esquema de validación como fuente única, usado en el cliente y en el servidor.** Un campo controlado deja el valor en el estado de React y permite reaccionar a cada tecla; uno no controlado lo deja en el DOM y lo lee al enviar. React Hook Form registra los campos sin renders por tecla y entrega los valores, los errores y el estado del envío; Angular hace lo mismo con sus formularios reactivos. Las reglas viven en un esquema de Zod, con los mensajes en palabras de la persona y la conversión de texto a número, y un resolutor las conecta con el formulario. El cliente valida para ayudar y el servidor valida para decidir, porque el cliente se puede saltar y hay reglas que solo el servidor conoce; sus errores `422` vuelven al campo correcto, y una prueba de contrato impide que las dos validaciones se separen. Los errores aparecen al salir del campo y se van en cuanto se corrigen, pegados al campo y conectados con `aria-describedby`. Un formulario largo se parte en pasos de un solo formulario que valida por paso. Y la actualización optimista muestra el pedido al instante y lo revierte si falla, siempre con una clave de idempotencia por intención. En el capítulo siguiente, el mismo filtro de pedidos en Angular, Vue y Svelte.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un campo controlado y uno no controlado?**
  Respuesta: En el controlado, el valor vive en el estado de React y cada tecla provoca un render; en el no controlado, vive en el DOM y React lo lee cuando lo necesita, con una referencia.
- **¿Por qué React Hook Form registra los campos como no controlados?**
  Respuesta: Para que escribir no provoque un render del formulario en cada tecla, y aun así entregar los valores, los errores y el estado del envío cuando hacen falta.
- **Si el formulario ya valida la cantidad con Zod, ¿por qué la API la vuelve a validar?**
  Respuesta: Porque la validación del cliente se puede saltar (las herramientas de desarrollador, `curl`, otra app), y el servidor es el único que garantiza que no entre un pedido imposible.
- **Da un ejemplo de regla que solo el servidor puede comprobar.**
  Respuesta: Que el cliente o el producto existan: el producto pudo retirarse del catálogo entre que el panel cargó la lista y que se tocó «Crear».
- **¿Qué hace el modo `onTouched` de React Hook Form?**
  Respuesta: Valida al salir del campo la primera vez y, desde entonces, en cada cambio: no regaña mientras se escribe, pero borra el error en cuanto se corrige.
- **¿Por qué una actualización optimista necesita una clave de idempotencia?**
  Respuesta: Porque el cliente puede reintentar el `POST` mientras la fila provisional está a la vista; sin clave, podría crear dos pedidos detrás de una sola fila.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **API de validación de restricciones** del navegador (*Constraint Validation API*) y para qué sirve `setCustomValidity`?
   Pista: busca «Constraint validation API MDN».
2. ¿Qué valores acepta el atributo `autocomplete` de un campo y cómo ayudan a llenar formularios en el celular?
   Pista: busca «autocomplete attribute tokens HTML».
3. ¿Cómo se valida en el cliente algo que depende del servidor, como «¿este número de pedido existe?», sin mandar una petición por cada tecla?
   Pista: busca «async validation debounce react hook form».
4. ¿Qué es un ataque de **falsificación de peticiones entre sitios** (CSRF) y cómo se protegen de él las funciones del servidor de Next.js?
   Pista: busca «Next.js server actions CSRF origin header».
5. ¿Qué es la **mejora progresiva** (*progressive enhancement*) y por qué un formulario con una función del servidor puede funcionar sin JavaScript?
   Pista: busca «progressive enhancement forms server actions».

## Para saber más

### Para saber más

- [useForm](https://react-hook-form.com/docs/useform) · la referencia de React Hook Form, con los modos de validación y el resolutor, en inglés
- [Zod](https://zod.dev) · la documentación de Zod 4: esquemas, coerción, mensajes y safeParse, en inglés
- [Reactive forms](https://angular.dev/guide/forms/reactive-forms) · la guía oficial de los formularios reactivos de Angular, en inglés
- [useOptimistic](https://react.dev/reference/react/useOptimistic) · el hook de React 19 para los estados provisionales, con ejemplos de acciones, en inglés
- [Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates) · la receta de TanStack Query con onMutate, onError y onSettled, en inglés
- [10 Design Guidelines for Reporting Errors in Forms](https://www.nngroup.com/articles/errors-forms-design-guidelines/) · cuándo y dónde mostrar un error, de Nielsen Norman Group, en inglés

---

# Angular, Vue y Svelte comparados

*El panel de pedidos de Tienda Ejemplo está hecho en React, pero el próximo equipo con el que trabaje Olga Montoya puede usar Angular, Vue o Svelte. Este capítulo escribe el mismo filtro de pedidos, un campo para buscar, una lista de estados y el resumen, en los cuatro frameworks, con la misma lógica y los mismos 40 pedidos de la API simulada. Verás qué cambia de verdad (cómo se guarda el estado, cómo se escribe la vista y cómo se entera cada uno de un cambio), qué se queda igual, cuánto pesa cada versión medida en el proyecto y con qué criterios se elige uno.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/07-angular-vue-svelte.html.

## Angular: componentes, servicios, inyección de dependencias y señales

Olga Montoya construyó en los capítulos anteriores un filtro para el panel de pedidos: un campo «Buscar» que encuentra un pedido por su número o por un producto, una lista «Estado» con los seis estados de Tienda Ejemplo y un resumen que dice cuántos pedidos quedan y cuánto suman. Si escribe «59521» aparece el pedido de Renata Ortiz, `entregado`, por 173,70 USD. Ahora la tienda piensa sumar a otro equipo, y Olga quiere saber qué le costaría leer o escribir ese mismo filtro en Angular, Vue o Svelte, los otros tres frameworks que se ven en las ofertas de trabajo.

> **Imagínalo así.** Cuatro cocineros preparan la misma receta. Uno trabaja con una brigada donde cada puesto tiene su función y todo se pide por la ventanilla. Otro tiene una ficha por plato con los ingredientes, el procedimiento y la presentación en una sola hoja. Otro prepara casi todo la noche anterior, de modo que al servir solo calienta. Y otro vuelve a montar el plato entero cada vez que alguien cambia un ingrediente, y después compara con el anterior para mandar solo la diferencia. El plato que llega a la mesa es el mismo; cambia la cocina.

Para que la comparación sea justa, el proyecto `panel-ejemplo` del curso tiene la carpeta `cap07_angular_vue_svelte/` con la lógica del filtro en un archivo sin ningún framework, `comun/filtrar.js`: la función `filtrarPedidos` recibe los pedidos, el estado elegido y el texto buscado, y devuelve los que cumplen; `resumen` arma el texto «2 pedidos · 319.60 USD». Las cuatro versiones importan esas funciones, leen los mismos 40 pedidos (la respuesta de `GET /api/v1/pedidos` de la API simulada, guardada en `comun/pedidos.json`) y usan el mismo CSS. Lo único que cambia es cómo cada framework guarda el estado, deriva la lista y dibuja la pantalla.

*Diagrama: **Un filtro, cuatro archivos.** Una tabla con cuatro columnas (React, Angular, Vue y Svelte) y cinco filas: el archivo, cómo se guarda el estado, cómo se deriva la lista, cómo se escribe la vista y cómo se conecta el campo de texto. React: `FiltroPedidos.jsx`, `useState`, una variable que se recalcula en cada render, JSX y `onChange`. Angular: `filtro-pedidos.ts` más un servicio, `signal()`, `computed()`, una plantilla con `@for` y el par `[value]` y `(input)`. Vue: `FiltroPedidos.vue`, `ref()`, `computed()`, una plantilla con `v-for` y `v-model`. Svelte: `FiltroPedidos.svelte`, la runa `$state`, la runa `$derived`, una plantilla con `{#each}` y `bind:value`. Al pie, una franja común a las cuatro columnas: `filtrarPedidos` y `resumen`, la misma lógica para todas.* ([ver el diagrama](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-diagrama-1))

**Angular** es el framework de Google, reescrito en 2016 a partir de AngularJS. De dónde viene cada idea suya (las plantillas con directivas, la inyección de dependencias y el paso de Zone.js a las señales) está en [Aplicaciones web, cap. 10 «MVC en el cliente y Angular»](https://aaramirez.github.io/aplicaciones-web/10-mvc-en-el-cliente.html). Aquí importa cómo se escribe hoy. La versión vigente es Angular 22, publicada el 3 de junio de 2026; desde ella hay una versión mayor por año, cuando antes eran dos, y Angular 21 (noviembre de 2025) queda con soporte de largo plazo (**LTS**, *Long-Term Support*) hasta junio de 2027. El proyecto del curso usa Angular 21 por una razón práctica que vale la pena conocer: Angular 22 pide Node 22.22.3 o 24.15 en adelante, y el proyecto pide Node 22.18.

En Angular, un **componente** (*component*) es una clase de TypeScript con un **decorador** (*decorator*), `@Component`, que le asigna una etiqueta (`selector`) y una plantilla. Desde Angular 19 los componentes son **independientes** (*standalone*) por defecto: cada uno declara lo que usa, sin los módulos `@NgModule` de las primeras versiones. Así queda el filtro, sin la plantilla, que se ve en la sección «Plantillas frente a JSX»:

```
@Component({ selector: "app-filtro-pedidos", template: `…` })
export class FiltroPedidos {
  private readonly servicio = inject(PedidosService);   // lo entrega el inyector

  readonly estados = ESTADOS;
  readonly texto = signal("");                           // estado: se lee con texto()
  readonly estado = signal("todos");

  readonly visibles = computed(() =>                     // derivado
    filtrarPedidos(this.servicio.pedidos(), { estado: this.estado(), texto: this.texto() }),
  );
  readonly resumenVisible = computed(() => resumen(this.visibles()));
}
```

Lo primero que salta a la vista es que el componente no trae los pedidos: los pide. Los tiene un **servicio** (*service*), una clase marcada con `@Injectable({ providedIn: "root" })` que el **inyector de dependencias** (*dependency injector*) de Angular crea una sola vez y entrega a quien la pida con `inject()`. En el proyecto, `PedidosService` guarda la muestra de pedidos en una señal; en el panel de verdad usaría el `HttpClient` de Angular para pedir `GET /api/v1/pedidos`. La ventaja es la misma que en el servidor: el componente no sabe de dónde salen los datos, y en una prueba se le puede dar un servicio falso sin tocarlo. En React, lo más parecido es el contexto del [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html); en Angular es la forma normal de compartir cualquier cosa entre componentes.

Lo segundo son las **señales** (*signals*). `signal("")` guarda un valor y lleva la cuenta de quién lo lee; `computed()` deriva otro valor y solo se recalcula cuando cambia alguna señal que leyó. Para leer una señal se la llama como función (`texto()`), y para cambiarla se usa `set` o `update`. Con señales, Angular sabe exactamente qué partes de qué plantillas dependen de `visibles` y solo actualiza esas. Las aplicaciones nuevas ya no usan Zone.js (el modo sin zonas, *zoneless*, es el de defecto desde Angular 21), y las entradas de un componente también pueden ser señales, con `input()` en lugar del decorador `@Input`.

*Diagrama: **El filtro en Angular: el inyector, el servicio y las señales.** A la izquierda, el inyector, que crea `PedidosService` una sola vez (un recuadro con la nota «providedIn: root») y lo entrega al componente `FiltroPedidos` por `inject()`. Dentro del componente, dos señales, `texto` y `estado`, y la señal `pedidos` del servicio alimentan con flechas al valor derivado `visibles`, que a su vez alimenta a `resumenVisible`. A la derecha, la plantilla con tres nodos atados a esas señales: el campo de texto (lee `texto` y lo escribe con `(input)`), el párrafo del resumen (lee `resumenVisible`) y el bloque `@for` de la lista (lee `visibles`). Abajo, en gris, lo que hace una prueba: registrar un `PedidosService` falso con el mismo tipo; el componente no cambia.* ([ver el diagrama](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-diagrama-2))

Angular trae más cosas incluidas que los otros tres: enrutador, cliente HTTP, formularios (los del [capítulo 6](https://aaramirez.github.io/frontend/06-formularios.html)), internacionalización, herramientas de pruebas y su propia línea de comandos, `ng`, que crea proyectos, genera componentes y empaqueta con esbuild. Esa es su propuesta: una sola forma oficial de hacer cada cosa, a cambio de más conceptos que aprender al principio.

## Vue: componentes de un solo archivo y la API de composición

**Vue** lo publicó Evan You en febrero de 2014, y junta tres herencias que [Aplicaciones web, cap. 13](https://aaramirez.github.io/aplicaciones-web/13-despues-de-react.html) cuenta en detalle: las plantillas con directivas de AngularJS, el DOM virtual de React y la reactividad automática de Knockout. Evan You es también el autor de Vite, el empaquetador del [capítulo 1](https://aaramirez.github.io/frontend/01-frontend-moderno.html), que nació en 2020 en el mundo de Vue. La versión estable es Vue 3.5 (la 3.5.46 es del 20 de noviembre de 2026); el proyecto fija la 3.5.45.

La pieza que distingue a Vue es el **componente de un solo archivo** (*Single-File Component*, SFC): un archivo `.vue` con tres bloques, la lógica en `<script>`, el marcado en `<template>` y, si hace falta, el estilo en `<style>`. Es la ficha del plato con todo en una hoja. Así queda la lógica del filtro:

```
<script setup>
import { computed, ref } from "vue";
import { ESTADOS, filtrarPedidos, resumen } from "../../comun/filtrar.js";

const props = defineProps({ pedidos: { type: Array, required: true } });

const texto = ref("");          // estado: se lee con .value
const estado = ref("todos");

const visibles = computed(() =>   // derivado
  filtrarPedidos(props.pedidos, { estado: estado.value, texto: texto.value }),
);
</script>
```

Esto es la **API de composición** (*Composition API*), que llegó con Vue 3.0 en septiembre de 2020: un conjunto de funciones que se importan (`ref`, `computed`, `watch`, `onMounted`, `provide` e `inject`) en lugar de declarar el componente como un objeto con secciones fijas (`data`, `computed`, `methods`), que es la **API de opciones** (*Options API*) de Vue 2 y que sigue disponible. El atributo `setup` de `<script setup>`, estable desde Vue 3.2 (agosto de 2021), hace que todo lo que se declara arriba quede disponible en la plantilla sin escribir un `return`. Y `defineProps` declara las props que el componente recibe, como el `({ pedidos })` de la función de React.

`ref("")` es una señal con otro nombre: en el script se lee y se escribe con `.value`, y Vue anota quién la leyó. En la plantilla no hace falta el `.value`: el compilador lo agrega. Vue también tiene `reactive()`, que vuelve reactivo un objeto entero gracias a los `Proxy` de JavaScript, y su propio `provide`/`inject` para pasar datos a un subárbol, la versión de Vue del contexto de React y del inyector de Angular.

Un archivo `.vue` no lo entiende el navegador. El plugin `@vitejs/plugin-vue` le pasa cada SFC al compilador de Vue durante el desarrollo y el empaquetado, y el compilador convierte la plantilla en una **función de dibujo** (*render function*) que produce nodos virtuales. Vue usa DOM virtual, como React, pero un DOM virtual **informado por el compilador**: como la plantilla dice de antemano qué partes nunca cambian (el título, los textos de las etiquetas), el compilador las guarda en una caché la primera vez y marca las partes dinámicas con una señal de qué mirar, así que al comparar árboles Vue salta lo estático. Y como sus `ref` son señales, sabe qué componentes leen qué datos y solo vuelve a dibujar esos.

*Diagrama: **De un archivo `.vue` a la pantalla.** De izquierda a derecha, cinco pasos. ① `FiltroPedidos.vue` con sus tres bloques apilados: `<script setup>`, `<template>` y `<style>`. ② `@vitejs/plugin-vue`, dentro de Vite, separa los bloques. ③ El compilador de Vue convierte el `<template>` en una función de dibujo y marca lo estático (el título y las etiquetas, en gris) y lo dinámico (el campo, el resumen y la lista, en color). ④ El paquete que baja el navegador: el código del componente más el tiempo de ejecución de Vue (reactividad y DOM virtual). ⑤ En el navegador, al escribir en «Buscar», cambia `texto`, se recalcula `visibles` y la función de dibujo compara solo los nodos dinámicos. Debajo de la flecha entre ④ y ⑤, una nota: «el modo Vapor, en Vue 3.6, compila sin DOM virtual».* ([ver el diagrama](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-diagrama-3))

El ecosistema oficial de Vue es más chico que el de React pero más coordinado: Vue Router para las rutas, Pinia para el estado global (el lugar que en React ocupan Zustand o Redux, del [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html)) y Nuxt como *metaframework*, el equivalente de Next.js. Vue 3.6, que en diciembre de 2026 todavía está como versión candidata (*release candidate*), trae el **modo Vapor** (*Vapor Mode*): una forma opcional de compilar los componentes sin DOM virtual, con actualizaciones directas a cada nodo, como hace Svelte.

## Svelte: un compilador y las runas

**Svelte** lo publicó Rich Harris en noviembre de 2016 con una pregunta: si un compilador ve la plantilla completa, sabe de antemano qué nodo depende de qué variable, así que puede generar el código que actualiza exactamente ese nodo. No necesita un DOM virtual ni comparar árboles en el navegador, porque el trabajo de averiguar qué cambia se hizo antes, al empaquetar. Es el cocinero que prepara todo la noche anterior.

Svelte 5, publicado el 22 de octubre de 2024, cambió la forma de declarar la reactividad con las **runas** (*runes*): símbolos que empiezan con `$` y que el compilador reconoce. La versión de diciembre de 2026 es la 5.60; el proyecto fija la 5.57.3, publicada en octubre de 2026. El filtro queda así:

```
<script>
  import { ESTADOS, filtrarPedidos, resumen } from "../../comun/filtrar.js";

  let { pedidos } = $props();

  let texto = $state("");          // estado: una variable común
  let estado = $state("todos");

  const visibles = $derived(filtrarPedidos(pedidos, { estado, texto }));
</script>
```

Es el más corto de los cuatro, y se lee casi como JavaScript sin framework. `$state` declara una variable reactiva que se lee y se escribe sin `.value` ni paréntesis; `$derived` declara un valor que se recalcula cuando cambia lo que usa; `$props` recibe las props; y `$effect`, que el filtro no necesita, ejecuta código cuando cambian sus dependencias, como el `useEffect` de React. Por dentro, las runas son señales: el compilador convierte `let texto = $state("")` en una señal y cada lectura de `texto` en una lectura que anota dependencias. El programador escribe variables; el compilador escribe las señales.

Antes de Svelte 5, la reactividad la decidía el compilador mirando las asignaciones (`let` era reactivo dentro de un componente y `$:` marcaba los valores derivados), lo que funcionaba en un componente pero no fuera de él. Las runas también funcionan en archivos `.svelte.js`, así que la lógica reactiva se puede sacar del componente y reutilizar, como un hook propio de React.

*Diagrama: **Svelte: el trabajo se hace al empaquetar.** Dos franjas horizontales. Arriba, «al empaquetar (en tu máquina)»: ① `FiltroPedidos.svelte` entra a ② `@sveltejs/vite-plugin-svelte`, que llama al compilador de Svelte; ③ el compilador lee las runas y la plantilla y produce JavaScript que crea los nodos una vez y ata cada texto dinámico a la señal que lee (dibujado como tres hilos: el campo con `texto`, el resumen con `visibles` y el bloque `{#each}` con `visibles`). Abajo, «en el navegador»: ④ se escribe una letra en «Buscar»; ⑤ cambia la señal `texto`; ⑥ se recalcula `visibles`; ⑦ se actualizan solo el texto del resumen y las filas que entran o salen del bloque `{#each}`. A la derecha, una nota: «sin DOM virtual y con un tiempo de ejecución pequeño: el paquete del filtro pesa 43,4 kB».* ([ver el diagrama](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-diagrama-4))

El ecosistema gira alrededor de **SvelteKit**, su *metaframework*, con rutas, carga de datos y renderizado en el servidor (dónde se renderiza, y qué son SSR, SSG e islas, está en [Aplicaciones web, cap. 14 «De vuelta al servidor»](https://aaramirez.github.io/aplicaciones-web/14-de-vuelta-al-servidor.html)). Es el más chico de los cuatro en bibliotecas de terceros y en ofertas de trabajo.

### Práctica (en el navegador): Lo que generan los compiladores de Vue y de Svelte

Vas a pegar una versión reducida del filtro en las áreas de pruebas (*playgrounds*) oficiales de Vue y de Svelte, que corren en el navegador sin instalar nada ni registrarte, y a mirar el JavaScript que produce cada compilador.

1. Abre [play.vuejs.org](https://play.vuejs.org/). Reemplaza el contenido de `App.vue` por este componente:

```
<script setup>
import { ref, computed } from 'vue'
const pedidos = [
  { pedidoId: 59521, estado: 'entregado', total: '173.70' },
  { pedidoId: 59530, estado: 'pagado', total: '48.90' },
  { pedidoId: 59536, estado: 'creado', total: '111.70' }
]
const texto = ref('')
const visibles = computed(() => pedidos.filter(p => String(p.pedidoId).includes(texto.value)))
</script>

<template>
  <h1>Pedidos</h1>
  <input v-model="texto" placeholder="Número">
  <p>{{ visibles.length }} pedidos</p>
  <ul><li v-for="p in visibles" :key="p.pedidoId">{{ p.pedidoId }} · {{ p.estado }}</li></ul>
</template>
```

2. Escribe «595» y después «5953» en la vista previa. Luego abre la pestaña **JS** del panel de salida, busca la función que devuelve `setup` y, dentro, la línea del `h1` y los comentarios en mayúsculas que acompañan a los números (`/* TEXT */`, `/* CACHED */`).
3. Abre [svelte.dev/playground](https://svelte.dev/playground). Reemplaza el contenido de `App.svelte` por la versión de Svelte:

```
<script>
  const pedidos = [
    { pedidoId: 59521, estado: 'entregado', total: '173.70' },
    { pedidoId: 59530, estado: 'pagado', total: '48.90' },
    { pedidoId: 59536, estado: 'creado', total: '111.70' }
  ];
  let texto = $state('');
  const visibles = $derived(pedidos.filter(p => String(p.pedidoId).includes(texto)));
</script>

<h1>Pedidos</h1>
<input bind:value={texto} placeholder="Número">
<p>{visibles.length} pedidos</p>
<ul>{#each visibles as p (p.pedidoId)}<li>{p.pedidoId} · {p.estado}</li>{/each}</ul>
```

4. Prueba el filtro en el resultado y abre la pestaña **JS output**. Busca `$.state`, `$.derived`, `$.get`, `$.template_effect` y `$.each`.

**Qué observar:** en Vue, el título se crea una sola vez y se guarda en `_cache`, con la marca `-1 /* CACHED */`: el compilador sabe que nunca cambia. El párrafo lleva `1 /* TEXT */` y cada fila también: es una marca (*patch flag*) que le dice al DOM virtual que solo mire el texto, y la lista lleva `128 /* KEYED_FRAGMENT */` porque tiene claves. En Svelte no hay función de dibujo ni nodos virtuales: la plantilla se convirtió en un trozo de HTML (`$.from_html`) que se clona una vez, `texto` se volvió `$.state('')`, cada lectura es un `$.get(texto)` y cada texto dinámico quedó dentro de un `$.template_effect` que solo vuelve a correr cuando cambian las señales que lee. Así se compila con Vue 3.5 y Svelte 5.57; los nombres del código generado cambian entre versiones, y si no los encuentras, busca dónde aparece la palabra `texto`.

## Plantillas frente a JSX

Hasta aquí faltaba la vista. React la escribe con **JSX** (*JavaScript XML*), una extensión de la sintaxis de JavaScript en la que el marcado es una expresión más: el compilador la convierte en llamadas a funciones que crean elementos, como contó [Aplicaciones web, cap. 12 «React y el DOM virtual»](https://aaramirez.github.io/aplicaciones-web/12-react.html). Angular, Vue y Svelte usan **plantillas** (*templates*): HTML con una sintaxis extra para los datos, las condiciones y las repeticiones, que el compilador del framework entiende. La misma lista de pedidos en los cuatro:

```
// React (JSX): un map de JavaScript y la prop key
{visibles.map((p) => (
  <li key={p.pedidoId}><span>{p.pedidoId}</span><span className="estado">{p.estado}</span></li>
))}
```

```
@for (p of visibles(); track p.pedidoId) {
  <li><span>{{ p.pedidoId }}</span><span class="estado">{{ p.estado }}</span></li>
}

<li v-for="p in visibles" :key="p.pedidoId"><span>{{ p.pedidoId }}</span><span class="estado">{{ p.estado }}</span></li>

{#each visibles as p (p.pedidoId)}
  <li><span>{p.pedidoId}</span><span class="estado">{p.estado}</span></li>
{/each}
```

Los cuatro piden una **clave** (*key*) que identifique cada fila, por la misma razón del [capítulo 2](https://aaramirez.github.io/frontend/02-componentes.html): sin ella, el framework no sabe si el pedido que ahora está segundo es el mismo que antes estaba tercero. Angular la exige: su bloque `@for`, que existe desde Angular 17 (noviembre de 2023) y reemplazó a la directiva `*ngFor`, no compila sin `track`.

Lo que cambia es cómo se escribe cada cosa. En el campo de texto, React necesita el par `value` y `onChange`; Angular escribe el dato que baja entre corchetes y el evento que sube entre paréntesis (`[value]="texto()"` y `(input)="…"`); Vue y Svelte tienen un **enlace bidireccional** (*two-way binding*) declarativo, `v-model="texto"` y `bind:value={texto}`, que hace las dos cosas. Angular también lo tiene con `[(ngModel)]`, la «banana en una caja», si se importa su módulo de formularios. Abajo de la sintaxis, los cuatro mantienen el flujo en un solo sentido: el dato baja del estado a la vista y el evento sube de la vista al estado.

|  | React (JSX) | Angular | Vue | Svelte |
|---|---|---|---|---|
| Mostrar un dato | `{p.total}` | `{{ p.total }}` | `{{ p.total }}` | `{p.total}` |
| Atributo dinámico | `value={texto}` | `[value]="texto()"` | `:value="texto"` | `value={texto}` |
| Evento | `onChange={…}` | `(input)="…"` | `@input="…"` | `oninput={…}` |
| Enlace en los dos sentidos | no tiene | `[(ngModel)]` | `v-model` | `bind:value` |
| Condición | `{x && <p/>}` o `? :` | `@if (x) { }` | `v-if="x"` | `{#if x}…{/if}` |
| Repetición | `.map()` con `key` | `@for` con `track` | `v-for` con `:key` | `{#each}` con `(clave)` |

¿Cuál es mejor? Cada uno compra algo distinto. JSX es JavaScript: cualquier cosa que se puede hacer con funciones, variables y `map` se puede hacer en la vista, y TypeScript la revisa sin herramientas extra. Las plantillas son más limitadas a propósito, y esa limitación es la que deja al compilador analizarlas: saber qué es estático, qué depende de qué señal y qué nodos crear. También se leen más cerca del HTML, lo que ayuda a quien llega desde [Páginas web](https://aaramirez.github.io/paginas-web/temario.html). Para revisar los tipos dentro de una plantilla, cada framework trae su herramienta: Angular con su compilador en modo estricto (`strictTemplates`), Vue con `vue-tsc` y Svelte con `svelte-check`. Vue, además, acepta JSX si alguien lo prefiere.

## Reactividad: DOM virtual frente a señales. El origen de cada idea está en Aplicaciones web

Queda la diferencia más profunda: qué pasa cuando Olga escribe una letra en «Buscar». La historia de las dos ideas, el DOM virtual de React (2013) y las señales que vienen de los observables de Knockout (2010), está en [Aplicaciones web, cap. 12](https://aaramirez.github.io/aplicaciones-web/12-react.html) y [cap. 13 «Después de React»](https://aaramirez.github.io/aplicaciones-web/13-despues-de-react.html), con un laboratorio que cuenta el trabajo de cada una en una lista de mil tareas. Aquí se ve en el filtro.

**En React**, `setTexto("o")` marca el componente para un nuevo render. React vuelve a ejecutar la función `FiltroPedidos` entera: recalcula `visibles` con `filtrarPedidos`, arma de nuevo el árbol de elementos (el título, las etiquetas, los siete `<option>` y cinco elementos por cada pedido visible) y lo compara con el anterior para descubrir qué cambió: unas filas que salen y el texto del resumen. Solo eso toca en el DOM real. El trabajo de comparar crece con el tamaño de lo que el componente dibuja, aunque cambie poco. El compilador de React, estable desde su versión 1.0 de octubre de 2025, agrega memorizaciones solo para saltar partes que no cambiaron, sin abandonar el modelo de «volver a describir todo».

**Con señales**, `texto` sabe quién la lee. Al cambiar, avisa a `visibles`, que se recalcula, y `visibles` avisa a los dos lugares de la pantalla que dependen de ella: el texto del resumen y el bloque de la lista, que agrega o quita filas según su clave. El título, las etiquetas y la lista de estados no se ejecutan ni se comparan, porque no leen `texto`. Así funcionan Angular con sus señales y Svelte con sus runas. Vue está en el medio: sus `ref` son señales, así que sabe que solo `FiltroPedidos` depende de `texto`, pero dentro de ese componente vuelve a ejecutar la función de dibujo y compara, con la ayuda del compilador, solo los nodos dinámicos.

*Diagrama: **Escribir una letra en «Buscar»: DOM virtual y señales.** Dos columnas. Izquierda, «DOM virtual (React)»: ① `setTexto` → ② se vuelve a ejecutar `FiltroPedidos` → ③ se crea un árbol nuevo con todos los nodos (título, etiquetas, siete opciones y cinco nodos por pedido visible), dibujado como un árbol completo en color → ④ se compara con el árbol anterior, nodo por nodo → ⑤ se escriben en el DOM las filas que salen y el texto del resumen. Derecha, «señales (Angular y Svelte; Vue a nivel de componente)»: ① la señal `texto` cambia → ② se recalcula `visibles` → ③ se avisa solo a sus dos lectores, el resumen y el bloque de la lista; el resto del árbol, en gris, no se ejecuta → ④ las mismas escrituras en el DOM. Abajo, una franja común: «las escrituras en el DOM son las mismas en los cuatro; cambia el trabajo para encontrarlas».* ([ver el diagrama](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-diagrama-5))

Para el filtro del panel, con 40 pedidos, la diferencia no se nota: los cuatro responden al instante. Se nota en pantallas con miles de nodos que cambian seguido (una tabla de pedidos que se actualiza en vivo, un tablero) y en el tamaño del paquete, porque un framework que compila más necesita menos código en el navegador. El [capítulo 10](https://aaramirez.github.io/frontend/10-rendimiento.html) muestra cómo se mide eso con las Core Web Vitals, que es lo que importa al final: lo que siente la persona, no el número de comparaciones.

> **Laboratorio interactivo: Cuatro implementaciones lado a lado: el mismo filtro de pedidos en React, Angular, Vue y Svelte**
>
> Escribe en «Buscar» o elige un estado: el filtro funciona con los 40 pedidos del proyecto. Elige un framework para ver su código y toca «Estado», «Derivado», «Vista» o «Evento» para resaltar dónde está cada concepto en los cuatro. Debajo, el trabajo que hace cada framework por tu último cambio (componentes ejecutados, nodos virtuales, comparaciones, valores derivados y escrituras en el DOM, según un modelo simplificado del laboratorio) y el tamaño del paquete de cada versión, medido en el proyecto el 2 de diciembre de 2026.
>
> Los 40 pedidos son los de la API simulada del proyecto. El filtro es uno solo; lo que cambia abajo es cómo lo escribe y lo actualiza cada framework.
>
> Barra clara: JavaScript minificado; barra oscura: el mismo archivo con gzip. Medido el 2 de diciembre de 2026 con React 19.3.1, Angular 21.2.26, Vue 3.5.45 y Svelte 5.57.3; incluye los 7,1 kB de los pedidos.
>
> Se usa en la página: https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-lab-1

## Cómo elegir: equipo, tamaño del proyecto y ecosistema

Con el filtro escrito cuatro veces, se ve lo que [Aplicaciones web, cap. 13](https://aaramirez.github.io/aplicaciones-web/13-despues-de-react.html) anunciaba: los cuatro comparten casi todo. Componentes que reciben props y se componen, un estado del que se deriva la vista, claves para las listas, el flujo en un solo sentido y alguna forma de reactividad. Cambian la sintaxis, cuánto viene incluido y el mecanismo para enterarse de los cambios. Quien entendió el filtro en React lee el de Svelte en minutos; lo que lleva más tiempo es el ecosistema de cada uno.

Los tamaños del paquete de producción, medidos en el proyecto con `npx vite build` (React, Vue y Svelte) y `ng build` (Angular), son un dato más para la decisión, no el único:

| Framework (versión del proyecto) | JavaScript minificado | Con gzip |
|---|---|---|
| React 19.3.1 | 226,9 kB | 69,4 kB |
| Angular 21.2.26 | 112,5 kB | 36,7 kB |
| Vue 3.5.45 | 74,0 kB | 27,3 kB |
| Svelte 5.57.3 | 43,4 kB | 15,7 kB |

Medido el 2 de diciembre de 2026 en Windows; la columna «con gzip» comprime los cuatro archivos de la misma forma (gzip de nivel 6), y los cuatro incluyen los 7,1 kB de la muestra de pedidos. Ojo con leer de más: es un componente diminuto, así que casi todo es el framework. En una aplicación de cien pantallas, el código propio pesa más que el framework, la división de código del [capítulo 10](https://aaramirez.github.io/frontend/10-rendimiento.html) carga cada pantalla cuando hace falta y las diferencias se achican. React pesa más aquí porque `react-dom` trae todo su sistema de reconciliación y de prioridades.

*Diagrama: **Un mapa para elegir framework.** Arriba, la pregunta «¿hay un equipo y un código que ya existen?»; si la respuesta es sí, la rama lleva a «el que ya usan: cambiar de framework casi nunca se paga solo». Si no, la segunda pregunta es «¿qué pesa más?», con tres ramas. «Contratar y tener bibliotecas para todo»: React (con Next.js si hace falta servidor). «Una aplicación grande con un equipo grande que quiere una sola forma de hacer cada cosa»: Angular. «Una curva de aprendizaje suave y plantillas cercanas al HTML»: Vue (con Nuxt). «El menor JavaScript posible en el navegador»: Svelte (con SvelteKit). Al pie, una nota común a todas las ramas: «los conceptos se transfieren; la sintaxis se aprende en días».* ([ver el diagrama](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html#07-diagrama-6))

Tres criterios ordenan la decisión mejor que una tabla de velocidades:

1. **El equipo.** Lo que el equipo ya sabe, y lo que se consigue en el mercado de trabajo de tu ciudad, pesa más que cualquier diferencia técnica. React tiene la mayor cantidad de gente y de bibliotecas; Angular es fuerte en empresas grandes y en equipos que vienen de Java o de C#, porque sus servicios e inyección les resultan familiares; Vue y Svelte se aprenden rápido.
2. **El tamaño y la vida del proyecto.** Un proyecto grande, con muchos equipos y años por delante, agradece las convenciones de Angular: todos los proyectos se parecen y las actualizaciones vienen con migraciones automáticas (`ng update`). React deja más decisiones al equipo (qué enrutador, qué estado, qué formularios), lo que da libertad y exige acordar una forma recomendada, como la del [capítulo 12](https://aaramirez.github.io/frontend/12-patrones.html). Para un sitio con poca interactividad, quizás no haga falta ninguno de los cuatro, como discute Aplicaciones web.
3. **El ecosistema.** Bibliotecas de componentes, herramientas de pruebas, documentación en tu idioma, soporte de largo plazo. Angular publica su calendario de soporte; React no tiene versiones LTS, pero cambia con cuidado; Vue y Svelte dependen de equipos más chicos y muy activos.

> **En la práctica.** **Un panel en React, un portal en Angular.** En una tienda en línea como Tienda Ejemplo es común que convivan frameworks: el panel de atención lo empezó un equipo que sabía React, y el portal de proveedores lo hizo otro equipo, años antes, en Angular. Nadie reescribe uno para igualarlo con el otro, porque la reescritura cuesta meses y no le agrega nada a quien usa la pantalla. Lo que sí se comparte es lo que está debajo de los frameworks: la API REST con sus lineamientos, el contrato de errores con `traceId`, los tokens de diseño del [capítulo 8](https://aaramirez.github.io/frontend/08-estilos.html) para que los dos se vean iguales y, a veces, componentes escritos como Web Components, que funcionan en los dos. Quien pasa de un equipo al otro tarda unos días en leer el código ajeno, y la mayor parte de ese tiempo se va en aprender las bibliotecas del otro lado, no el framework.

### Práctica (en la terminal): El mismo filtro en cuatro frameworks: correrlo y medir el paquete

Vas a correr las pruebas y la versión de React del filtro, y a armar su paquete de producción. Si quieres, armas también las versiones de Vue, Svelte y Angular, que son proyectos aparte con su propio `package.json` y que se instalan solo si los pides. Necesitas Node 22.18 o más nuevo y el proyecto `panel-ejemplo`; si ya lo tienes instalado de un capítulo anterior, empieza por la línea de `npx vitest`.

```
# Windows (PowerShell)
curl.exe -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
tar -xf panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap07_angular_vue_svelte
npx vite build cap07_angular_vue_svelte --config vite.config.js

# macOS y Linux
curl -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
unzip panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap07_angular_vue_svelte
npx vite build cap07_angular_vue_svelte --config vite.config.js
```

Para las versiones opcionales de Vue y Svelte (cada una baja unos 55 MB) y la de Angular (unos 220 MB), desde la misma carpeta:

```
npm install --prefix cap07_angular_vue_svelte/vue
npx vite build cap07_angular_vue_svelte/vue
npm install --prefix cap07_angular_vue_svelte/svelte
npx vite build cap07_angular_vue_svelte/svelte
npm install --prefix cap07_angular_vue_svelte/angular
npm run build --prefix cap07_angular_vue_svelte/angular
```

1. Las pruebas deberían terminar con `Tests 9 passed (9)`: seis de la lógica común y tres del componente de React.
2. Anota la línea del archivo `.js` de cada paquete. Para verlas en el navegador, `npx vite cap07_angular_vue_svelte --config vite.config.js`, `npx vite cap07_angular_vue_svelte/vue`, `npx vite cap07_angular_vue_svelte/svelte` o `npm start --prefix cap07_angular_vue_svelte/angular` (los proyectos aparte usan su propio `vite.config.js`, por eso no llevan `--config`); escribe «parlante» y elige `pagado`.
3. Abre `comun/filtrar.js` y los cuatro componentes (`src/FiltroPedidos.jsx`, `angular/src/app/filtro-pedidos.ts`, `vue/src/FiltroPedidos.vue` y `svelte/src/FiltroPedidos.svelte`) y busca en cada uno dónde se declara el estado.
4. Al terminar, borra los `node_modules` de las versiones opcionales con los comandos del `README.md` de la carpeta.

**Qué observar:** el paquete de React mide `226.91 kB` (Vite estima `70.13 kB` con gzip), el de Vue `73.97 kB`, el de Svelte `43.39 kB` y el de Angular `112.50 kB`; Angular estima la compresión con otro método (`32.90 kB`), por eso la tabla de la sección compara los cuatro con gzip medido igual. En el navegador, con «parlante» y `pagado`, las cuatro versiones muestran `2 pedidos · 319.60 USD`: los pedidos 59528 y 59511. La lógica de `filtrar.js` no se tocó para ninguno: lo que cambió entre frameworks fueron unas veinte líneas de cada componente.

## Lo que te llevas

**Los frameworks cambian; los conceptos (componentes, estado, reactividad) se transfieren.** El mismo filtro de pedidos se escribe en React, Angular, Vue y Svelte con la misma lógica y los mismos datos, y lo que cambia cabe en una tabla. Angular trae todo incluido: componentes independientes con plantillas, servicios que entrega su inyector y señales (`signal`, `computed`) que avisan solo a quien depende de ellas, sin Zone.js. Vue junta la lógica, la plantilla y el estilo en un componente de un solo archivo, con la API de composición (`ref`, `computed`) y un DOM virtual que su compilador ayuda a recorrer. Svelte hace el trabajo al empaquetar: sus runas (`$state`, `$derived`) son señales que el compilador escribe por ti, sin DOM virtual en el navegador. JSX es JavaScript con todo su poder; las plantillas son más limitadas y por eso el compilador puede analizarlas. React vuelve a describir y compara; las señales avisan solo a quien leyó; las escrituras en el DOM son las mismas. Se elige por el equipo, el tamaño y la vida del proyecto y el ecosistema, y la diferencia de tamaño del paquete, que en el filtro va de 43 a 227 kB, se achica en una aplicación grande. En el capítulo siguiente, el panel se viste: estilos, tokens de diseño y modo oscuro.

## Pruébate

### Pruébate

- **¿Por qué el componente de Angular no crea su `PedidosService` con `new`?**
  Respuesta: Porque lo pide con `inject()` y el inyector se lo entrega ya creado, uno solo para toda la aplicación (`providedIn: "root"`). Así el componente no depende de cómo se construye el servicio, y en una prueba se le puede dar uno falso sin cambiar el componente.
- **En Vue se escribe `texto.value` en el script pero `texto` en la plantilla. ¿Por qué?**
  Respuesta: Porque `ref` es una señal envuelta en un objeto y en JavaScript hay que pedir su valor con `.value` para que Vue anote quién la lee. En la plantilla, el compilador agrega el `.value` solo.
- **¿Qué hace el compilador de Svelte con `let texto = $state("")`?**
  Respuesta: La convierte en una señal: cada lectura de `texto` anota dependencias y cada asignación avisa a quien la leyó. El programador escribe una variable común y el compilador genera el código reactivo.
- **¿Qué gana una plantilla frente a JSX y qué pierde?**
  Respuesta: Gana que el compilador puede analizarla de antemano (qué es estático, qué depende de qué dato) y que se lee cerca del HTML. Pierde la libertad de usar cualquier expresión de JavaScript en la vista, que JSX sí tiene.
- **Al escribir una letra en «Buscar», ¿hace React más escrituras en el DOM que Svelte?**
  Respuesta: No. Las escrituras son las mismas (las filas que salen o entran y el texto del resumen). Lo que cambia es el trabajo para encontrarlas: React vuelve a ejecutar el componente y compara árboles; Svelte solo ejecuta lo que depende de `texto`.
- **Según la tabla del capítulo, el paquete de Svelte pesa la quinta parte del de React. ¿Basta eso para elegir Svelte en una aplicación grande?**
  Respuesta: No. En un componente diminuto casi todo es el framework; en una aplicación grande pesa más el código propio y la división de código reparte la carga. El equipo, la vida del proyecto y el ecosistema suelen pesar más.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Zone.js y qué parches les aplicaba a las API asíncronas del navegador para que Angular supiera cuándo revisar la pantalla?
   Pista: busca «Zone.js monkey patching setTimeout Angular».
2. ¿Qué son las *patch flags* y el *block tree* del compilador de Vue, y cómo reducen el trabajo de comparar árboles?
   Pista: busca «Vue rendering mechanism compiler-informed virtual DOM».
3. ¿Qué es la *hidratación* (*hydration*) y en qué se diferencia la de Angular, la de Nuxt y la de SvelteKit?
   Pista: busca «incremental hydration Angular» y «SvelteKit hydration».
4. ¿Qué es Solid y por qué se dice que llegó al mismo lugar que Svelte 5 por otro camino?
   Pista: busca «SolidJS fine-grained reactivity JSX compiled».
5. ¿Qué propone la propuesta de señales del comité TC39 y en qué etapa está hoy?
   Pista: busca «TC39 proposal signals».

## Para saber más

### Para saber más

- [Signals](https://angular.dev/guide/signals) · la guía oficial de las señales de Angular: signal, computed, effect y cómo se leen en la plantilla, en inglés
- [Dependency injection in Angular](https://angular.dev/guide/di) · servicios, inject() y los proveedores, en la documentación oficial, en inglés
- [Single-File Components](https://vuejs.org/guide/scaling-up/sfc.html) · qué es un SFC de Vue, cómo se compila y por qué separa por responsabilidad y no por tipo de archivo, en inglés
- [What are runes?](https://svelte.dev/docs/svelte/what-are-runes) · la documentación de Svelte 5 sobre las runas $state, $derived y $effect, en inglés
- [Angular versioning and releases](https://angular.dev/reference/releases) · el calendario de versiones y de soporte de Angular, con las fechas de cada versión vigente, en inglés

---

# Estilos y sistemas de diseño

*El panel de pedidos de Tienda Ejemplo ya tiene decenas de componentes, y dos equipos acaban de descubrir que los dos llamaron .boton a su botón: el que se importó último ganó y el otro cambió de aspecto sin que nadie lo tocara. Este capítulo recorre las formas de dar estilo a una aplicación entera, del CSS global a CSS Modules, Tailwind y CSS-in-JS, con lo que pesa cada una medido en el proyecto, y termina en lo que mantiene coherente una interfaz grande: los tokens de diseño, el modo oscuro, los sistemas de diseño y un catálogo de componentes como Storybook.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/08-estilos.html.

## El problema: CSS global en una aplicación con cientos de componentes

El panel de pedidos de Tienda Ejemplo empezó con un archivo de estilos y una pantalla. Hoy tiene la lista con su filtro, el detalle de un pedido, el formulario de pedido nuevo y la cancelación, y pronto lo va a usar todo el equipo de atención de la tienda. Olga Montoya escribió el botón discreto de cada fila de la tabla con la clase `.boton`. Meses después, otra persona hizo el botón grande del formulario y, sin saberlo, también lo llamó `.boton`. Un lunes, los botones «Ver» de la tabla amanecieron azules y enormes.

> **Imagínalo así.** En la heladera compartida de una oficina, cada uno marca su botella de leche con la palabra «leche». Mientras son tres personas, alcanza. Cuando son cincuenta, alguien se toma la leche de otro, y nadie se anima a tirar la botella vieja del fondo porque no sabe de quién es. La solución no es pedir más cuidado: es que cada botella lleve el nombre de su dueño, o que cada uno tenga su propio estante.

El problema está en la naturaleza de CSS: todas las reglas viven en un único espacio de nombres, el documento entero. Un selector `.boton` se aplica a cualquier elemento con esa clase, venga de donde venga. Cuando dos reglas tienen la misma **especificidad** (*specificity*), gana la que aparece después, y en una aplicación empaquetada «después» depende del orden en que se importaron los archivos. Cómo decide el navegador entre reglas que chocan, y qué es la cascada, está en [Páginas web](https://aaramirez.github.io/paginas-web/temario.html). Aquí importa lo que pasa cuando hay cientos de componentes y varias personas escribiendo CSS a la vez. El proyecto `panel-ejemplo` reproduce el caso en `cap08_estilos/`:

```
/* src/global/tabla.css (equipo A) */
.boton {
  background: transparent;
  border: 1px solid var(--color-borde);
  padding: 2px 8px;
}

/* src/global/formulario.css (equipo B, meses después) */
.boton {
  background: var(--color-accion);
  border: 0;
  padding: 10px 20px;
  font-size: 1.1rem;
}
```

`App.jsx` importa primero `tabla.css` y después `formulario.css`, así que los dos botones salen con el estilo del formulario. Y ese choque es solo el síntoma más visible. Con CSS global aparecen otros tres: la **guerra de especificidad**, en la que cada arreglo agrega un selector más largo o un `!important` para ganarle al anterior; el **CSS muerto**, reglas que quizás ya nadie usa pero que nadie se anima a borrar porque no sabe qué rompería; y el **acoplamiento por orden**, en el que mover un `import` cambia el aspecto de una pantalla lejana.

*Diagrama: **Dos equipos, una misma clase.** A la izquierda, dos archivos: `tabla.css` (equipo A, botón discreto con borde) y `formulario.css` (equipo B, botón azul y grande), los dos con la regla `.boton`. En el centro, el paquete: un solo archivo CSS donde las dos reglas quedan una debajo de la otra, en el orden de los `import`. A la derecha, la pantalla: el botón «Ver» de la fila y el botón «Crear pedido», los dos azules y grandes, con una marca naranja sobre «Ver»: «esperaba un botón discreto». Abajo, los otros tres síntomas en tres recuadros: guerra de especificidad (`!important`), CSS muerto y acoplamiento por orden.* ([ver el diagrama](https://aaramirez.github.io/frontend/08-estilos.html#08-diagrama-1))

La primera respuesta de la industria fueron las **convenciones de nombres**. La más conocida es **BEM** (*Block, Element, Modifier*, bloque, elemento y modificador), que nació en la empresa rusa de buscadores Yandex: cada clase lleva el nombre de su bloque, `.tabla-pedidos__boton--discreto`, y así es poco probable que dos equipos elijan el mismo. Funciona, pero depende de la disciplina de todos y nadie la verifica: un descuido y vuelve el choque. Las técnicas de este capítulo hacen que la herramienta garantice lo que la convención solo pide.

## CSS Modules y el alcance por componente

Un **CSS Module** (módulo de CSS) es un archivo de CSS común en el que cada clase es **local** al archivo: la herramienta de construcción le cambia el nombre por uno único y le entrega al JavaScript un objeto con la traducción. Es la botella con el nombre de su dueño, puesto automáticamente. La idea se publicó en 2015 como una especificación abierta, y Vite la trae incorporada: cualquier archivo que termine en `.module.css` se trata como un módulo, sin instalar nada. El botón del panel queda así:

```
/* src/componentes/Boton.module.css (resumido) */
.boton {
  font: inherit;
  border-radius: var(--boton-radio);
  padding: var(--boton-relleno);
}
.primario {
  background: var(--boton-fondo);
  color: var(--boton-texto);
}
.secundario {
  background: transparent;
  color: var(--color-accion);
  border-color: var(--color-borde);
}
```

```
// src/componentes/Boton.jsx
import estilos from "./Boton.module.css";

export default function Boton({ variante = "primario", children, ...resto }) {
  return (
    <button type="button" className={`${estilos.boton} ${estilos[variante]}`} {...resto}>
      {children}
    </button>
  );
}
```

`estilos.boton` no vale `"boton"`: en el paquete de producción del proyecto vale `"_boton_1eq0c_2"`, y `estilos.primario`, `"_primario_1eq0c_10"`. El sufijo sale de un resumen del nombre del archivo, así que otra clase `.boton` en otro módulo recibe otro nombre, y las dos conviven sin enterarse. El CSS que se escribe sigue siendo CSS: las mismas propiedades, las mismas variables, las mismas herramientas del navegador. Lo único que cambia es el alcance. Para lo poco que sí debe ser global, como el estilo del `body`, se usa un archivo común sin `.module`, o el selector `:global(...)` dentro del módulo.

*Diagrama: **Cómo Vite convierte un CSS Module.** De izquierda a derecha. ① `Boton.module.css` con las clases `.boton`, `.primario` y `.secundario`. ② Vite ve el sufijo `.module.css` y renombra cada clase con un resumen del archivo: `._boton_1eq0c_2`, `._primario_1eq0c_10`, `._secundario_1eq0c_14`. ③ Dos salidas: arriba, el CSS del paquete con los nombres nuevos; abajo, el objeto que recibe `Boton.jsx` al importar el módulo, `{ boton: "_boton_1eq0c_2", primario: "_primario_1eq0c_10", … }`. ④ En el DOM, `<button class="_boton_1eq0c_2 _primario_1eq0c_10">`. A la derecha, en gris, otro módulo, `Insignia.module.css`, con su propia clase convertida en `._insignia_vbixw_1`: ningún choque posible.* ([ver el diagrama](https://aaramirez.github.io/frontend/08-estilos.html#08-diagrama-2))

Los CSS Modules son la opción más conservadora y la más barata: no agregan nada al JavaScript del navegador, no exigen aprender una sintaxis nueva y funcionan igual en React, Vue o Svelte. Vue y Svelte, de hecho, tienen su propia versión incorporada: el bloque `<style scoped>` de un componente de Vue y el `<style>` de un componente de Svelte, que es local por defecto, como se vio en el [capítulo 7](https://aaramirez.github.io/frontend/07-angular-vue-svelte.html). Angular hace lo mismo con el **encapsulamiento de vista** (*view encapsulation*) de sus componentes. El navegador también va en esa dirección por su cuenta, con la regla `@scope` de CSS y con el Shadow DOM de los Web Components, que cuenta [Aplicaciones web, cap. 13](https://aaramirez.github.io/aplicaciones-web/13-despues-de-react.html).

### Práctica (en la terminal): El choque de `.boton` y los nombres que inventa CSS Modules

Vas a levantar la pantalla del capítulo, que tiene en la misma página los dos botones globales que chocan y el panel hecho con CSS Modules y tokens, y a mirarla con las herramientas de desarrollador. Necesitas Node 22.18 o más nuevo y el proyecto `panel-ejemplo` con su `npm install` hecho (las instrucciones de descarga están en el [capítulo 1](https://aaramirez.github.io/frontend/01-frontend-moderno.html)). Desde la carpeta `panel-ejemplo`:

```
npx vitest run cap08_estilos
npx vite cap08_estilos --config vite.config.js
```

1. Las pruebas deberían terminar con `Tests 8 passed (8)`. Después abre `http://localhost:5173`.
2. En la sección 1, haz clic derecho sobre el botón «Ver (fila de la tabla)» y elige «Inspeccionar». En el panel **Estilos** (*Styles*) de la pestaña **Elementos** (*Elements*), mira las dos reglas `.boton` y cuál está tachada.
3. En la sección 2, inspecciona un botón «Ver» y mira su atributo `class`.
4. Toca «Modo oscuro» y mira el atributo `data-tema` de la etiqueta `<html>`. Selecciona `<html>` y busca en **Estilos** las variables `--color-accion` y `--color-fondo`.
5. Detén el servidor con Ctrl+C y arma el paquete con `npx vite build cap08_estilos --config vite.config.js`. Abre el `.css` de `cap08_estilos/dist/assets/` en un editor y busca `boton`.

**Qué observar:** los dos botones de la sección 1 tienen `class="boton"` y salen iguales; en **Estilos**, la regla de `tabla.css` aparece tachada debajo de la de `formulario.css`, que ganó solo por importarse después. Los botones de la sección 2 tienen dos clases, `_boton_1eq0c_2` y `_secundario_1eq0c_14`, los mismos nombres que tendrá el paquete. En modo oscuro, `data-tema="oscuro"` hace que `--color-accion` pase de `var(--azul-600)` a `var(--azul-300)`, y todos los componentes cambian sin que su CSS se toque. En el paquete, las reglas de los módulos aparecen como `._boton_1eq0c_2` y las globales siguen siendo `.boton`.

## Tailwind y las clases utilitarias

**Tailwind CSS** propone lo contrario de ponerle un nombre a cada cosa: no nombrar nada. En lugar de escribir una clase `.boton` con seis propiedades, se combinan en el marcado **clases utilitarias** (*utility classes*), cada una con una sola propiedad: `px-3` es el relleno horizontal, `rounded-md` el borde redondeado, `bg-accion` el fondo con el color de acción. Lo creó Adam Wathan; su primera versión es de noviembre de 2017 y la 4.0, una reescritura, salió el 22 de enero de 2025. El mismo botón del panel:

```
<button
  type="button"
  className="bg-accion text-white rounded-md px-3 py-2 cursor-pointer hover:bg-accion-oscuro"
>
  Crear pedido
</button>
```

```
/* tailwind.css */
@import "tailwindcss";

@theme {
  --color-accion: #2457c5;
  --color-accion-oscuro: #1b4396;
}
```

Desde la versión 4, Tailwind se configura en el propio CSS: el bloque `@theme` declara los valores del diseño (colores, espaciados, fuentes) y cada uno se convierte en una variable de CSS y en una familia de clases; `--color-accion` habilita `bg-accion`, `text-accion` y `border-accion`. Con Vite se usa su plugin, `@tailwindcss/vite`. Al empaquetar, Tailwind **recorre los archivos del proyecto** buscando palabras que parezcan clases suyas y genera el CSS solo de las que encontró, así que el CSS crece con las utilidades que se usan, no con la cantidad de componentes.

*Diagrama: **Cómo Tailwind genera solo lo que usas.** ① Los archivos del proyecto (`tailwind.jsx`, `styled.jsx`, `global.jsx`…), con palabras resaltadas: `bg-accion`, `px-3`, `rounded-md` y también la palabra `border`, que aparece en otro archivo. ② El motor de Tailwind recorre el texto y busca candidatos. ③ Los cruza con el `@theme` y con su catálogo de utilidades. ④ El CSS de salida, en tres capas con su tamaño medido en el proyecto: la hoja base (*preflight*, unos 3,7 kB), las variables del tema que se usan (0,5 kB) y las utilidades encontradas (0,4 kB), entre ellas `.border`, generada por una palabra que no era una clase. Abajo, una advertencia: un nombre armado por partes, como `bg-` más una variable, no aparece completo en el texto y no se genera.* ([ver el diagrama](https://aaramirez.github.io/frontend/08-estilos.html#08-diagrama-3))

El proyecto tiene una carpeta opcional, `cap08_estilos/tecnicas/`, con el mismo botón hecho con cada técnica, y al empaquetarla se ve qué genera Tailwind. De los 5,00 kB de su CSS, unos 3,7 kB son la **hoja base** (*preflight*), un conjunto de reglas que normaliza los estilos por defecto de los navegadores (márgenes, listas, botones); las utilidades del botón ocupan unos 0,4 kB. Y aparece una sorpresa: una regla `.border` que el botón no usa. Tailwind la generó porque la palabra `border` aparece en otros archivos del proyecto, por ejemplo en el CSS de `styled.jsx` y de `global.css`. Esa es la contracara de recorrer el texto: no entiende el código, busca palabras. Por la misma razón, un nombre de clase armado por partes, como `bg-${color}`, no se genera nunca: la clase tiene que aparecer completa en algún archivo.

Las ventajas que defienden sus usuarios son concretas: no hay que inventar nombres, no queda CSS muerto (si se borra el componente, sus clases dejan de generarse), los valores salen de una escala acotada en lugar de números sueltos, y se puede cambiar el estilo sin saltar a otro archivo. La crítica también: el marcado se llena de clases largas, la misma combinación se repite en muchos lugares y quien lee tiene que traducir abreviaturas. La respuesta habitual a la repetición es la misma de todo el curso: si el botón aparece en veinte lugares, se escribe una vez como componente `<Boton>` y las clases quedan adentro. Tailwind no reemplaza a los componentes; los necesita.

## CSS-in-JS y su costo en ejecución

La tercera familia mueve el CSS adentro del JavaScript. Con **CSS-in-JS** (CSS en JavaScript), el estilo se escribe en el mismo archivo del componente, como una cadena o un objeto, y puede depender de sus props. La biblioteca más conocida es **styled-components**, cuya versión 1.0 salió en octubre de 2016; otra muy usada es Emotion. El botón:

```
import styled from "styled-components";

const Boton = styled.button.attrs({ type: "button" })`
  background: #2457c5;
  color: #fff;
  border: 0;
  border-radius: 6px;
  padding: 0.5rem 0.75rem;
  &:hover { background: #1b4396; }
`;
```

Resolvía de una vez el alcance (cada componente recibe un nombre de clase único, como `sc-bdnzMm`), el CSS muerto (el estilo vive y muere con su componente) y los estilos dinámicos (un `${props => props.urgente ? … : …}` dentro del CSS). Por eso fue la opción de moda en React durante años. Pero cobra en el navegador lo que las otras técnicas cobran al empaquetar. Las bibliotecas clásicas de CSS-in-JS **inyectan estilos en tiempo de ejecución** (*runtime injection*): cuando un componente se dibuja, la biblioteca toma el texto del CSS, le aplica los valores de las props, calcula un resumen para el nombre de la clase y escribe la regla en una etiqueta `<style>` del documento.

*Diagrama: **El costo de CSS-in-JS en ejecución, comparado con extraer el CSS.** Dos carriles. Arriba, «CSS-in-JS en ejecución (styled-components)», en el navegador: ① baja el JavaScript con la biblioteca (unos 26 kB en el proyecto) → ② React dibuja `<Boton>` → ③ la biblioteca arma el CSS con las props → ④ calcula el resumen `sc-bdnzMm` → ⑤ inserta la regla en una etiqueta `<style>` → ⑥ el navegador recalcula los estilos. Los pasos ③ a ⑥ se repiten cuando cambian las props. Abajo, «CSS extraído al empaquetar (CSS Modules, Tailwind, vanilla-extract)»: en tu máquina, ① el CSS se genera una vez a un archivo `.css`; en el navegador, ② baja el CSS junto con la página y ③ React solo pone nombres de clase. Al pie, la cita de la documentación de React: no recomiendan inyectar `<style>` en ejecución.* ([ver el diagrama](https://aaramirez.github.io/frontend/08-estilos.html#08-diagrama-4))

Ese trabajo tiene tres costos. El primero es el peso: en el proyecto, la página del botón con styled-components lleva 26 kB más de JavaScript (10,6 kB con gzip) que las otras tres, que es la biblioteca. El segundo es el trabajo en cada render: armar el CSS, calcular el resumen y, si cambió, insertar una regla nueva, todo en el hilo principal mientras la persona espera. El tercero es el más profundo, y lo dice la propia documentación de React en la página de `useInsertionEffect`, un hook que existe solo para estas bibliotecas: no recomiendan inyectar etiquetas `<style>` en ejecución, porque obliga al navegador a recalcular los estilos mucho más seguido y puede ser muy lento si ocurre en el momento equivocado del ciclo de React; recomiendan archivos de CSS para los estilos fijos y estilos en línea para los dinámicos. A eso se sumó que el modelo de styled-components no encaja con los **componentes de servidor de React** (*React Server Components*), que se dibujan en el servidor sin el contexto del que depende la biblioteca. El 17 de marzo de 2025, su mantenedor principal anunció que styled-components entraba en **modo de mantenimiento**: correcciones ocasionales y ninguna función nueva, y recomendó no elegirlo para proyectos nuevos. La biblioteca sigue publicando versiones (la 6.7.0 es de noviembre de 2026), pero la tendencia está clara.

La industria no abandonó la idea de escribir estilos junto al componente; cambió cuándo se procesan. Las bibliotecas de **CSS-in-JS sin tiempo de ejecución** (*zero-runtime*), como vanilla-extract (versión 1.0 en mayo de 2021), Linaria, Panda CSS o StyleX, que Meta publicó como código abierto, se escriben en JavaScript o TypeScript con la misma comodidad, pero un compilador extrae todo a archivos `.css` al empaquetar. En el navegador no queda biblioteca ni trabajo extra: queda CSS, como con CSS Modules.

> **Laboratorio interactivo: El mismo botón con cada técnica: el código, el CSS generado y lo que pesa**
>
> Elige una técnica (CSS global, CSS Modules, Tailwind o styled-components) y mira tres cosas del mismo botón «Crear pedido»: el código que escribes, el CSS que llega al navegador y lo que pesa. Las cifras de peso son las del paquete de `cap08_estilos/tecnicas/`, medido en el proyecto. Después sube la cantidad de botones que se dibujan y cambia sus props: el contador muestra cuánto trabajo se hace en el navegador con cada técnica, según un modelo simplificado y simulado.
>
> El mismo botón «Crear pedido» de `cap08_estilos/tecnicas/`. Pesos medidos en el proyecto con `npx vite build`; el trabajo en el navegador es un modelo simplificado y simulado.
>
> Se usa en la página: https://aaramirez.github.io/frontend/08-estilos.html#08-lab-1

### Práctica (en la terminal): El mismo botón con cuatro técnicas, empaquetado y medido

Vas a instalar la carpeta opcional `tecnicas/`, que tiene su propio `package.json` con Tailwind y styled-components y no toca el de la raíz, a empaquetarla y a mirar qué genera cada técnica. Necesitas el proyecto `panel-ejemplo` con su `npm install` hecho. La instalación baja unos 66 MB. Desde la carpeta `panel-ejemplo`:

```
npm install --prefix cap08_estilos/tecnicas
npx vite build cap08_estilos/tecnicas
npx vite cap08_estilos/tecnicas
```

1. En la salida del empaquetado, anota el tamaño de cada `.css` y cada `.js` que empieza con `global`, `modulos`, `tailwind` y `styled`, y el de `montar-…js`.
2. Con el servidor levantado, abre `http://localhost:5173/styled.html`, inspecciona el botón y busca la etiqueta `<style data-styled>` dentro de `<head>`.
3. Abre `http://localhost:5173/tailwind.html`, inspecciona el botón y mira, en **Estilos**, de qué regla sale cada propiedad.
4. Detén el servidor y abre en un editor el `.css` de Tailwind de `cap08_estilos/tecnicas/dist/assets/`: busca `@layer base` y `@layer utilities`. Al terminar, borra `cap08_estilos/tecnicas/node_modules`.

**Qué observar:** `montar-…js` (220 kB) es React, el mismo para las cuatro páginas. Lo propio de cada técnica es lo demás: CSS global y CSS Modules, 0,16 kB de CSS cada uno; Tailwind, 5,00 kB de CSS, casi todo su hoja base; styled-components, ningún `.css` y 26 kB de JavaScript. En `styled.html` la etiqueta `<style data-styled>` se ve vacía en **Elementos**: en producción, la biblioteca escribe las reglas directamente en la hoja de estilos con `insertRule`, y solo se ven en el panel **Estilos**, con un nombre de clase como `dgRRCh`. En la capa de utilidades de Tailwind está `.border`, que ningún botón usa: salió de la palabra `border` que aparece en otros archivos, como el CSS de `styled.jsx`.

## Tokens de diseño, temas y modo oscuro

Las cuatro técnicas resuelven dónde vive el CSS y cómo no chocar. Ninguna resuelve, sola, el otro problema de una interfaz grande: que el azul del botón sea el mismo azul en las cien pantallas, y que cambiarlo sea un cambio, no cien.

> **Imagínalo así.** Una cadena de tiendas pinta todos sus locales con el mismo «azul de la marca». El manual no le dice al pintor «usa el pigmento 2457C5»; le dice «las puertas van en azul de la marca» y, en otra página, qué pigmento es hoy el azul de la marca. Si mañana la marca se renueva, se cambia esa página y cada pintor, al leer «azul de la marca», pinta el nuevo. Nadie recorre los locales cambiando puertas una por una.

Un **token de diseño** (*design token*) es eso: una decisión de diseño con nombre. Un color, un espaciado, un radio, una fuente o una duración de animación, guardados en un solo lugar y usados por su nombre en todos los demás. El nombre se popularizó hacia 2014 en el equipo de diseño de Salesforce, y hoy hay un formato estándar para intercambiarlos entre herramientas: el del grupo comunitario de tokens de diseño del W3C, cuya primera versión estable, la 2025.10, se publicó en octubre de 2025. En el navegador, la forma natural de un token es una **propiedad personalizada de CSS** (*custom property*), las variables `--nombre` que se leen con `var(--nombre)`.

La clave es organizarlos en niveles. El panel tiene tres, en `src/tokens.css`:

```
:root {
  /* 1. Primitivos: la paleta cruda, sin significado */
  --azul-600: #2457c5;
  --azul-300: #8fb0f5;
  /* 2. Semánticos: para qué se usa cada color */
  --color-accion: var(--azul-600);
  --color-fondo: var(--gris-50);
  /* 3. De componente: lo que lee el botón */
  --boton-fondo: var(--color-accion);
}
:root[data-tema="oscuro"] {
  --color-accion: var(--azul-300);   /* en oscuro cambian solo los semánticos */
  --color-fondo: var(--gris-950);
}
```

Los **primitivos** (*primitive tokens*) son la paleta: `--azul-600` no dice para qué sirve. Los **semánticos** (*semantic tokens*) dicen el propósito: `--color-accion`, `--color-fondo`, `--color-alerta`. Los **de componente** (*component tokens*) son los que lee cada pieza: `--boton-fondo`. Los componentes solo leen semánticos o los suyos, nunca un primitivo ni un color escrito a mano; el proyecto lo verifica con una prueba, `tokens.test.js`, que falla si un `.module.css` tiene un `#2457c5` suelto. Así, un **tema** (*theme*) es solo otro juego de valores para los semánticos.

*Diagrama: **Los tokens de diseño en tres niveles y dos temas.** Tres columnas de izquierda a derecha. «Primitivos»: muestras de color con su nombre, `--azul-600`, `--azul-300`, `--gris-50`, `--gris-950`. «Semánticos», con dos subcolumnas, claro y oscuro: `--color-accion` apunta a `--azul-600` en claro y a `--azul-300` en oscuro; `--color-fondo` apunta a `--gris-50` y a `--gris-950`. «De componente»: `--boton-fondo` apunta a `--color-accion`. A la derecha, el botón «Crear pedido» dibujado dos veces, en claro y en oscuro. Abajo, quién decide el tema: `prefers-color-scheme` del sistema operativo, salvo que la persona haya elegido otro con el botón, que se guarda en el navegador y se marca en `<html data-tema>`.* ([ver el diagrama](https://aaramirez.github.io/frontend/08-estilos.html#08-diagrama-5))

El **modo oscuro** (*dark mode*) sale de ahí casi gratis. El panel lo resuelve con dos reglas: la consulta de medios `prefers-color-scheme: dark`, que sigue la preferencia del sistema operativo, y el atributo `data-tema` en `<html>`, para cuando la persona elige otra cosa con el botón «Modo oscuro». `src/tema.js` decide: si hay una elección guardada en `localStorage`, gana; si no, manda el sistema. Dos detalles que el proyecto deja para el lector curioso: la propiedad `color-scheme` le avisa al navegador que pinte también sus propios controles (barras de desplazamiento, campos) en oscuro, y, si el tema se aplica desde React, la página puede mostrarse un instante en claro antes de cambiar; se evita con un pequeño script en el `<head>` que pone `data-tema` antes de dibujar nada.

Los tokens no son exclusivos de CSS. Una herramienta como Style Dictionary, de código abierto, toma un archivo de tokens en JSON y genera las variables de CSS para la web, las constantes para iOS y los recursos para Android, de modo que la app y el panel usan el mismo azul. Y las otras técnicas los usan igual: el `@theme` de Tailwind es un archivo de tokens, y un `styled-component` puede leer `var(--color-accion)` como cualquier otro CSS.

> **Laboratorio interactivo: Cambia un token de diseño y mira cómo se propaga a todo el panel, en modo claro y oscuro**
>
> El panel de pedidos dibujado con tokens: la cabecera, la lista con los estados, los botones y un aviso. Cambia el valor de un token primitivo (el azul, el radio, el espaciado), reasigna un token semántico a otro primitivo o pasa de modo claro a oscuro, y mira qué partes del panel cambian y cuáles componentes leyeron ese token. También puedes «romper» un componente con un color escrito a mano y ver que es el único que no sigue el cambio.
>
> El panel de la derecha lee solo tokens semánticos. Los colores son los de `cap08_estilos/src/tokens.css`; el resto es del laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/frontend/08-estilos.html#08-lab-2

## Sistemas de diseño y bibliotecas de componentes

Los tokens son la base de algo más grande. Un **sistema de diseño** (*design system*) es el conjunto completo que hace que una organización construya interfaces coherentes: los tokens, una biblioteca de componentes hechos con ellos (botón, campo, diálogo, tabla, aviso), las reglas de uso (cuándo un botón es primario, cómo se escribe un mensaje de error), la documentación y un equipo que lo cuida y decide qué entra. Hay varios públicos, abiertos para leer y usar, que conviene mirar como ejemplos: Material Design, que Google presentó en 2014; Carbon, de IBM; Primer, de GitHub; Fluent, de Microsoft, y Polaris, de Shopify.

*Diagrama: **Las capas de un sistema de diseño.** Cuatro franjas apiladas de abajo hacia arriba. Abajo, «tokens» (color, espacio, tipografía, radio, movimiento). Encima, «componentes base» (botón, campo, casilla, insignia), construidos solo con tokens. Encima, «patrones» (formulario con validación, tabla con filtro, diálogo de confirmación), hechos con componentes base. Encima, «pantallas del producto» (la lista de pedidos, el detalle, el pedido nuevo). A la derecha, una columna vertical que atraviesa todas las capas: «documentación y catálogo (Storybook)», «reglas de uso» y «accesibilidad». A la izquierda, una flecha hacia arriba: «un cambio en un token llega a todas las pantallas».* ([ver el diagrama](https://aaramirez.github.io/frontend/08-estilos.html#08-diagrama-6))

Para el código, hay tres caminos, y cada equipo elige según cuánto quiere decidir:

- **Una biblioteca con estilo propio**, lista para usar: MUI (que implementa Material Design en React), Ant Design, Chakra UI, Angular Material o Vuetify. Se gana velocidad y se paga con su apariencia, que hay que ajustar con su sistema de temas para que no parezca la aplicación de otro.
- **Una biblioteca sin estilo** (*headless*), que trae el comportamiento y la accesibilidad (el foco de un diálogo, la navegación con teclado de un menú, los atributos ARIA) y deja el aspecto por tu cuenta: Radix UI, React Aria o Headless UI. Es lo que eligen muchos equipos con un diseño propio, porque el comportamiento accesible es lo más difícil de hacer bien, como verá el [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html).
- **Componentes copiados al proyecto**, como propone shadcn/ui: en lugar de instalar una dependencia, se copia el código de cada componente (hecho con Radix y Tailwind) al repositorio, y desde ahí es tuyo para cambiarlo.

El panel de Tienda Ejemplo no necesita todavía un sistema de diseño completo: tiene diez componentes y un equipo. Pero los tokens de `tokens.css` y los componentes `Boton` e `Insignia` son su semilla, y el día que la tienda tenga un segundo panel, o una app, se separan en un paquete propio que los dos usan.

## Storybook: catálogo de componentes

Con decenas de componentes, aparece una pregunta práctica: ¿cómo se ve el botón secundario deshabilitado en modo oscuro? Para verlo en la aplicación hay que entrar, navegar hasta una pantalla que lo tenga y provocar el estado. **Storybook** responde de otra forma: es un taller aparte, que corre en su propio servidor de desarrollo, donde cada componente se muestra solo, en cada uno de sus estados, sin la aplicación alrededor. Empezó en 2016, funciona con React, Angular, Vue, Svelte y Web Components, y su versión 11 salió el 1 de diciembre de 2026. Este curso lo explica sin instalarlo; la práctica de la sección mira uno público.

Cada estado se describe en una **historia** (*story*): un objeto con las props de ese caso. Las historias del botón del panel se escribirían así, en un archivo `Boton.stories.jsx` junto al componente, con el formato de Storybook (*Component Story Format*, CSF):

```
import Boton from "./Boton.jsx";

export default { title: "Panel/Boton", component: Boton };   // el componente y dónde va en el catálogo

export const Primario = { args: { children: "Crear pedido" } };
export const Secundario = { args: { variante: "secundario", children: "Ver" } };
export const Deshabilitado = { args: { children: "Crear pedido", disabled: true } };
```

Con eso, Storybook arma un catálogo navegable con una página por historia, un panel de **controles** (*controls*) para cambiar las props a mano, una página de documentación generada y, con sus complementos, una revisión automática de accesibilidad con axe, pruebas de interacción y la comparación de capturas de la **regresión visual** que verá el [capítulo 11](https://aaramirez.github.io/frontend/11-pruebas.html). Para el equipo, el catálogo es el lugar donde diseño y desarrollo hablan del mismo botón; para un sistema de diseño, es su vidriera. Las historias son, además, casos de prueba ya escritos: los mismos estados que se revisan a ojo se pueden probar con Vitest.

### Práctica (en el navegador): Recorrer el catálogo de un sistema de diseño público

Vas a recorrer el Storybook público de Primer, el sistema de diseño de GitHub, para ver cómo se organiza un catálogo de componentes real. No necesitas instalar nada ni registrarte.

1. Abre [el Storybook de Primer React](https://primer.style/react/storybook/?path=/story/components-button--playground). A la izquierda está el índice de componentes; en el centro, la historia «Playground» del botón.
2. En el panel inferior, abre **Controls** y cambia `variant` entre sus opciones, y `size` y `disabled`. Mira el botón en el centro.
3. Abre la pestaña **Accessibility** del mismo panel y lee qué reglas revisó y si alguna falló.
4. Con el clic derecho sobre el botón, elige «Inspeccionar» y busca en **Estilos** las variables que empiezan con `--button-` o `--bgColor-`.
5. En el índice de la izquierda, abre otro componente, por ejemplo `ActionList`, y mira cuántas historias tiene.

**Qué observar:** cada combinación de props es un estado que alguien decidió mostrar, y el catálogo deja verlos todos sin entrar a GitHub. En **Estilos**, los colores del botón no son valores sueltos: son variables con nombres semánticos, los tokens de Primer, que cambian con el tema. La pestaña de accesibilidad corre axe sobre la historia, la misma herramienta del [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html). El sitio puede cambiar de aspecto con las versiones de Storybook y de Primer; si el enlace no abre el botón, búscalo en el índice como «Button».

## La cascada, el modelo de caja y el diseño adaptable están en Páginas web

Este capítulo dio por sabido el CSS de una página: cómo la cascada decide entre reglas que chocan, qué es la especificidad, cómo se calcula el tamaño de una caja con su relleno y su borde, cómo se organiza una pantalla con flexbox y grid, y cómo se adapta a un celular con consultas de medios y de contenedor. Todo eso es de [Páginas web](https://aaramirez.github.io/paginas-web/temario.html), que lo enseña con las herramientas del navegador. Lo que agrega una aplicación es la escala: cientos de componentes, varios equipos y años de cambios, y para eso son las técnicas de este capítulo.

Una aclaración útil al elegir: el CSS moderno resolvió por su cuenta varios problemas que antes justificaban una herramienta. Las variables de CSS reemplazaron a las de los preprocesadores como Sass para los tokens; el anidamiento de reglas ya es parte del lenguaje; las capas en cascada (`@layer`), que Tailwind usa para ordenar su hoja base, sus temas y sus utilidades, dan control sobre el orden sin pelear con la especificidad. Antes de agregar una dependencia para estilos, conviene revisar si el CSS del navegador ya lo hace.

> **En la práctica.** **Una tienda con un panel y una app.** En un comercio en línea como Tienda Ejemplo, la marca vive en muchos lugares a la vez: la web, la app del celular, los correos y el panel de atención. Un caso típico: el equipo de diseño decide subir el contraste del color de acción, porque en una auditoría de accesibilidad el azul claro sobre blanco no alcanzaba la relación mínima. Si cada equipo escribió `#2457c5` en sus archivos, el cambio es una búsqueda en cuatro repositorios con resultados dudosos. Si todos leen `--color-accion` de un paquete de tokens, generado con una herramienta como Style Dictionary para la web, iOS y Android, el cambio es una línea, una versión nueva del paquete y una revisión en el catálogo de Storybook antes de publicarla. Los equipos que trabajan así suelen agregar una prueba como la de `tokens.test.js` a la integración continua: el día que alguien escribe un color suelto, la prueba lo detiene.

## Lo que te llevas

**Tokens de diseño como fuente única de la apariencia.** El CSS global choca en una aplicación grande: dos clases con el mismo nombre, guerras de especificidad, reglas que nadie se anima a borrar. CSS Modules lo resuelve sin costo en el navegador, renombrando cada clase al empaquetar (Vite lo trae: basta el sufijo `.module.css`). Tailwind no nombra nada: combina utilidades en el marcado y genera solo las que encuentra en el texto, con una hoja base de unos 3,7 kB. CSS-in-JS en ejecución, como styled-components, junta estilo y componente, pero cobra en el navegador (26 kB de biblioteca en el proyecto y trabajo en cada render), React no recomienda su inyección de estilos y su biblioteca más conocida está en modo de mantenimiento; las variantes sin tiempo de ejecución extraen el CSS al empaquetar. Sea cual sea la técnica, la coherencia sale de los tokens: primitivos, semánticos y de componente, como variables de CSS, con el modo oscuro como otro juego de valores semánticos. Encima de los tokens se arma un sistema de diseño (componentes, reglas, documentación), y Storybook es su catálogo, con cada estado de cada componente a la vista. En el capítulo siguiente, esos componentes tienen que servir también a quien usa el teclado o un lector de pantalla.

## Pruébate

### Pruébate

- **Dos archivos de CSS global definen `.boton` con la misma especificidad. ¿Cuál gana?**
  Respuesta: La regla que aparece después en el CSS final, que en una aplicación empaquetada depende del orden de los `import`. Por eso mover un `import` puede cambiar el aspecto de una pantalla lejana.
- **¿Qué hace Vite con un archivo `Boton.module.css`?**
  Respuesta: Le cambia el nombre a cada clase por uno único que incluye un resumen del archivo (por ejemplo `._boton_1eq0c_2`) y le entrega al JavaScript un objeto con la traducción, así que las clases no chocan con las de otros archivos.
- **¿Por qué Tailwind generó una regla `.border` que ningún botón usa?**
  Respuesta: Porque busca palabras que parecen clases en todos los archivos del proyecto, sin entender el código, y la palabra `border` aparecía en el CSS de otros archivos.
- **¿Cuáles son los costos de CSS-in-JS en tiempo de ejecución?**
  Respuesta: El peso de la biblioteca en el JavaScript, el trabajo de armar el CSS e insertar reglas en cada render en el hilo principal, y los recálculos de estilos que provoca la inyección, que la documentación de React desaconseja.
- **¿Por qué los componentes del panel no leen `--azul-600` directamente?**
  Respuesta: Porque es un token primitivo, sin significado. Si leen el semántico `--color-accion`, el modo oscuro y un cambio de marca se hacen redefiniendo los semánticos, sin tocar ningún componente.
- **¿Qué diferencia hay entre una biblioteca de componentes con estilo propio y una sin estilo (*headless*)?**
  Respuesta: La primera trae comportamiento y apariencia listos; la segunda trae solo el comportamiento y la accesibilidad (foco, teclado, ARIA) y deja el aspecto a tus tokens y tu CSS.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la regla `@scope` de CSS y en qué se parece y se diferencia de CSS Modules?
   Pista: busca «CSS @scope rule MDN».
2. ¿Qué es el espacio de color OKLCH y por qué Tailwind 4 lo usa para su paleta?
   Pista: busca «OKLCH color space perceptual uniformity».
3. ¿Cómo se evita el destello del tema claro (*flash of incorrect theme*) al cargar una página en modo oscuro?
   Pista: busca «prevent dark mode flash script in head».
4. ¿Qué es Sass y qué ofrecía antes de que existieran las variables y el anidamiento nativos de CSS?
   Pista: busca «Sass mixins variables nesting history».
5. ¿Cómo hace vanilla-extract para que estilos escritos en TypeScript terminen en un archivo `.css` sin código en el navegador?
   Pista: busca «vanilla-extract zero-runtime build time».

## Para saber más

### Para saber más

- [CSS Modules en la guía de Vite](https://vite.dev/guide/features.html) · la sección «CSS» explica los archivos .module.css, @import y las variables, en inglés
- [Tailwind CSS v4.0](https://tailwindcss.com/blog/tailwindcss-v4) · el anuncio oficial del 22 de enero de 2025: configuración en CSS con @theme, el plugin de Vite y la detección automática de clases, en inglés
- [useInsertionEffect](https://react.dev/reference/react/useInsertionEffect) · la documentación de React sobre la inyección de estilos de CSS-in-JS y por qué no la recomiendan, en inglés
- [Design Tokens Community Group](https://www.designtokens.org/) · el grupo del W3C que publica el formato estándar de tokens de diseño, en inglés
- [Why Storybook?](https://storybook.js.org/docs/get-started/why-storybook) · qué problema resuelve un catálogo de componentes, en la documentación de Storybook, en inglés

---

# Accesibilidad de aplicaciones

*Una persona del equipo de atención de Tienda Ejemplo trabaja con un lector de pantalla y otra solo con el teclado. Las dos tienen que cancelar el pedido 59530 en el panel de Olga Montoya: abrir el menú de acciones, confirmar en un diálogo y enterarse de que el pedido quedó cancelado. Este capítulo enseña a construir esos componentes para que todos puedan usarlos: elementos nativos primero, ARIA solo donde no hay otro camino, el foco bajo control en cada cambio de pantalla y avisos que el lector de pantalla anuncia sin que nadie los busque. Al final, auditas el panel con axe y Lighthouse, y descubres lo que las herramientas no ven.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/09-accesibilidad.html.

## Lo que cambia en una aplicación: contenido que aparece, desaparece y se actualiza

El panel de pedidos de Tienda Ejemplo ya lista, filtra y cancela pedidos. Olga Montoya, la desarrolladora de frontend que lo construye, recibe un pedido del equipo de atención: una de las agentes usa un **lector de pantalla** (*screen reader*), un programa que lee en voz alta (o en una línea braille) lo que hay en la pantalla, y otra tiene una lesión en la muñeca y trabaja solo con el teclado. Las dos tienen que poder hacer lo mismo que el resto: buscar el pedido 59530 de Martina García, abrir sus acciones, cancelarlo y enterarse de que se canceló.

> **Imagínalo así.** Una página web estática es como un libro: el lector de pantalla lo lee de arriba abajo, y si la persona quiere saltar, usa el índice (los títulos, las listas, los enlaces). Una aplicación es más parecida a la pantalla de un aeropuerto: los vuelos cambian de estado, aparecen avisos, se abre una ventanilla para un trámite y se cierra. Quien la mira con los ojos ve el cambio de reojo. Quien no la ve necesita que alguien se lo diga, en el momento justo y sin perder el lugar donde estaba.

La **accesibilidad** (*accessibility*, abreviada a11y: la a, once letras y la y) es que una interfaz se pueda usar con cualquier combinación de capacidades: sin ver, sin oír, sin ratón, con temblor en las manos, con poca concentración, con una pantalla ampliada al 400 %. La del **marcado** (títulos en orden, textos alternativos, contraste, formularios con etiqueta) es tema de [Páginas web](https://aaramirez.github.io/paginas-web/temario.html), y aquí se da por sabida. Este capítulo trata lo que agrega una aplicación: **contenido que cambia sin que la página se recargue**. Un menú que se abre, un diálogo que tapa la lista, un aviso de «pedido cancelado» que aparece tres segundos y se va, una pantalla de detalle que reemplaza a la lista. Cada uno de esos cambios es invisible para un lector de pantalla si nadie lo anuncia, y cada uno puede dejar el foco del teclado perdido detrás de algo que ya no existe.

¿Cómo sabe el lector de pantalla qué hay en la página? No mira los píxeles. El navegador arma, a partir del DOM, un **árbol de accesibilidad** (*accessibility tree*): una versión simplificada en la que cada nodo tiene un **rol** (*role*: botón, enlace, tabla, diálogo), un **nombre accesible** (*accessible name*: «Acciones del pedido 59530») y sus **estados** (*states*: expandido, marcado, deshabilitado). El navegador entrega ese árbol al sistema operativo por su API de accesibilidad (UI Automation en Windows, NSAccessibility en macOS, AT-SPI en Linux), y el lector de pantalla (NVDA o JAWS en Windows, VoiceOver en macOS e iOS, TalkBack en Android, Orca en Linux) lo recorre y lo convierte en voz. Lo que no está en el árbol, para esa persona, no existe.

*Diagrama: **Del DOM a la voz.** Cuatro columnas de izquierda a derecha. Primera, el DOM del panel: un `<button aria-expanded="false">Acciones</button>` con su `aria-label`. Segunda, el nodo del árbol de accesibilidad que arma el navegador, con tres renglones: rol «botón», nombre «Acciones del pedido 59530», estado «contraído». Tercera, la API de accesibilidad del sistema operativo (UI Automation, NSAccessibility, AT-SPI). Cuarta, el lector de pantalla, que dice «Acciones del pedido 59530, botón de menú, contraído». Debajo, una franja: «lo que no está en el árbol, el lector no lo puede decir»; un `<div>` con `onClick` aparece en el árbol como texto suelto, sin rol de botón.* ([ver el diagrama](https://aaramirez.github.io/frontend/09-accesibilidad.html#09-diagrama-1))

En las herramientas de desarrollo del navegador (las **DevTools**) el árbol se puede mirar. En Chrome y Edge, el panel Elementos tiene una pestaña «Accesibilidad» que muestra, para el nodo elegido, su rol, su nombre y de dónde salió ese nombre; Firefox tiene un inspector de accesibilidad propio. Es la primera herramienta para entender qué oye una persona, y la usarás en la práctica de este capítulo.

## La primera regla de ARIA: no usar ARIA si hay un elemento nativo

**WAI-ARIA** (*Web Accessibility Initiative – Accessible Rich Internet Applications*, aplicaciones de internet enriquecidas y accesibles) es la especificación del W3C que agrega al HTML atributos para describir roles, estados y propiedades que el HTML no tiene. Su versión vigente, la 1.2, es Recomendación del W3C desde el 6 de junio de 2023. ARIA solo cambia lo que el navegador pone en el árbol de accesibilidad: **no agrega comportamiento**. Un `role="button"` hace que el lector diga «botón», pero no hace que el elemento reciba el foco, ni que responda a Enter, ni que se pueda deshabilitar.

Por eso la nota del W3C *Using ARIA* empieza con una regla que se cita tanto que tiene nombre: la **primera regla de ARIA**. Si puedes usar un elemento o un atributo nativo de HTML que ya tiene la semántica y el comportamiento que necesitas, úsalo, en lugar de tomar otro elemento y agregarle un rol, un estado o una propiedad de ARIA. La misma comunidad lo resume con otra frase: ningún ARIA es mejor que un ARIA mal puesto.

Mira lo que cuesta imitar un botón:

```
// Lo que hay que escribir para que un <div> se porte (casi) como un botón
<div
  role="button"
  tabIndex={0}
  aria-disabled={deshabilitado}
  onClick={deshabilitado ? undefined : cancelar}
  onKeyDown={(e) => {
    if (deshabilitado) return;
    if (e.key === "Enter") cancelar();
    if (e.key === " ") { e.preventDefault(); cancelar(); } // y el botón real actúa al soltar Espacio, no al apretar
  }}
>
  Cancelar
</div>

// Lo mismo, con el elemento nativo
<button type="button" disabled={deshabilitado} onClick={cancelar}>Cancelar</button>
```

El `<button>` trae gratis el foco con Tab, la activación con Enter y con Espacio, el rol, el estado deshabilitado (y el foco que lo salta), el envío de formularios cuando corresponde y el estilo del sistema en el modo de alto contraste de Windows. Lo mismo vale para `<a href>` (navegar), `<input type="checkbox">` (marcar), `<select>` (elegir de una lista), `<details>` y `<summary>` (mostrar y ocultar) y, desde 2022 en todos los navegadores principales, `<dialog>` para los diálogos.

*Diagrama: **Lo que trae `<button>` y lo que hay que imitar con un `<div>`.** Una tabla con seis filas y dos columnas. Filas: «recibe el foco con Tab», «se activa con Enter», «se activa con Espacio», «el lector dice "botón"», «se puede deshabilitar», «se ve en el modo de alto contraste». En la columna `<button>`, seis marcas verdes con la palabra «nativo». En la columna `<div onClick>`, seis cruces naranjas, y al lado de cada una lo que hay que agregar a mano: `tabIndex={0}`, `onKeyDown` para Enter, `onKeyDown` para Espacio y `preventDefault`, `role="button"`, `aria-disabled` y quitar el manejador, y «no se puede del todo». Al pie: «la primera regla de ARIA: si hay un elemento nativo, úsalo».* ([ver el diagrama](https://aaramirez.github.io/frontend/09-accesibilidad.html#09-diagrama-2))

¿Cuándo hace falta ARIA, entonces? Cuando el patrón no existe en HTML: un menú de acciones, unas pestañas, un árbol desplegable, un cuadro combinado con sugerencias, una cuadrícula editable. Y para conectar piezas que el HTML no conecta: el texto que describe a un diálogo, el botón que controla a un panel, la región que hay que anunciar. Para esos casos, el W3C publica la **APG** (*ARIA Authoring Practices Guide*, guía de prácticas de autoría con ARIA): un catálogo de patrones con los roles que lleva cada uno, el teclado que espera la persona y ejemplos que funcionan. El menú del panel sigue el patrón «Menu Button» de la APG, y el diálogo, el patrón «Dialog (Modal)».

## Roles, estados y propiedades

ARIA tiene tres tipos de atributos, y conviene distinguirlos porque cambian con distinta frecuencia:

- **Rol** (*role*): qué es el elemento. Se pone una vez y no cambia: `role="menu"`, `role="menuitem"`, `role="dialog"`, `role="status"`.
- **Estado** (*state*): una condición que cambia mientras la persona usa la interfaz. `aria-expanded` (abierto o cerrado), `aria-pressed` (un botón que se queda apretado), `aria-checked`, `aria-busy` (algo se está cargando), `aria-invalid` (el campo tiene un error).
- **Propiedad** (*property*): una característica más estable, casi siempre una relación con otro elemento. `aria-label` (el nombre, cuando no hay texto visible que sirva), `aria-labelledby` y `aria-describedby` (el nombre o la descripción están en otro elemento, por su `id`), `aria-controls` (este botón controla aquel panel), `aria-haspopup` (este botón abre un menú o un diálogo).

En React, los atributos `aria-*` se escriben igual que en HTML, con guion: `aria-expanded={abierto}`. El rol de cada fila del panel ya lo dan los elementos nativos de la tabla (`<table>`, `<caption>`, `<th scope="col">`); ARIA aparece solo en el menú «Acciones» de cada pedido, que es así:

```
<button
  aria-label={`Acciones del pedido ${pedidoId}`}   // nombre: empieza con el texto visible
  aria-haspopup="menu"                            // propiedad: abre un menú
  aria-expanded={abierto}                         // estado: cambia al abrir y cerrar
  aria-controls={idMenu}                          // propiedad: cuál es el menú
>
  Acciones
</button>
<ul id={idMenu} role="menu" aria-label={`Acciones del pedido ${pedidoId}`} hidden={!abierto}>
  <li role="menuitem" tabIndex={-1}>Ver detalle</li>
  <li role="menuitem" tabIndex={-1}>Cancelar pedido</li>
</ul>
```

Dos detalles de ese código salen de reglas de WCAG, las **Pautas de Accesibilidad para el Contenido Web** (*Web Content Accessibility Guidelines*), la norma del W3C con la que se mide si algo es accesible; su versión 2.2 es Recomendación desde el 5 de octubre de 2023. El primero: el botón dice «Acciones» en pantalla, pero en la tabla hay diez botones iguales, así que su nombre accesible agrega el número de pedido. Ese nombre **empieza con el texto visible** porque quien maneja la computadora con la voz dice lo que ve («clic en Acciones») y el sistema tiene que encontrarlo (criterio 2.5.3, «Etiqueta en el nombre»). El segundo: el estado del pedido (pagado, entregado, cancelado) se escribe con palabras además del color, porque el color solo no puede ser la única forma de dar una información (criterio 1.4.1).

*Diagrama: **Anatomía del botón de menú.** A la izquierda, el botón «Acciones» con tres etiquetas que lo señalan: `aria-haspopup="menu"` (propiedad), `aria-expanded="true"` (estado, en naranja porque cambia) y `aria-controls` con una flecha punteada hacia la lista. A la derecha, la lista abierta con `role="menu"` y sus dos opciones `role="menuitem"`: «Ver detalle», con el foco (anillo azul), y «Cancelar pedido». Abajo, el teclado del patrón: Enter, Espacio o ↓ abren y enfocan la primera opción; ↑ abre en la última; ↓ y ↑ recorren dando la vuelta; Inicio y Fin saltan; Escape cierra y devuelve el foco al botón; Tab cierra y sigue.* ([ver el diagrama](https://aaramirez.github.io/frontend/09-accesibilidad.html#09-diagrama-3))

El mayor riesgo con ARIA es mentir. Un `role="menu"` le promete al lector de pantalla que las flechas recorren las opciones, y muchos lectores cambian de modo al entrar en un menú: si el código no maneja las flechas, la persona queda atrapada en algo que dice ser un menú y no responde. Un `aria-expanded` que no se actualiza dice «contraído» con el menú abierto. Por eso la APG no da solo los roles: da el teclado completo de cada patrón, y el componente no está terminado hasta que lo cumple.

## Manejo del foco: diálogos, menús y cambios de pantalla

El **foco** (*focus*) es el elemento que recibe lo que se escribe con el teclado. Con el ratón, la persona apunta donde quiere. Con el teclado o con un lector de pantalla, la persona está **donde está el foco**, y todo lo que hace parte de ahí. Si el foco queda en un elemento que se borró del DOM, el navegador lo devuelve al principio de la página, y la persona que estaba en la fila 7 de la tabla tiene que volver a recorrerla entera. Manejar el foco es decidir, en cada cambio de pantalla, adónde va.

### El diálogo

Cuando Olga abre el diálogo «Cancelar el pedido 59530», cuatro cosas tienen que pasar, y son las que pide el patrón de la APG:

1. **Al abrir, el foco entra al diálogo.** Va al primer control, o al menos destructivo cuando la acción no se puede deshacer: en el panel, «No, volver».
2. **Mientras está abierto, el foco no vuelve a la página tapada.** Tab y Mayúsculas+Tab recorren los controles del diálogo (con `<dialog>`, el navegador puede pasar también por su propia barra de direcciones), y lo que está detrás no se puede enfocar ni leer: queda **inerte** (*inert*).
3. **Escape cierra.**
4. **Al cerrar, el foco vuelve a donde estaba**: al botón «Acciones» del pedido 59530, no al principio de la página.

Hace unos años, todo eso se programaba a mano con una **trampa de foco** (*focus trap*) y `aria-hidden` en el resto de la página. Hoy el elemento `<dialog>` con su método `showModal()` hace la parte difícil: vuelve inerte todo lo demás, pone el rol `dialog` y la marca de modal en el árbol de accesibilidad, cierra con Escape (disparando el evento `cancel`) y dibuja un fondo (`::backdrop`). El atributo `inert`, que vuelve inerte cualquier parte de la página, está en todos los navegadores principales desde 2023, para los casos en que no se usa `<dialog>`.

```
useEffect(() => {
  const dlg = ref.current;
  if (abierto) {
    volverA.current = document.activeElement;           // quién tenía el foco: el botón «Acciones»
    if (!dlg.open) dlg.showModal();                     // el resto de la página queda inerte
    dlg.querySelector("[data-foco-inicial]")?.focus();  // 1. el foco va a «No, volver»
  } else if (dlg.open) {
    dlg.close();
    volverA.current?.focus();                           // 4. el foco vuelve al botón
  }
}, [abierto]);
```

El navegador ya mueve el foco al abrir y lo devuelve al cerrar, pero el panel lo hace también de forma explícita, por dos razones: para elegir el control (el navegador elige el primero, que podría ser «Sí, cancelar») y para que funcione igual en todas partes, incluido jsdom, el DOM simulado donde corren las pruebas. El diálogo toma su nombre del título (`aria-labelledby`) y su descripción del párrafo que explica la consecuencia (`aria-describedby`): al abrirse, el lector dice las dos cosas.

*Diagrama: **El foco en un diálogo.** Tres participantes con sus líneas de vida: la persona con el teclado, el botón «Acciones» del pedido 59530 y el diálogo. ① La persona elige «Cancelar pedido» en el menú: el menú se cierra y el foco vuelve al botón. ② `showModal()`: el diálogo se abre, la página detrás queda inerte (sombreada) y el foco salta a «No, volver»; el lector dice el título y la descripción. ③ Tab y Mayúsculas+Tab recorren «No, volver» y «Sí, cancelar el pedido», con una flecha circular que nunca entra a la página tapada. ④ Escape: evento `cancel`, el diálogo se cierra. ⑤ El foco vuelve al botón «Acciones» del pedido 59530. A la derecha, en naranja, lo que pasa si falta cada paso: «sin ②, el foco se queda detrás»; «sin inerte, Tab llega a la tabla tapada»; «sin ⑤, el foco cae al principio de la página».* ([ver el diagrama](https://aaramirez.github.io/frontend/09-accesibilidad.html#09-diagrama-4))

### El menú y los cambios de pantalla

El menú «Acciones» sigue la misma idea con otra técnica. Los elementos del menú tienen `tabIndex={-1}`: se pueden enfocar con código, pero Tab no se detiene en ellos. Al abrir, el componente enfoca la primera opción; las flechas mueven el foco de una a otra. Se llama **foco itinerante** (*roving tabindex*): el grupo entero es una sola parada de Tab, y adentro se navega con flechas. Al elegir una opción, el menú se cierra y el foco vuelve al botón **antes** de ejecutar la acción, para que el diálogo que se abre después sepa adónde devolverlo.

El tercer caso es el cambio de pantalla completo. Cuando la agente elige «Ver detalle», la tabla desaparece y en su lugar aparece la ficha del pedido. Para quien ve, es obvio. Para el lector de pantalla, el botón que tenía el foco dejó de existir y no hubo ningún aviso. La solución del panel es mover el foco al título nuevo, que tiene `tabIndex={-1}` para poder recibirlo:

```
useEffect(() => {
  if (detalle) tituloDetalle.current?.focus();          // la pantalla nueva empieza en su <h1>
  else if (volverAPedido.current) {                      // de vuelta en la lista, al botón del pedido que se miró
    document.querySelector(`[data-menu-pedido="${volverAPedido.current}"]`)?.focus();
  }
}, [detalle]);
```

En una aplicación con rutas (React Router, TanStack Router o el enrutador de Next.js), la regla es la misma en cada navegación: actualizar el `document.title` y llevar el foco al `<h1>` de la página nueva, o anunciar la navegación en una región viva. Algunos enrutadores lo hacen solos y otros no; vale la pena comprobarlo con el teclado.

## Navegar solo con el teclado

La prueba más barata y más reveladora de accesibilidad no necesita ninguna herramienta: desenchufar el ratón y usar la aplicación. Las teclas son pocas. **Tab** avanza al siguiente elemento enfocable y **Mayúsculas+Tab** retrocede. **Enter** activa enlaces y botones, y **Espacio** activa botones y casillas. Las **flechas** se mueven dentro de un grupo (opciones de un `<select>`, botones de radio, un menú). **Escape** cierra lo que se abrió. Cuatro criterios de WCAG resumen lo que tiene que cumplir el recorrido:

- **2.1.1 Teclado**: todo lo que se hace con el ratón se puede hacer con el teclado.
- **2.1.2 Sin trampas para el foco**: si el foco entra a un componente, puede salir con el teclado (el diálogo modal «atrapa» el foco a propósito, pero Escape lo deja salir).
- **2.4.3 Orden del foco**: el foco recorre la página en un orden que conserva el sentido. Se rompe con `tabindex` positivos o con un CSS que reordena visualmente lo que en el DOM está en otro orden.
- **2.4.7 Foco visible**: siempre se ve dónde está el foco. Y su pariente nuevo de WCAG 2.2, **2.4.11 Foco no oculto**: el elemento enfocado no puede quedar tapado del todo por una barra fija o un aviso flotante.

El error más común del último punto tiene una línea: `*:focus { outline: none; }`, escrita porque el contorno «se ve feo» cuando se hace clic. La solución moderna es la pseudoclase `:focus-visible`, que el navegador aplica solo cuando el foco llegó por teclado: el panel dibuja un contorno de 3 px con `:focus-visible` y el clic con ratón no lo muestra.

> **Laboratorio interactivo: Navega el panel solo con el teclado: encuentra dónde se pierde el foco y arréglalo**
>
> Un panel simulado con el filtro, tres pedidos y el diálogo de cancelación, hecho con los cinco errores del capítulo. Usa los botones Tab, Mayúsculas+Tab, Enter y Escape (como si fueran las teclas) e intenta cancelar el pedido 59530. La lectura dice dónde está el foco después de cada tecla y qué salió mal. Marca cada arreglo y vuelve a intentarlo, hasta que el recorrido completo funcione.
>
> Un panel simulado (no es el DOM real de esta página). Los botones de abajo hacen de teclas. Empieza con los cinco errores; marca los arreglos y prueba otra vez.
>
> Se usa en la página: https://aaramirez.github.io/frontend/09-accesibilidad.html#09-lab-1

### Práctica (en la terminal): El panel accesible y el panel «a la rápida», solo con el teclado

Vas a levantar la API simulada y el panel del capítulo, y vas a recorrer con el teclado las dos versiones de la misma pantalla. Necesitas Node 22.18 o más nuevo y un navegador. Si ya tienes `panel-ejemplo` con `npm install` hecho de un capítulo anterior, entra en la carpeta y empieza por `npm run api`.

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

Deja esa terminal abierta. En una segunda terminal, dentro de `panel-ejemplo`, levanta el panel:

```
npx vite cap09_accesibilidad --config vite.config.js
```

1. Abre `http://localhost:5173/` y haz clic en la barra de direcciones; desde ahí, solo teclado. Con Tab llega al filtro «Estado», cámbialo con las flechas y vuelve a «Todos».
2. Sigue con Tab hasta «Acciones» del pedido 59530. Ábrelo con Enter, baja con la flecha a «Cancelar pedido» y confirma con Enter. Fíjate dónde queda el foco y pulsa Escape.
3. Repite, esta vez con el pedido 59521, y confirma con «Sí, cancelar el pedido».
4. Abre `http://localhost:5173/?version=mala` e intenta lo mismo.

**Qué observar:** en la versión accesible, el contorno azul siempre dice dónde estás; el diálogo recibe el foco en «No, volver», Escape lo cierra y el foco vuelve al mismo botón «Acciones». El pedido 59521 está `entregado`: la API responde `409 pedido-no-cancelable` y el error aparece en rojo arriba de la tabla. En la versión mala no hay contorno, Tab salta del filtro a la barra del navegador porque los «Cancelar» son textos con `onClick`, y no hay forma de cancelar un pedido sin ratón. Con el ratón, las dos versiones parecen iguales.

## Regiones vivas: avisos para el lector de pantalla

Hay cambios que no merecen mover el foco: el filtro terminó de cargar, el pedido se canceló, falló la conexión. Mover el foco a cada aviso sería como si alguien te arrancara el libro de las manos para leerte un cartel. Para eso existen las **regiones vivas** (*live regions*): zonas de la página que el lector de pantalla vigila y cuyos cambios anuncia sin mover el foco. WCAG lo pide en el criterio 4.1.3, **Mensajes de estado**, agregado en la versión 2.1: los mensajes de estado tienen que poder anunciarse sin recibir el foco.

Una región viva se declara con `aria-live`, y tiene dos niveles:

- `aria-live="polite"` (cortés): espera a que el lector termine lo que está diciendo. Es el normal. El rol `status` lo trae incluido.
- `aria-live="assertive"` (enérgico): interrumpe. Solo para lo que no puede esperar, como un error que impide seguir. El rol `alert` lo trae incluido.

El panel tiene una de cada una, juntas sobre la tabla:

```
<p role="status" className="aviso">{mensaje}</p>      {/* «Se muestran 10 de 40 pedidos.», «El pedido 59530 quedó cancelado.» */}
<p role="alert" className="aviso aviso-error">{error}</p>  {/* «El pedido 59521 está entregado y ya no se puede cancelar.» */}
```

La regla que más se rompe: **la región tiene que existir antes que el mensaje**. El lector vigila los cambios dentro de una región que ya conoce; si la región aparece en el DOM junto con su texto (un `{error && <p role="alert">…}`), muchos lectores no la anuncian. Por eso los dos párrafos se dibujan siempre, vacíos, y lo que cambia es su contenido. Dos reglas más: el mensaje tiene que ser corto y completo («El pedido 59530 quedó cancelado.», no «Listo»), y no se abusa: una región que cambia con cada tecla vuelve inutilizable al lector. Para estados que no son mensajes, como una tabla que se está recargando, está `aria-busy="true"`, que le dice al lector que espere antes de leer esa parte.

*Diagrama: **Cortés o enérgico.** Una línea de tiempo horizontal con lo que dice el lector de pantalla. Arriba, la persona recorre la tabla y el lector va leyendo «59534, 12-10-2026, entregado…». En el segundo 2 llega un cambio a la región `role="status"` («El pedido 59530 quedó cancelado.»): el mensaje entra a una cola y se dice cuando termina la frase en curso. Abajo, en otra fila, llega un cambio a `role="alert"` («El pedido 59521 está entregado y ya no se puede cancelar.»): corta la frase en curso (marca naranja) y se dice de inmediato. A la derecha, una regla en un recuadro: «la región existe vacía desde el primer render; cambia su texto, no su presencia».* ([ver el diagrama](https://aaramirez.github.io/frontend/09-accesibilidad.html#09-diagrama-5))

> **Laboratorio interactivo: Un lector de pantalla simulado: lo que oye una persona al abrir un diálogo, con y sin ARIA**
>
> Elige cómo está hecho el diálogo de cancelación (un `<div>` sin nada, un `<div>` con `role="dialog"` que no mueve el foco, el `<dialog>` nativo con el foco al abrir, o el nativo con descripción y región viva) y recorre los pasos: abrir el diálogo, Tab, confirmar y escuchar el resultado. A la izquierda ves el árbol de accesibilidad de cada momento; a la derecha, la transcripción de lo que diría el lector. Simulado: cada lector real lo dice con sus propias palabras.
>
> El pedido 59530 (48,90 USD). El foco empieza en el botón «Acciones del pedido 59530», desde donde se eligió «Cancelar pedido». Simulado: la transcripción imita a un lector de pantalla típico.
>
> Se usa en la página: https://aaramirez.github.io/frontend/09-accesibilidad.html#09-lab-2

### Práctica (en el navegador): El árbol de accesibilidad y un lector de pantalla de verdad

Con el panel del capítulo levantado como en la práctica anterior, vas a mirar el árbol de accesibilidad en las DevTools y a escuchar el panel con el lector de pantalla que trae tu sistema. No hay que instalar nada: Windows trae Narrador, macOS trae VoiceOver y en muchas distribuciones de Linux con GNOME viene Orca.

1. En `http://localhost:5173/`, abre las DevTools (F12), elige con el selector el botón «Acciones» del pedido 59530 y busca la pestaña «Accesibilidad» del panel Elementos. Anota su rol, su nombre y su estado. Ábrelo con Enter y mira cómo cambia el estado.
2. Haz lo mismo en `http://localhost:5173/?version=mala` con el texto «Cancelar» de la primera fila.
3. Enciende el lector: en Windows, Ctrl+Windows+Enter (Narrador); en macOS, Cmd+F5 (VoiceOver); en Linux con GNOME, Super+Alt+S (Orca). Recorre con Tab la versión accesible, cancela el pedido 59530 y escucha. Vuelve a apagarlo con la misma combinación.

**Qué observar:** el botón accesible tiene rol «button», nombre «Acciones del pedido 59530» (calculado del `aria-label`) y el estado expandido cambia de `false` a `true`. El «Cancelar» de la versión mala aparece como texto genérico, sin rol ni posibilidad de foco. Con el lector encendido, al abrir el diálogo se oye su título y su descripción, y al confirmar se oye «El pedido 59530 quedó cancelado.» sin que el foco se haya movido: es la región `status`. Las palabras exactas cambian de un lector a otro.

## Auditar con axe y Lighthouse. La accesibilidad del marcado está en Páginas web

Revisar a mano cada pantalla en cada versión no escala. Para lo que se puede comprobar con reglas existe **axe-core**, un motor de reglas de accesibilidad de código abierto, publicado por la empresa Deque Systems. Recorre el DOM y aplica reglas como «todo `<select>` tiene nombre», «el contraste del texto alcanza 4,5:1», «no hay `id` repetidos», «los atributos `aria-*` existen y tienen valores válidos». Lo usan las extensiones axe DevTools, el panel Lighthouse de Chrome (que calcula su nota de accesibilidad como un promedio ponderado de auditorías basadas en axe) y las integraciones con las bibliotecas de pruebas. En el proyecto, `axe-core` ya está instalado, y el panel lo puede correr de dos formas.

**En el navegador.** Si la dirección lleva `?auditar`, el panel carga axe-core con un `import()` dinámico (no pesa en la carga normal), lo corre sobre la página entera y escribe en la consola cuántas reglas se incumplen y cuáles. En esta máquina, con Chrome, el panel accesible da `0 reglas incumplidas` y la versión mala da cuatro: `landmark-one-main` (no hay región principal), `page-has-heading-one` (no hay `<h1>`), `region` (hay contenido fuera de toda región) y `select-name` (el filtro no tiene nombre).

**En las pruebas.** El mismo motor corre dentro de Vitest, sobre el DOM simulado de jsdom, después de montar el componente. Así cada cambio al panel pasa por la auditoría antes de llegar a nadie:

```
import axe from "axe-core";

it("axe-core no encuentra infracciones", async () => {
  const { container } = await montar();                 // el panel con una API falsa y dos pedidos
  const { violations } = await axe.run(container);
  expect(violations.map((v) => v.id)).toEqual([]);
});
```

jsdom no calcula estilos ni dibuja, así que axe no puede medir el contraste dentro de las pruebas: esa regla queda como «incompleta» y se revisa en el navegador. Cómo se combinan estas pruebas con Testing Library y Playwright, y cómo entran como un paso obligatorio de la integración continua, está en el [capítulo 11](https://aaramirez.github.io/frontend/11-pruebas.html).

Ahora lo importante. La versión mala tiene **seis** errores puestos a propósito: el filtro sin etiqueta, el estado solo con color, «Cancelar» como texto con `onClick`, el diálogo hecho con un `<div>` que no recibe el foco ni deja inerte el resto, el resultado en un texto que nadie anuncia y el contorno de foco borrado. axe en jsdom encuentra **uno**: el filtro sin etiqueta. axe en el navegador encuentra el mismo y tres problemas de estructura que no estaban en la lista. Ninguna de las dos ve que no se puede cancelar un pedido con el teclado. El propio proyecto de axe-core estima que encuentra, en promedio, un 57 % de los problemas de WCAG de forma automática; el resto exige criterio humano: si el orden del foco tiene sentido, si el nombre de un botón dice lo que hace, si el aviso llega en el momento justo.

*Diagrama: **Quién encuentra cada error de la versión mala.** Una tabla de seis filas, una por error: filtro sin etiqueta, estado solo con color, «Cancelar» como `<span>` con `onClick`, diálogo de `<div>` sin foco ni inerte, resultado sin región viva, contorno de foco borrado. Cuatro columnas: «axe en jsdom», «axe en el navegador», «Testing Library, por rol y con el teclado» y «una persona con teclado y lector». La primera fila tiene marca en las cuatro columnas; la tercera, en las dos últimas; las demás, solo en la última. Debajo, una franja aparte con los tres hallazgos extra de axe en el navegador (`landmark-one-main`, `page-has-heading-one`, `region`). Al pie: «axe-core estima que encuentra un 57 % de los problemas; el resto pide una persona».* ([ver el diagrama](https://aaramirez.github.io/frontend/09-accesibilidad.html#09-diagrama-6))

Lighthouse, en las DevTools de Chrome, agrega una nota de 0 a 100 y una lista de lo que conviene revisar a mano. Es útil para comparar versiones y para mostrar avances, pero la nota se calcula solo con las auditorías automáticas que fallan; lo que necesita una persona aparece aparte, sin puntaje, en «Elementos adicionales para revisar manualmente». Una nota de 100 dice que pasaron las reglas, no que la pantalla se pueda usar sin ratón. Por eso la auditoría completa tiene tres capas: las reglas automáticas en cada cambio (axe en las pruebas), las pruebas que recorren el teclado como una persona (Testing Library, `user.tab()` y `user.keyboard()`) y, antes de entregar una pantalla nueva, una persona que la usa con el teclado y con un lector de pantalla.

### Práctica (en la terminal): axe en el navegador, axe en las pruebas y la prueba roja

Vas a correr la auditoría de las dos versiones en el navegador, las pruebas del capítulo y las dos pruebas que fallan a propósito. Necesitas la API y el panel levantados como en la primera práctica, y una tercera terminal en `panel-ejemplo`.

1. Abre `http://localhost:5173/?auditar` y, después, `http://localhost:5173/?version=mala&auditar`, cada una con la consola de las DevTools abierta (F12, pestaña «Consola»). Espera dos segundos.
2. Abre Lighthouse en las DevTools, deja marcada solo la categoría «Accesibilidad» y analiza las dos direcciones (sin `?auditar`). Anota las dos notas.
3. En la tercera terminal, corre las pruebas del capítulo y las dos pruebas rojas:

```
npx vitest run cap09_accesibilidad
npx vitest run --config cap09_accesibilidad/vitest.rojo.config.js
```

**Qué observar:** en la consola, `axe-core 4.14.1: 0 reglas incumplidas` en la versión accesible y `4 reglas incumplidas landmark-one-main (1), page-has-heading-one (1), region (1), select-name (1)` en la mala. En Lighthouse, la versión mala pierde puntos solo por reglas automáticas como las de axe (el filtro sin nombre, por ejemplo); los «Cancelar» que no se alcanzan con el teclado no le restan nada, y la revisión del teclado figura en la lista de elementos para revisar a mano. Las pruebas del capítulo terminan con `Tests 6 passed (6)` (jsdom avisa que no implementa `getContext()` del lienzo; axe lo intenta y sigue). Las rojas fallan las dos: la de axe con `expected [ 'select-name (1)' ] to deeply equal []`, un solo hallazgo de seis errores; la del teclado, porque después de dos Tab el foco no llega a «Cancelar».

> **En la práctica.** Pocos equipos escriben a mano un menú o un diálogo accesible: usan bibliotecas de componentes que ya implementan los patrones de la APG y dejan el estilo libre. React Aria, de Adobe, ofrece hooks y componentes con el teclado, el foco y los anuncios resueltos, probados con varios lectores de pantalla; Radix UI y Headless UI hacen lo mismo con otros enfoques. Los sistemas de diseño públicos, como el del gobierno del Reino Unido (GOV.UK Design System), documentan junto a cada componente cómo se probó con tecnologías de apoyo. Olga puede tomar una de esas bibliotecas para el panel, y aun así necesita saber lo de este capítulo: para elegir bien, para no romper con su propio código lo que la biblioteca resolvió y para revisar, con el teclado y con axe, que el resultado se puede usar.

## Lo que te llevas

**Usar elementos nativos primero y manejar el foco en cada cambio de pantalla.** Una aplicación cambia sin recargarse, y cada cambio es invisible para el lector de pantalla y peligroso para el foco del teclado si nadie lo maneja. El navegador traduce el DOM a un árbol de accesibilidad con roles, nombres y estados; ARIA cambia ese árbol, pero no agrega comportamiento, y por eso la primera regla es usar `<button>`, `<select>`, `<table>` y `<dialog>` antes que ARIA. ARIA queda para los patrones que el HTML no tiene, como el menú de acciones, siguiendo la APG con su teclado completo. El diálogo recibe el foco al abrir, deja inerte lo demás, cierra con Escape y devuelve el foco al botón que lo abrió; el cambio de pantalla lleva el foco al título nuevo; los avisos van en regiones vivas que existen desde el principio. Y la auditoría tiene tres capas: axe en cada cambio, pruebas que recorren el teclado y una persona con un lector de pantalla, porque las reglas automáticas encuentran solo una parte. En el capítulo siguiente, el mismo panel con 10 000 pedidos: cómo se mide y se mejora lo rápido que carga y responde.

## Pruébate

### Pruébate

- **¿Por qué `role="button"` en un `<div>` no lo convierte en un botón?**
  Respuesta: Porque ARIA solo cambia lo que el navegador pone en el árbol de accesibilidad: el lector dirá «botón», pero el `<div>` no recibe el foco con Tab, no responde a Enter ni a Espacio y no se puede deshabilitar. Todo eso hay que programarlo a mano; `<button>` lo trae.
- **¿Qué diferencia hay entre un estado y una propiedad de ARIA? Da un ejemplo de cada uno en el menú del panel.**
  Respuesta: El estado cambia mientras se usa la interfaz (`aria-expanded`, que pasa de `false` a `true` al abrir el menú); la propiedad es más estable y suele describir una relación (`aria-controls`, que dice cuál es la lista que el botón abre, o `aria-haspopup`).
- **¿Adónde va el foco al cerrar el diálogo de cancelación, y por qué no al principio de la página?**
  Respuesta: Al botón «Acciones» del pedido 59530, que es donde estaba antes de abrirlo. Si cae al principio de la página, la persona que usa el teclado o un lector pierde su lugar y tiene que recorrer otra vez la tabla.
- **¿Por qué el párrafo con `role="status"` se dibuja vacío desde el principio, en lugar de aparecer junto con el mensaje?**
  Respuesta: Porque los lectores de pantalla anuncian los cambios dentro de una región viva que ya conocen; si la región aparece en el DOM junto con su texto, muchos no la anuncian.
- **axe-core no encuentra infracciones en una pantalla. ¿Ya es accesible?**
  Respuesta: No necesariamente. axe comprueba reglas automáticas (y estima encontrar un 57 % de los problemas); no sabe si el orden del foco tiene sentido, si se puede completar la tarea con el teclado ni si los avisos llegan a tiempo. En la versión mala del panel encontró uno solo de sus seis errores.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre los niveles A, AA y AAA de WCAG, y por qué la mayoría de las leyes y contratos piden el nivel AA?
   Pista: busca «WCAG conformance levels».
2. ¿Qué es el Acta Europea de Accesibilidad (*European Accessibility Act*) y desde qué fecha obliga a las tiendas en línea que venden en la Unión Europea?
   Pista: busca «European Accessibility Act e-commerce 2025».
3. ¿Qué son el modo de exploración y el modo de foco de lectores como NVDA y JAWS, y por qué cambian lo que hacen las flechas?
   Pista: busca «NVDA browse mode focus mode».
4. ¿Cómo calcula WCAG la relación de contraste entre dos colores, y de dónde salen los umbrales 4,5:1 y 3:1?
   Pista: busca «WCAG relative luminance contrast ratio».
5. ¿Qué es la preferencia `prefers-reduced-motion` y qué animaciones de una aplicación conviene apagar cuando está activa?
   Pista: busca «prefers-reduced-motion vestibular».

## Para saber más

### Para saber más

- [Using ARIA](https://www.w3.org/TR/using-aria/) · la nota del W3C con la primera regla de ARIA y las otras cuatro, en inglés
- [Dialog (Modal) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) · el patrón de la APG: roles, foco y teclado del diálogo, con un ejemplo que funciona, en inglés
- [Menu Button Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/) · el patrón del botón de menú que sigue el panel, en inglés
- [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) · la norma, con los criterios citados en el capítulo, en inglés
- [<dialog>: el elemento de diálogo](https://developer.mozilla.org/es/docs/Web/HTML/Element/dialog) · la referencia de MDN: showModal(), el evento cancel y la accesibilidad
- [axe-core](https://github.com/dequelabs/axe-core) · el motor de reglas, su lista de reglas y cómo integrarlo en las pruebas, en inglés

---

# Rendimiento: Core Web Vitals

*El equipo de atención de Tienda Ejemplo se queja de que el panel de pedidos tarda en abrir y que, al buscar, las letras aparecen con retraso. Olga Montoya podría adivinar la causa y optimizar por intuición; en lugar de eso, mide. Este capítulo enseña las tres métricas con que hoy se juzga la experiencia de una página (LCP, INP y CLS), cómo medirlas en el laboratorio y con las personas que usan el panel, y las técnicas que más las mueven: presupuestos de tamaño, división de código, imágenes y fuentes, virtualización de una lista de 10 000 pedidos y renders de más. Todas las cifras se midieron en esta máquina, con el proyecto del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/10-rendimiento.html.

## Las Core Web Vitals: LCP, INP y CLS

El panel de pedidos ya se puede usar con el teclado y con un lector de pantalla. Ahora el equipo de atención tiene otra queja: con un año de pedidos cargados, la lista tarda en aparecer y, al escribir en el buscador, las letras se quedan atrás de los dedos. Olga Montoya, la desarrolladora del panel, arma una versión de prueba con **10 000 pedidos simulados** (del 70001 al 80000, siempre los mismos) para reproducir el problema. Antes de tocar una línea, decide qué va a medir.

> **Imagínalo así.** Piensa en un restaurante. Lo que recuerdas no es cuántos cocineros tenía ni qué horno usaba, sino tres momentos: cuánto tardó en llegar el plato principal, cuánto tardó el mozo en reaccionar cada vez que levantaste la mano, y si en medio de la comida alguien movió tu plato sin avisar. Un restaurante puede tener la mejor cocina del mundo y fallar en los tres.

Google propuso en 2020 un conjunto pequeño de métricas centradas en la persona, las **Core Web Vitals** (métricas web esenciales), y hoy son tres, una por cada momento del restaurante:

- **LCP** (*Largest Contentful Paint*, el pintado del contenido más grande): cuánto tarda en dibujarse el elemento más grande de la pantalla inicial, sea un texto, una imagen o un video. Responde «¿ya cargó lo que vine a ver?». Bueno: hasta 2,5 segundos.
- **INP** (*Interaction to Next Paint*, de la interacción al siguiente pintado): cuánto tarda la página en mostrar una respuesta visible después de un clic, un toque o una tecla. Se observan todas las interacciones de la visita y se informa una de las peores. Responde «¿reacciona cuando la uso?». Bueno: hasta 200 milisegundos.
- **CLS** (*Cumulative Layout Shift*, el desplazamiento acumulado del diseño): cuánto se mueve el contenido sin que la persona lo pida, por ejemplo cuando una imagen sin tamaño empuja la tabla hacia abajo justo cuando ibas a tocar un botón. Es un número sin unidad. Bueno: hasta 0,1.

INP es la más joven: el 12 de marzo de 2024 reemplazó a **FID** (*First Input Delay*, la demora de la primera entrada), que solo medía cuánto esperaba la **primera** interacción para empezar a atenderse, y no lo que tardaba en verse la respuesta ni las interacciones siguientes. Una página podía tener un FID excelente y ser lentísima al escribir en un buscador, que es justo la queja del equipo de atención.

Cada métrica tiene tres franjas, las que publica web.dev y usa la biblioteca `web-vitals`: «bueno», «necesita mejorar» y «malo».

| Métrica | Bueno | Necesita mejorar | Malo |
|---|---|---|---|
| LCP | hasta 2,5 s | hasta 4 s | más de 4 s |
| INP | hasta 200 ms | hasta 500 ms | más de 500 ms |
| CLS | hasta 0,1 | hasta 0,25 | más de 0,25 |

Una página «pasa» si el **percentil 75** de sus visitas cae en la franja buena en las tres métricas: tres de cada cuatro personas tuvieron una buena experiencia. Se elige el 75 y no el promedio porque el promedio esconde a quienes la pasan mal (un celular viejo, una red lenta), y se elige el 75 y no el 99 porque el 99 lo deciden casos que nadie puede arreglar.

*Diagrama: **Las tres Core Web Vitals.** Tres barras horizontales, una por métrica, cada una dividida en tres tramos: verde («bueno»), amarillo («necesita mejorar») y naranja («malo»). LCP: 0 a 2,5 s, 2,5 a 4 s, más de 4 s; a su izquierda, la pregunta «¿ya cargó lo que vine a ver?». INP: 0 a 200 ms, 200 a 500 ms, más de 500 ms; «¿reacciona cuando la uso?». CLS: 0 a 0,1, 0,1 a 0,25, más de 0,25; «¿se queda quieto?». Sobre cada barra, un triángulo marca el valor del panel con 10 000 filas medido en esta máquina con el procesador frenado cuatro veces: LCP 6,9 s (naranja), INP 832 ms (naranja), CLS 0,001 (verde). Al pie: «se juzga el percentil 75 de las visitas; INP reemplazó a FID el 12-03-2024».* ([ver el diagrama](https://aaramirez.github.io/frontend/10-rendimiento.html#10-diagrama-1))

Cada métrica se puede descomponer, y la descomposición dice dónde mirar. El LCP es la suma de cuatro tramos: lo que tarda en llegar el primer byte de la página (**TTFB**, *Time to First Byte*), la demora hasta que el navegador empieza a bajar el recurso principal, lo que tarda en bajarlo y la demora hasta que lo dibuja. En una aplicación de React, el último tramo suele ser el más largo: el HTML llega casi vacío y el contenido aparece recién cuando el JavaScript bajó, se ejecutó y React dibujó. El INP también tiene tres partes, que muestra la figura siguiente.

*Diagrama: **Anatomía de una interacción.** Una línea de tiempo horizontal para la tecla «c» en el buscador del panel con 10 000 filas. Arriba, el hilo principal del navegador como una franja con bloques. ① La persona aprieta la tecla. ② **Demora de entrada** (*input delay*): el hilo principal está ocupado con otra tarea y el evento espera. ③ **Procesamiento** (*processing*): corre el manejador `onChange`, React filtra 10 000 pedidos y calcula qué cambió. ④ **Demora de presentación** (*presentation delay*): React quita del DOM las filas que ya no van, el navegador recalcula estilos y diseño y pinta. ⑤ Aparece la letra y la lista filtrada: ahí termina la interacción. Una llave abarca de ① a ⑤ con el rótulo «INP = lo que tarda esto en las peores interacciones de la visita». A la derecha, el umbral: 200 ms.* ([ver el diagrama](https://aaramirez.github.io/frontend/10-rendimiento.html#10-diagrama-2))

## Medir en el laboratorio y medir con usuarios reales

Hay dos maneras de medir, y se necesitan las dos.

**En el laboratorio** (*lab data*): una herramienta carga la página en condiciones fijas (una máquina, una red simulada, un procesador frenado) y la mide. Sirve para comparar antes y después de un cambio, para encontrar la causa y para correr en la integración continua. Las herramientas son conocidas: **Lighthouse**, en las DevTools de Chrome, carga la página y da una nota de 0 a 100 en rendimiento (en su versión 10, la nota pondera LCP un 25 %, CLS un 25 %, el tiempo total de bloqueo un 30 %, y el primer pintado con contenido y el índice de velocidad un 10 % cada uno); el panel **Rendimiento** de las DevTools graba lo que hace el navegador milisegundo a milisegundo y muestra en vivo el LCP, el CLS y el INP de tus propias interacciones. Lighthouse, al cargar la página sin tocarla, no puede medir el INP: en su lugar usa el **TBT** (*Total Blocking Time*, tiempo total de bloqueo), la suma de lo que las tareas largas tienen ocupado el hilo principal, que anticipa un INP malo.

**Con usuarios reales** (*field data*, o RUM, *Real User Monitoring*): el navegador de cada persona mide su propia visita y la manda a un servidor. Es la única medición que refleja los celulares, las redes y las costumbres de uso de verdad, y es la que se juzga con el percentil 75. Chrome publica una muestra anónima de lo que miden sus usuarios en el **CrUX** (*Chrome User Experience Report*, informe de experiencia de usuario de Chrome), con ventanas de 28 días, y PageSpeed Insights lo muestra junto a Lighthouse. Pero el panel de pedidos es una herramienta interna, sin tráfico público: para él, el CrUX no tiene datos, y la medición con usuarios reales la tiene que hacer el propio panel.

Para eso existe `web-vitals`, la biblioteca de JavaScript que mantiene el equipo de Chrome. Usa las mismas API del navegador que las herramientas (`PerformanceObserver` con las entradas de LCP, de eventos y de desplazamientos) y aplica las mismas reglas. El panel del capítulo la usa así:

```
import { onCLS, onINP, onLCP } from "web-vitals";

export function medirVitales(alCambiar) {
  const opciones = { reportAllChanges: true };   // avisa cada cambio, para verlo en vivo
  for (const medir of [onLCP, onINP, onCLS]) {
    medir((m) => {
      const valor = m.name === "CLS" ? m.value.toFixed(3) : `${Math.round(m.value)} ms`;
      console.log(`${m.name}: ${valor} (${m.rating})`);   // rating: "good", "needs-improvement" o "poor"
      alCambiar?.(m);
      // En producción: navigator.sendBeacon("/api/v1/vitales", JSON.stringify(m));
    }, opciones);
  }
}
```

En producción se quita `reportAllChanges` y la biblioteca avisa una sola vez, con el valor final, cuando la pestaña se oculta; `navigator.sendBeacon` manda el dato aunque la página se esté cerrando. El servidor guarda los valores y calcula el percentil 75 por pantalla, por tipo de dispositivo y por versión del panel. La biblioteca ya no trae `onFID`: se quitó junto con la métrica.

*Diagrama: **Laboratorio y usuarios reales.** Dos columnas. A la izquierda, «laboratorio»: una máquina con condiciones fijas (red simulada, CPU ×4) y tres herramientas, Lighthouse (nota y TBT en lugar de INP), el panel Rendimiento (graba la carga y muestra LCP, CLS e INP en vivo) y el script `medir.mjs` del proyecto (Playwright con el Chrome instalado). Debajo, para qué sirve: «comparar antes y después, encontrar la causa, frenar un cambio en la integración continua». A la derecha, «usuarios reales»: muchos teléfonos y computadoras distintos, cada uno con `web-vitals`, que mandan sus valores con `sendBeacon` a un servidor que calcula el percentil 75. Al lado, el CrUX y PageSpeed Insights, con la nota «solo para sitios con tráfico público; el panel interno no aparece». Debajo: «saber cómo le va de verdad a la gente». Una flecha de vuelta une las dos columnas: «lo que el campo dice que está mal, el laboratorio lo reproduce y lo explica».* ([ver el diagrama](https://aaramirez.github.io/frontend/10-rendimiento.html#10-diagrama-3))

El proyecto trae, además, un medidor de laboratorio propio. `medir.mjs` levanta el paquete de producción, abre un Chrome de verdad con Playwright (el que ya tienes instalado: no descarga navegadores), hace una acción y lee lo que informa `web-vitals`. Mide cinco escenarios tres veces cada uno e informa la mediana. Con el procesador frenado cuatro veces, como hace Lighthouse para simular un celular, esta máquina dio:

| Escenario | LCP | INP | Nodos del DOM |
|---|---|---|---|
| lista virtual, escribir «cafetera» | 1,8 s | 112 ms | 154 |
| lista completa, escribir «cafetera» | 6,9 s | 832 ms | 60 027 |
| lista completa con filtro diferido, escribir | 7,3 s | 416 ms | 60 027 |
| lista completa con `memo`, marcar la lista como revisada | 8,2 s | 152 ms | 60 027 |
| lista completa sin `memo`, marcar la lista como revisada | 6,6 s | 480 ms | 60 027 |

Medido el 02-12-2026 con Chrome 158 y `CPU=4`; el CLS fue 0,001 o 0,002 en todos. Fíjate en el LCP de las filas 2, 4 y 5: la carga es la misma (las 10 000 filas; lo que cambia es la acción posterior), y dio entre 6,6 y 8,2 segundos. Medir tiene ruido, y por eso se repite y se informa la mediana. Sin frenar el procesador, las cifras bajan (la lista virtual, 1,1 s y 40 ms; la completa, 2,5 s y 304 ms), pero la proporción se mantiene. Las secciones siguientes explican cada fila.

> **Laboratorio interactivo: Medidor de LCP, INP y CLS: activa y desactiva optimizaciones y mira cómo cambian las métricas**
>
> Una versión del panel con un banner de la campaña arriba, una fuente propia y la lista de 10 000 pedidos. Elige la red y el procesador, activa una por una las optimizaciones del capítulo (virtualizar, dividir el código, dar tamaño al banner, `fetchpriority`, `font-display`, filtro diferido, `memo`) y la interacción que se mide. Las tres métricas cambian de color según sus franjas, y la línea de tiempo muestra de qué está hecho el LCP. Simulado, con un modelo calibrado con las medianas que midió `medir.mjs` en esta máquina.
>
> Modelo simulado del panel con un banner de 1600 × 400 px, una fuente propia y 10 000 pedidos. Calibrado con las medianas de `medir.mjs` en esta máquina (Chrome 158): lista completa con CPU ×4, LCP ≈ 6,9 s e INP ≈ 830 ms; lista virtual, ≈ 1,8 s y ≈ 110 ms.
>
> Se usa en la página: https://aaramirez.github.io/frontend/10-rendimiento.html#10-lab-1

### Práctica (en la terminal): Medir el panel de 10 000 pedidos con Playwright y web-vitals

Vas a armar el paquete de producción del capítulo y a medir sus cinco escenarios en tu Chrome, con y sin el procesador frenado. Necesitas el proyecto con `npm install` hecho y Chrome instalado (Playwright lo usa con `channel: "chrome"`; no descarga navegadores). Desde la carpeta `panel-ejemplo`:

```
# Windows (PowerShell)
npx vite build cap10_rendimiento --config vite.config.js
node cap10_rendimiento/medir.mjs
$env:CPU = "4"
node cap10_rendimiento/medir.mjs
Remove-Item Env:CPU

# macOS y Linux
npx vite build cap10_rendimiento --config vite.config.js
node cap10_rendimiento/medir.mjs
CPU=4 node cap10_rendimiento/medir.mjs
```

1. Espera a que termine cada medición: son quince cargas de página, y con `CPU=4` tarda un par de minutos.
2. Compara, en cada tabla, la fila de la lista virtual con la de la lista completa.
3. Compara las dos últimas filas, que hacen la misma acción con y sin `memo`.

**Qué observar:** la lista virtual tiene 154 nodos en el DOM y la completa, 60 027; con el procesador frenado, la virtual queda en la franja buena en LCP e INP y la completa cae en la mala en las dos. Tus cifras serán otras (otra máquina, otro Chrome, y el ruido de una corrida a otra), pero el orden de las filas debería repetirse. El CLS es casi cero en todos: el panel no tiene imágenes ni contenido que llegue tarde, y por eso el laboratorio de arriba agrega un banner para ver esa métrica moverse.

## Presupuestos de tamaño del paquete

El JavaScript es el recurso más caro que baja una página: además de descargarse, se tiene que interpretar y ejecutar, y en un celular de gama media eso lleva varias veces más que en una computadora de desarrollo. Por eso los equipos que cuidan el rendimiento fijan un **presupuesto de rendimiento** (*performance budget*): un límite, decidido de antemano, para lo que la página puede pesar o tardar. El más simple y el más útil en una aplicación es el del JavaScript que baja en la primera carga, medido comprimido.

Vite ya imprime los tamaños al armar el paquete, sin comprimir y comprimidos con gzip. Para el capítulo, en esta máquina:

```
cap10_rendimiento/dist/index.html                            0.43 kB │ gzip:  0.29 kB
cap10_rendimiento/dist/assets/index-C-Nqnv1v.css             0.97 kB │ gzip:  0.50 kB
cap10_rendimiento/dist/assets/FormularioNuevo-DIgYvNh2.js   67.71 kB │ gzip: 20.22 kB
cap10_rendimiento/dist/assets/index-CCGMCrEX.js            269.87 kB │ gzip: 84.60 kB
```

El archivo principal, con React, React DOM, el virtualizador, `web-vitals` y el panel, pesa 269,87 kB minificado y 84,60 kB comprimido. Vite avisa solo cuando un trozo pasa de 500 kB sin comprimir, un límite pensado para que nadie se olvide de mirar, no un objetivo. Un presupuesto de verdad lo fija el equipo según sus usuarios, y lo hace cumplir una máquina. El proyecto trae uno de juguete en `presupuesto.mjs`: lee `dist/index.html`, suma los `.js` que la página pide de entrada (los trozos que se piden después no cuentan), los comprime con gzip y sale con código 1 si pasan de 90 kB:

```
archivo                                         min kB   gzip kB  carga
FormularioNuevo-DIgYvNh2.js                      67.71     20.05  después
index-CCGMCrEX.js                               269.87     83.74  primera

JavaScript de la primera carga: 83.74 kB gzip; presupuesto: 90 kB → dentro
```

La cifra de gzip no coincide del todo con la de Vite (83,74 frente a 84,60) porque cada uno comprime por su cuenta, con otro nivel. Lo importante es medir siempre con la misma herramienta. Los servidores modernos suelen mandar el JavaScript comprimido con Brotli, que en este archivo baja a unos 72 kB, pero el presupuesto se puede fijar en gzip, que es el caso peor. En la integración continua, un paso como este frena el cambio que agranda el paquete sin que nadie lo decida: es uno de los *quality gates* del [capítulo 12](https://aaramirez.github.io/frontend/12-patrones.html), y cómo se arma la integración continua está en [DevOps](https://aaramirez.github.io/devops/temario.html). Herramientas públicas como `size-limit` o Lighthouse CI hacen lo mismo con más opciones.

### Práctica (en la terminal): Romper el presupuesto: el formulario sin división de código

Vas a comprobar el presupuesto del capítulo, a cambiar la carga diferida del formulario por un `import` común y a ver cómo el paquete se pasa del límite. Necesitas el proyecto con `npm install` hecho. Desde `panel-ejemplo`:

```
npx vite build cap10_rendimiento --config vite.config.js
node cap10_rendimiento/presupuesto.mjs
```

1. Abre `cap10_rendimiento/src/App.jsx` y cambia la línea `const FormularioNuevo = lazy(() => import("./FormularioNuevo.jsx"));` por `import FormularioNuevo from "./FormularioNuevo.jsx";`. Guarda.
2. Vuelve a correr los dos comandos.
3. Deshaz el cambio y córrelos una vez más.

**Qué observar:** con la carga diferida, Vite arma dos archivos y el presupuesto dice `83.74 kB gzip … → dentro` y sale con código 0. Con el `import` común, el formulario y Zod se meten en el archivo principal: Vite muestra un solo `.js` de 336,14 kB (103,86 kB con gzip) y el presupuesto dice `102.83 kB gzip … → EXCEDIDO` y sale con código 1, el que haría fallar la integración continua. Los nombres de los archivos llevan un resumen de su contenido (`index-CCGMCrEX.js`): si el código cambia, el nombre cambia, y el navegador no usa una versión vieja de su caché.

## División de código y carga diferida

El formulario de pedido nuevo se usa unas pocas veces al día; la lista, todo el tiempo. No tiene sentido que cada persona baje, interprete y ejecute el formulario (y Zod, la biblioteca de validación del [capítulo 6](https://aaramirez.github.io/frontend/06-formularios.html)) cada vez que abre el panel. La **división de código** (*code splitting*) parte el paquete en trozos (*chunks*) y la **carga diferida** (*lazy loading*) baja cada trozo recién cuando hace falta. La idea nació con los empaquetadores y con `import()`, la importación dinámica de JavaScript; su historia, de AMD a las rutas que bajan solas, está en [Aplicaciones web, cap. 9](https://aaramirez.github.io/aplicaciones-web/09-modulos-y-carga-diferida.html). En React se hace con dos piezas:

```
import { lazy, Suspense } from "react";

// El empaquetador ve el import() y pone FormularioNuevo.jsx (y lo que importa) en un trozo aparte.
const FormularioNuevo = lazy(() => import("./FormularioNuevo.jsx"));

{nuevo && (
  <Suspense fallback={<p>Cargando el formulario…</p>}>
    <FormularioNuevo onCerrar={() => setNuevo(false)} />
  </Suspense>
)}
```

`React.lazy` recibe una función que devuelve la promesa de un módulo con una exportación por defecto, y devuelve un componente que, la primera vez que se dibuja, dispara la descarga. Mientras llega, el `Suspense` más cercano muestra su `fallback`. La segunda vez, el módulo ya está en memoria y aparece al instante. Con el formulario del pedido 60234 de Renata Ortiz (una «Cafetera modelo A» y una «Olla modelo E», 90,80 USD) en su propio trozo, la primera carga baja 19,26 kB menos comprimidos que con todo junto: un 18,5 % menos de JavaScript para cada persona que solo quiere mirar la lista.

*Diagrama: **Un paquete o dos trozos.** Dos barras horizontales con la misma escala, medidas en esta máquina con `npx vite build`. Arriba, «sin división»: una sola barra de 103,86 kB gzip (336,14 kB minificado) que contiene React, el panel, el formulario y Zod, toda en la primera carga. Abajo, «con React.lazy»: una barra de 84,60 kB gzip (269,87 kB) marcada «primera carga» y, separada por un hueco, otra de 20,22 kB (67,71 kB) marcada «al tocar "Pedido nuevo"». Una línea vertical punteada marca el presupuesto de 90 kB: la barra de arriba la cruza (naranja, «excedido»), la primera de abajo queda antes (verde, «dentro»). Al pie: «19,26 kB menos en la primera carga».* ([ver el diagrama](https://aaramirez.github.io/frontend/10-rendimiento.html#10-diagrama-4))

Dónde partir es una decisión de producto, no técnica. Los cortes que casi siempre convienen son por **ruta** (cada pantalla en su trozo: los enrutadores de React lo hacen con `lazy` en la definición de rutas), por **funcionalidad poco usada** (un editor, un informe con gráficos, un formulario largo) y por **biblioteca pesada** que solo usa una parte (un visor de PDF, un editor de mapas). Partir de más también tiene costo: cada trozo es una petición más y una espera la primera vez. Dos técnicas lo compensan: **precargar** el trozo cuando es probable que se use (al pasar el ratón sobre «Pedido nuevo», un `import("./FormularioNuevo.jsx")` sin esperar el resultado lo deja listo) y dejar que el empaquetador agregue a la página `<link rel="modulepreload">` para los trozos que ya sabe que se necesitarán.

## Imágenes y fuentes

El panel del proyecto no tiene imágenes ni fuentes propias, y por eso su CLS es casi cero. La mayoría de las aplicaciones sí las tiene, y son las dos causas más comunes de un mal LCP y de un mal CLS. Las reglas caben en una lista.

**Imágenes.**

- **Siempre con tamaño.** `width` y `height` en el `<img>` (o `aspect-ratio` en el CSS) le dicen al navegador cuánto espacio reservar antes de que la imagen llegue. Sin ellos, el banner de la campaña aparece a los dos segundos y empuja la tabla hacia abajo: un desplazamiento que en el laboratorio de este capítulo cuesta 0,18 de CLS, casi el doble de lo tolerable.
- **La imagen del LCP, primero.** Si el elemento más grande es una imagen, tiene que estar en el HTML (no como fondo de CSS ni puesta por JavaScript, que el navegador descubre tarde) y con `fetchpriority="high"`, para que se pida antes que lo demás. Nunca con `loading="lazy"`.
- **Las demás, después.** `loading="lazy"` en las imágenes que están fuera de la pantalla inicial: el navegador las pide cuando la persona se acerca.
- **El tamaño justo y el formato moderno.** `srcset` y `sizes` dejan que el navegador elija la versión según el ancho de la pantalla, y los formatos AVIF y WebP pesan bastante menos que JPEG o PNG con la misma calidad. Un CDN de imágenes o el componente de imagen de un *metaframework* (Next.js, Astro) lo hacen solos.

```
<img src="/campana-800.avif" srcset="/campana-800.avif 800w, /campana-1600.avif 1600w" sizes="100vw"
     width="1600" height="400" fetchpriority="high" alt="Semana de la cocina: hasta 30 % en ollas y cafeteras">
```

**Fuentes.** Una fuente propia es un archivo más que el texto necesita para dibujarse. Por defecto, mientras la fuente baja, muchos navegadores esconden el texto hasta tres segundos, y ese texto escondido puede ser justo el elemento del LCP. Tres medidas lo resuelven. `font-display: swap` en la regla `@font-face` dibuja el texto enseguida con una fuente del sistema y la cambia cuando llega la propia. `<link rel="preload" as="font" type="font/woff2" crossorigin>` pide el archivo apenas empieza la página, sin esperar a descubrirlo en el CSS. Y `size-adjust` (con sus parientes `ascent-override` y `descent-override`) ajusta la fuente de reemplazo para que ocupe lo mismo que la propia, así el cambio no mueve el texto. Servir la fuente desde el mismo dominio y en WOFF2, con solo los caracteres que se usan, completa la lista. Cómo se definen las fuentes y los tokens de tipografía del panel está en el [capítulo 8](https://aaramirez.github.io/frontend/08-estilos.html).

## Listas largas: virtualización

La lista completa de 10 000 pedidos tiene 10 000 filas en el DOM, cada una con cinco celdas: 60 027 nodos en total. El navegador tiene que crearlos, calcular sus estilos, ubicarlos y pintarlos al cargar, y cuando el filtro deja solo las cafeteras, React tiene que quitar miles de ellos. La persona, mientras tanto, ve 14 filas.

> **Imagínalo así.** Una persona que muestra fotos en una diapositiva no imprime las 10 000 fotos del archivo y las cuelga en una pared de un kilómetro: tiene una pantalla y cambia lo que proyecta a medida que avanza. La pantalla es siempre la misma; lo que cambia es qué foto está en ella.

La **virtualización** (*virtualization*, también *windowing*) dibuja solo las filas que caben en la ventana visible, más unas pocas de reserva arriba y abajo (*overscan*), y reemplaza el resto por un espacio vacío con la altura total, para que la barra de desplazamiento siga diciendo la verdad. Cuando la persona se desplaza, las filas que salen se reutilizan para las que entran. En el panel se hace con `@tanstack/react-virtual`:

```
const virtual = useVirtualizer({
  count: pedidos.length,                        // 10 000
  getScrollElement: () => contenedor.current,   // el div con overflow: auto
  estimateSize: () => 36,                       // alto de cada fila, en píxeles
  overscan: 5,                                  // filas de reserva
});

<div ref={contenedor} className="lista-virtual">
  <div style={{ height: virtual.getTotalSize(), position: "relative" }}>   {/* 360 000 px de alto */}
    {virtual.getVirtualItems().map((fila) => (
      <FilaPedido key={pedidos[fila.index].pedidoId} pedido={pedidos[fila.index]} indice={fila.index}
        estilo={{ position: "absolute", top: 0, transform: `translateY(${fila.start}px)`, height: 36 }} />
    ))}
  </div>
</div>
```

En una ventana de 504 píxeles caben 14 filas de 36; con 5 de reserva, el DOM tiene 19, y eso comprueba una de las pruebas del capítulo. En el navegador, con la ventana de `medir.mjs`, la página entera queda en 154 nodos en lugar de 60 027, y con el procesador frenado el LCP baja de 6,9 a 1,8 segundos y el INP al escribir, de 832 a 112 milisegundos: de la franja mala a la buena en las dos métricas, con un solo cambio.

*Diagrama: **Virtualización.** A la izquierda, una columna muy alta y angosta que representa las 10 000 filas (360 000 px), casi toda en gris claro con la etiqueta «espacio vacío: solo da la altura». Cerca de la parte de arriba, un rectángulo con borde azul, la ventana visible de 504 px, que contiene 14 filas dibujadas (pedidos 70001 a 70014), y debajo 5 filas en un tono más suave, «reserva (overscan)». A la derecha, el DOM: 19 elementos `div role="row"`, cada uno con `transform: translateY(…)`. Una flecha muestra que al desplazarse la ventana baja y las filas se reutilizan. Abajo, dos cifras medidas en esta máquina: «lista completa: 60 027 nodos» y «lista virtual: 154 nodos». Al costado, en el contenedor de la tabla, `aria-rowcount="10001"` y en cada fila `aria-rowindex`, para que el lector de pantalla sepa en qué fila está.* ([ver el diagrama](https://aaramirez.github.io/frontend/10-rendimiento.html#10-diagrama-5))

La virtualización tiene costos que conviene conocer. El buscador del navegador (Ctrl+F) no encuentra lo que no está en el DOM, así que la lista necesita su propio buscador. Las filas de altura variable piden medir cada una (`measureElement`). Y el lector de pantalla solo ve las filas dibujadas, por eso el panel declara `aria-rowcount` en la tabla y `aria-rowindex` en cada fila: así la persona oye «fila 5.320 de 10.001» aunque haya 19 en el DOM (el foco y la accesibilidad de la tabla son tema del [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html)). Antes de virtualizar, vale la pena preguntarse si alguien necesita desplazarse por 10 000 pedidos: muchas veces la respuesta es paginar en el servidor, como en el [capítulo 5](https://aaramirez.github.io/frontend/05-consumir-apis.html).

> **Laboratorio interactivo: Una lista de 10 000 pedidos con y sin virtualización**
>
> Una lista de verdad, en tu navegador: elige cuántos pedidos (de 1.000 a 10.000), con o sin virtualización y cuántas filas de reserva, y presiona «Dibujar». La lectura dice cuántos nodos quedaron en el DOM y cuánto tardó tu navegador en crearlos y ubicarlos, medido con `performance.now()`. Desplázate por la lista virtual y mira cómo cambian las filas dibujadas.
>
> Una lista real en tu navegador (no simulada): los tiempos se miden con `performance.now()` en tu equipo y cambian de una corrida a otra. Los pedidos son simulados, con semilla fija (del 70001 en adelante).
>
> Se usa en la página: https://aaramirez.github.io/frontend/10-rendimiento.html#10-lab-2

## Evitar renders de más

Un **render** es la llamada a la función de un componente para saber qué tiene que mostrar (el ciclo completo está en el [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html)). Por defecto, cuando un componente cambia de estado, React vuelve a llamar a todos sus hijos, aunque sus props no hayan cambiado. Con diez filas no importa. Con 10 000, sí: en el panel, el botón «Marcar la lista como revisada» cambia un estado de `App` que no tiene nada que ver con las filas, y sin más cuidado React vuelve a llamar a las 10 000.

`memo` evita eso: envuelve un componente y React lo salta si sus props son las mismas que en el render anterior, comparando cada una con `Object.is`.

```
import { memo } from "react";

export function FilaPedidoSinMemo({ pedido, indice, estilo, contarRender }) { /* … */ }
export const FilaPedido = memo(FilaPedidoSinMemo);
```

Con la lista completa, marcar la lista como revisada dibuja **0** filas con `memo` y **10 000** sin él, como comprueban la prueba del capítulo y su prueba roja. En el navegador, con el procesador frenado, el INP de esa interacción pasa de 480 a 152 milisegundos. Para que `memo` funcione, las props tienen que ser realmente las mismas: un objeto o una función creados dentro del render son nuevos cada vez y anulan la comparación. Por eso `contarRender` se crea con `useCallback`, y por eso la lista virtual, que le pasa a cada fila un objeto `estilo` nuevo, no gana nada con `memo` al desplazarse (no le hace falta: dibuja 19 filas).

*Diagrama: **El mismo clic, con y sin memo.** Dos árboles lado a lado. Arriba de cada uno, `App` en naranja con el rótulo «cambia: revisada = true». Debajo, la tabla y un abanico de filas que representa las 10 000. En el árbol de la izquierda, «sin memo», todas las filas en naranja con la cifra «10 000 renders» e «INP 480 ms» (franja amarilla). En el de la derecha, «con memo», las filas en gris con un ícono de salto y la cifra «0 renders» e «INP 152 ms» (franja verde). Debajo, una nota en una caja: «memo compara cada prop con Object.is: un objeto o una función creados en el render la anulan; contarRender usa useCallback». Al pie: «medido en esta máquina con medir.mjs, CPU ×4, mediana de 3».* ([ver el diagrama](https://aaramirez.github.io/frontend/10-rendimiento.html#10-diagrama-6))

Hay renders que no se pueden evitar, pero sí se pueden **postergar**. Al escribir en el buscador, la letra tiene que aparecer ya; la lista filtrada puede tardar un poco. `useDeferredValue` hace exactamente eso: React actualiza primero el campo con el valor nuevo y después, con prioridad baja y de forma interrumpible, la lista con el valor diferido. Si llega otra tecla, abandona el trabajo a medias y empieza de nuevo. En el panel (`?diferido`), el INP al escribir con la lista completa bajó de 832 a 416 milisegundos con el procesador frenado: la mitad, pero todavía en la franja amarilla, porque quitar miles de nodos del DOM es una parte que React no puede interrumpir. `useTransition` hace lo mismo cuando el cambio lo dispara un evento y no un valor. Y el compilador de React, estable desde octubre de 2025, agrega `memo`, `useMemo` y `useCallback` automáticamente al compilar, de modo que muchas de estas decisiones ya no se escriben a mano (su funcionamiento está en el [capítulo 3](https://aaramirez.github.io/frontend/03-react-a-fondo.html)).

La herramienta para encontrar renders de más es el **Profiler** de las React DevTools, una extensión gratuita para Chrome, Edge y Firefox: graba una interacción y muestra cada componente que se dibujó, cuánto tardó y por qué (qué prop o qué estado cambió). Su opción «Resaltar actualizaciones al dibujar» pinta un borde sobre cada componente que se vuelve a dibujar, y en una lista de 10 000 filas sin `memo` se ve la pantalla entera parpadear con un solo clic.

### Práctica (en el navegador): Mirar el INP en vivo con el panel Rendimiento

Con el paquete del capítulo armado (primera práctica), vas a servirlo y a mirar el INP de tus propias interacciones en el panel Rendimiento de Chrome o Edge. Desde `panel-ejemplo`, en una terminal, corre `npx vite preview cap10_rendimiento --config vite.config.js` y abre la dirección que imprime (por omisión, `http://localhost:4173/`).

1. Abre las DevTools (F12) y el panel «Rendimiento» (*Performance*). En la vista de métricas en vivo, elige en «Limitación de CPU» la opción de 4 veces más lento.
2. Abre `http://localhost:4173/?lista=completa` y escribe «cafetera» en el buscador. Mira el INP y la lista de interacciones.
3. Repite en `http://localhost:4173/` (lista virtual) y en `http://localhost:4173/?lista=completa&diferido`.
4. En `http://localhost:4173/?lista=completa&sinmemo`, toca «Marcar la lista como revisada» y compara con `?lista=completa`. Lee también la línea de estado del panel: «filas dibujadas en la última acción».
5. Detén el servidor con Ctrl+C.

**Qué observar:** el recuadro de arriba del panel muestra las mismas tres métricas que lee `web-vitals`, y deberían coincidir con las del panel Rendimiento. La lista completa da el peor INP al escribir, el filtro diferido lo reduce y la lista virtual lo deja en la franja buena. Con `sinmemo`, el estado dice `10000` filas dibujadas por un clic que no toca las filas; con `memo`, `0`. Si grabas una interacción, la tarea larga del hilo principal aparece marcada con un triángulo rojo: esa es la parte del INP que hay que achicar.

> **En la práctica.** Los equipos que sostienen un buen rendimiento no lo logran con una gran optimización, sino con una rutina: miden con usuarios reales para saber dónde duele, reproducen el problema en el laboratorio, lo arreglan y ponen una regla automática para que no vuelva. La regla suele ser un presupuesto en la integración continua (con herramientas públicas como Lighthouse CI o `size-limit`) que falla si el JavaScript inicial crece o si la nota de Lighthouse baja de un umbral, y un tablero con el percentil 75 de LCP, INP y CLS por pantalla. En el panel de Tienda Ejemplo, Olga hizo lo mismo en pequeño: midió con `medir.mjs`, encontró que el problema era la lista completa, virtualizó y dejó `presupuesto.mjs` listo para la integración continua.

## Lo que te llevas

**Medir primero, y optimizar lo que ve y siente la persona.** Las Core Web Vitals resumen la experiencia en tres preguntas: LCP (¿ya cargó?, hasta 2,5 s), INP (¿reacciona?, hasta 200 ms, y desde el 12-03-2024 en lugar de FID) y CLS (¿se queda quieto?, hasta 0,1), juzgadas en el percentil 75 de las visitas. Se miden en el laboratorio para encontrar la causa y comparar, y con usuarios reales (`web-vitals` y `sendBeacon`) para saber cómo le va a la gente de verdad. Las técnicas se eligen según lo que dice la medición: un presupuesto de tamaño que una máquina hace cumplir, `React.lazy` y `Suspense` para lo que se usa poco, imágenes con tamaño y prioridad, fuentes que no esconden el texto, virtualización para las listas largas y `memo`, `useDeferredValue` o el compilador para los renders de más. En el panel de 10 000 pedidos, virtualizar fue el cambio que movió todo; en otro panel puede ser otro, y solo la medición lo dice. En el capítulo siguiente, cómo se prueba que todo esto sigue funcionando después de cada cambio.

## Pruébate

### Pruébate

- **¿Qué medía FID que INP mide mejor, y por qué importa para el buscador del panel?**
  Respuesta: FID medía solo cuánto esperaba la primera interacción para empezar a atenderse. INP mide cuánto tarda en verse la respuesta, en todas las interacciones de la visita; el buscador lento, que falla en cada tecla después de la primera, se ve en el INP y no se veía en el FID.
- **¿Por qué Lighthouse informa el TBT en lugar del INP?**
  Respuesta: Porque Lighthouse carga la página sin interactuar con ella, y sin interacciones no hay INP. El TBT (el tiempo que las tareas largas bloquean el hilo principal) anticipa un INP malo.
- **El panel es una herramienta interna. ¿Por qué no sirve el CrUX para medirlo, y qué se hace en su lugar?**
  Respuesta: El CrUX solo publica datos de páginas con tráfico público suficiente. El panel tiene que medir a sus propios usuarios con `web-vitals` y mandar los valores a un servidor que calcule el percentil 75.
- **¿Qué hace `React.lazy` con el formulario de pedido nuevo, y cuánto bajó la primera carga en esta máquina?**
  Respuesta: Lo pone, junto con Zod, en un trozo aparte que se descarga la primera vez que se dibuja el formulario. La primera carga bajó de 103,86 a 84,60 kB comprimidos: 19,26 kB menos.
- **¿Por qué la lista virtual pone `aria-rowcount` y `aria-rowindex`?**
  Respuesta: Porque el DOM solo tiene unas 19 filas; sin esos atributos, el lector de pantalla diría que la tabla tiene 19 filas en lugar de 10 001 y no sabría en cuál está la persona.
- **Una fila con `memo` recibe `estilo={{ height: 36 }}` escrito en el render del padre. ¿Se salta cuando el padre se vuelve a dibujar?**
  Respuesta: No. El objeto se crea nuevo en cada render, `Object.is` lo ve distinto y React dibuja la fila igual. Hay que crearlo una vez (fuera del componente o con `useMemo`).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la caché de ida y vuelta del navegador (*back/forward cache*, bfcache) y cómo cambia el LCP de una página a la que se vuelve con el botón «Atrás»?
   Pista: busca «bfcache web.dev».
2. ¿En qué se diferencian gzip y Brotli, y por qué Brotli comprime mejor el texto de la web?
   Pista: busca «Brotli static dictionary».
3. ¿Qué es la API de *Long Animation Frames* (LoAF) y qué agrega a las tareas largas para encontrar la causa de un INP malo?
   Pista: busca «Long Animation Frames API».
4. ¿Por qué HTTP/2 cambió el consejo de juntar todo el JavaScript en un solo archivo?
   Pista: busca «HTTP/2 multiplexing bundling».
5. ¿Qué hace la propiedad CSS `content-visibility: auto` y en qué se parece y en qué se diferencia de virtualizar una lista?
   Pista: busca «content-visibility auto rendering performance».

## Para saber más

### Para saber más

- [Web Vitals](https://web.dev/articles/vitals) · qué son las Core Web Vitals, sus umbrales y el percentil 75, en web.dev, en inglés
- [Interaction to Next Paint becomes a Core Web Vital on March 12](https://web.dev/blog/inp-cwv-launch) · el anuncio del 12-03-2024 en que INP reemplazó a FID, en inglés
- [Optimize Interaction to Next Paint](https://web.dev/articles/optimize-inp) · las tres partes del INP y qué hacer con cada una, en inglés
- [web-vitals](https://github.com/GoogleChrome/web-vitals) · la biblioteca para medir con usuarios reales, con su API y ejemplos de envío, en inglés
- [lazy](https://react.dev/reference/react/lazy) · la referencia de React.lazy y Suspense, en inglés
- [TanStack Virtual](https://tanstack.com/virtual/latest) · la documentación del virtualizador que usa el panel, en inglés

---

# Pruebas de interfaz

*Olga Montoya cambia una línea del panel de pedidos y no sabe si rompió algo. Puede abrir el navegador y probar a mano cada pantalla, cada filtro y el formulario de nuevo pedido, o puede dejar que unas pruebas lo hagan en segundos, cada vez. Este capítulo arma esas pruebas por niveles: funciones con Vitest, componentes con Testing Library buscando lo que ve la persona, la API simulada con MSW, Playwright con el Chrome instalado creando el pedido 60234 de Renata de punta a punta, capturas que detectan un cambio de un píxel y todo junto en la integración continua.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/11-pruebas.html.

## Qué probar en el frontend. La pirámide y TDD están en Ingeniería de software

Olga Montoya ya tiene el panel de pedidos de Tienda Ejemplo: la lista que el equipo de atención filtra por estado, la tabla con sus estados de carga, vacío y error del [capítulo 5](https://aaramirez.github.io/frontend/05-consumir-apis.html) y el formulario de nuevo pedido del [capítulo 6](https://aaramirez.github.io/frontend/06-formularios.html). Cada semana le piden algo nuevo, y cada cambio puede romper lo que ya andaba. Este capítulo arma la red que la protege: pruebas automáticas, escritas una vez y repetidas en cada cambio.

> **Imagínalo así.** Un piloto no confía en su memoria antes de despegar: recorre una lista de chequeo. No revisa cómo se fabricó cada tornillo, sino lo que importa para volar: que los flaps se muevan, que los instrumentos marquen, que el combustible alcance. Y la lista no se hace una vez al comprar el avión, sino antes de cada vuelo. Las pruebas de interfaz son esa lista: revisan lo que la persona va a usar, y se repiten antes de cada entrega.

Qué es una prueba automática, por qué se escriben, la **pirámide de pruebas** (*test pyramid*) con sus unitarias, de integración y de punta a punta, los dobles de prueba y el ciclo de **TDD** (*Test-Driven Development*, desarrollo guiado por pruebas) están explicados en [Ingeniería de software, cap. 8 «Pruebas»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html). Aquí se usan esas ideas y se adaptan a la interfaz, que tiene tres particularidades:

1. **La interfaz se usa, no se llama.** Una función del servidor recibe parámetros; un componente recibe clics, teclas y lectores de pantalla. Lo que hay que probar es lo que pasa cuando una persona hace algo.
2. **Casi todo depende de la red.** La lista de pedidos no existe sin la API. Hay que decidir en cada nivel si la red es real, simulada o ninguna.
3. **Lo que se ve también es comportamiento.** Un botón tapado por otro, un total que se sale de su celda o un texto gris sobre gris no rompen ninguna función, pero rompen la pantalla.

Por eso en el frontend la pirámide se dibuja con otra forma. En 2018, Kent C. Dodds, el autor de Testing Library, propuso el **trofeo de pruebas** (*testing trophy*): una base de **análisis estático** (tipos y *linter*, que atrapan errores sin ejecutar nada), una capa delgada de **unitarias**, un cuerpo ancho de **pruebas de integración** (varios componentes juntos, con su cliente HTTP real y la red simulada) y una punta de pruebas **de punta a punta** (*end-to-end*, E2E) en un navegador de verdad. El argumento es de costo y confianza: las de integración dan casi tanta confianza como las de punta a punta y cuestan casi tan poco como las unitarias.

*Diagrama: **La pirámide del frontend, con forma de trofeo.** De abajo hacia arriba, cuatro capas con un ejemplo del panel en cada una. Estáticas: el *linter* y los tipos marcan una variable sin usar. Unitarias: `formatearDinero` convierte `173.70` en «173,70 USD». De componentes e integración, la capa más ancha: la lista con su cliente HTTP real contra la API simulada con MSW. De punta a punta: Playwright abre Chrome y crea el pedido 60234. A la izquierda, una flecha que sube: más confianza en que la persona puede usar el panel. A la derecha, otra: más lentas y más caras de mantener. Las cifras de tiempo son las del proyecto del capítulo en la máquina donde se escribió: de 1 a 4 ms una unitaria, de 9 a 712 ms una de componente, unos 2,6 s la de punta a punta.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-1))

La regla que ordena todo el capítulo viene de Testing Library, y la cumplen las cuatro capas: **cuanto más se parezcan las pruebas a la forma en que se usa el programa, más confianza pueden dar**. Una prueba que revisa que el componente tenga la clase CSS `estado-entregado` sabe cómo está hecho por dentro; una que busca el texto «entregado» sabe lo que ve la persona. La primera falla cuando alguien cambia el nombre de la clase, aunque nada cambió para el usuario; la segunda falla solo cuando la persona deja de ver el estado. A los detalles internos (nombres de variables, clases, el estado de un `useState`, cuántas veces se dibujó algo) se les llama **detalles de implementación** (*implementation details*), y una buena prueba de interfaz no los toca.

¿Qué conviene probar, entonces? En el panel de Olga, lo que el equipo de atención notaría si se rompe:

| Qué | Ejemplo en el panel | Nivel que lo atrapa |
|---|---|---|
| Cálculos y formatos | 90,80 USD como suma de 22,90 y 67,90 | unitaria |
| Lo que muestra un componente | el estado «entregado» como texto, no solo como color | de componente |
| Los cuatro estados de una petición | cargando, vacío, error con `traceId` y con datos | de integración con MSW |
| Reglas de interacción | un doble clic en «Crear pedido» manda una sola petición | de integración |
| El camino principal completo | crear el 60234 y verlo en la lista | de punta a punta |
| Cómo se ve | la tabla no cambió de tamaño ni de color | regresión visual |
| Que se pueda usar con teclado y lector | etiquetas, roles, contraste | auditoría con axe |

## Vitest y Jest

Un **ejecutor de pruebas** (*test runner*) busca los archivos de prueba, los corre, compara lo que pasó con lo que se esperaba y te dice qué falló. En JavaScript, durante casi una década el ejecutor de referencia fue **Jest**, creado en Facebook y, desde 2022, a cargo de la OpenJS Foundation. Jest trajo todo en una caja: el ejecutor, las aserciones con `expect`, los dobles de prueba con `jest.fn()` y las capturas de texto (*snapshots*).

**Vitest** nació en el ecosistema de Vite con una idea sencilla: si el proyecto ya transforma su código con Vite (JSX, módulos ES, alias, CSS), las pruebas deberían usar la misma transformación en lugar de una configuración aparte. Su API es casi la misma de Jest (`describe`, `it`, `expect`; `vi.fn()` en lugar de `jest.fn()`), así que pasar de uno a otro suele ser cambiar las importaciones. La diferencia práctica más visible está en los módulos ES: Vitest los usa de fábrica, mientras que la documentación de Jest todavía describe su soporte de ECMAScript Modules como experimental. Jest sigue siendo enorme y estable, sobre todo en proyectos con Babel, React Native o configuraciones antiguas; Vitest es lo habitual en un proyecto nuevo con Vite, como el del curso.

En `panel-ejemplo`, la configuración común de la raíz (`vite.config.js`) ya trae Vitest con **jsdom**, una implementación en JavaScript del DOM y de las API del navegador que corre en Node. jsdom permite montar componentes de React sin abrir un navegador, con una limitación que conviene recordar: no dibuja nada. No calcula tamaños ni posiciones (`getBoundingClientRect` devuelve ceros) y no sabe si un botón está tapado por otro. Por eso hay cosas que solo puede probar un navegador de verdad.

La prueba más simple del capítulo no necesita ni el DOM. Es `cap11_pruebas/src/dinero.test.js`:

```
import { describe, expect, it } from "vitest";
import { formatearDinero, totalDeLineas } from "./dinero.js";
import { productos } from "./pruebas/datos.js";

describe("formatearDinero", () => {
  it("usa coma decimal y la moneda al final", () => {
    expect(formatearDinero({ monto: "173.70", moneda: "USD" })).toBe("173,70 USD");
  });
});

describe("totalDeLineas", () => {
  it("suma en centavos: 1 cafetera + 1 olla = 90,80", () => {
    const lineas = [{ productoId: 40, cantidad: 1 }, { productoId: 61, cantidad: 1 }];
    expect(totalDeLineas(lineas, productos)).toEqual({ monto: "90.80", moneda: "USD" });
  });
});
```

Cada `it` es un caso: un nombre que dice qué se espera, una preparación, una acción y una verificación, la estructura de tres pasos del capítulo 8 de Ingeniería de software. `toBe` compara con `===`; `toEqual` compara la forma completa de un objeto.

### Práctica (en la terminal): Las pruebas del panel y la que falla a propósito

Vas a descargar el proyecto del curso, instalarlo una vez y correr las 12 pruebas de Vitest del capítulo, y después la prueba roja contra una versión rota de la fila de pedido. Necesitas Node 22.18 o más nuevo. Si ya tienes `panel-ejemplo` instalado de un capítulo anterior, entra en su carpeta y empieza por la línea de `npx vitest`.

```
# Windows (PowerShell)
curl.exe -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
tar -xf panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap11_pruebas --reporter=verbose
npx vitest run --config cap11_pruebas/vitest.rojo.config.js

# macOS y Linux
curl -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
unzip panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap11_pruebas --reporter=verbose
npx vitest run --config cap11_pruebas/vitest.rojo.config.js
```

1. En la primera corrida, lee el tiempo de cada prueba: las de `dinero.test.js`, las de `FilaPedido.test.jsx` y las de `NuevoPedido.test.jsx`.
2. En la segunda, lee los dos mensajes de error y abre `cap11_pruebas/src/roto/FilaPedido.jsx` para ver qué se rompió.

**Qué observar:** la primera corrida termina con `Tests 12 passed (12)`. En la máquina donde se escribió el curso, las unitarias tardaron de 1 a 4 ms, las de componente entre 9 y 172 ms y las del formulario, entre 423 y 712 ms: cada nivel cuesta unas cien veces más que el anterior. La segunda termina con `Tests 2 failed (2)`, y los mensajes no hablan de clases ni de variables, sino de lo que la persona no encontró: `Unable to find an element with the text: 173,70 USD` y `... with the text: entregado`. La versión rota muestra `173.70` y un punto de color. Los tiempos cambian de una máquina a otra.

## Testing Library: probar como lo usa una persona

**Testing Library** es una familia de bibliotecas (para React, Vue, Angular, Svelte y el DOM a secas) que Kent C. Dodds publicó en 2018. Su aporte no es técnico sino de disciplina: te obliga a buscar los elementos como los busca una persona, y te hace difícil tocar los detalles de implementación. No tiene una función para leer el estado de un componente ni para llamar a sus métodos; tiene funciones para encontrar «el botón que se llama Crear pedido» o «el campo cuya etiqueta es Cliente».

Esas funciones se llaman **consultas** (*queries*), y la documentación las ordena por preferencia:

*Diagrama: **Qué consulta usar, en orden de preferencia.** Una escalera de siete peldaños, del más parecido a una persona al menos. Arriba, en verde, `getByRole`: busca por el rol de accesibilidad y su nombre, como un lector de pantalla (`getByRole("button", { name: "Crear pedido" })`). Después `getByLabelText` (el campo de la etiqueta «Cliente»), `getByPlaceholderText`, `getByText` (el texto «173,70 USD»), `getByDisplayValue` y `getByAltText` o `getByTitle`. Abajo, en gris, `getByTestId`, la salida de emergencia: un atributo `data-testid` que la persona no ve. A la derecha de cada peldaño, quién encuentra lo mismo: «una persona que ve y una que usa lector de pantalla», «solo quien ve», «nadie: solo la prueba».* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-2))

La consulta preferida, `getByRole`, tiene un efecto secundario valioso: si la prueba no encuentra el botón por su rol y su nombre, es probable que un lector de pantalla tampoco. Escribir la prueba con roles empuja a escribir el marcado accesible del [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html). Las variantes de cada consulta dicen qué pasa si no hay nada: `getBy…` falla al instante, `queryBy…` devuelve `null` (para comprobar que algo **no** está) y `findBy…` espera, reintentando hasta un plazo, a que aparezca (para lo que llega después de una petición).

La prueba de la fila del pedido 59521 se lee casi como la describiría una persona:

```
it("muestra el número, la fecha, el estado y el total del pedido 59521", () => {
  render(<table><tbody><FilaPedido pedido={pedido59521} /></tbody></table>);
  const fila = screen.getByRole("row", { name: /59521/ });
  expect(within(fila).getByRole("rowheader")).toHaveTextContent("59521");
  expect(within(fila).getByText("14-10-2026 19:32")).toBeInTheDocument();
  expect(within(fila).getByText("173,70 USD")).toBeInTheDocument();
});
```

`render` monta el componente en el DOM de jsdom; `screen` es la pantalla entera; `within` limita la búsqueda a una parte. `toBeInTheDocument` y `toHaveTextContent` vienen de **jest-dom**, un conjunto de comparadores para el DOM que la raíz del proyecto carga en `vitest.setup.js`.

Para interactuar se usa **user-event**, que simula lo que hace una persona con la secuencia completa de eventos del navegador: al hacer clic, primero el puntero entra, luego se presiona, luego se suelta; al escribir, una tecla por vez. Es la diferencia con disparar a mano un evento `click` suelto, que se salta pasos que un componente real sí recibe. El formulario de nuevo pedido se prueba así:

```
const usuario = userEvent.setup();
render(<NuevoPedido />);
await screen.findByRole("option", { name: "Renata Ortiz" });      // espera a que lleguen los clientes
await usuario.selectOptions(screen.getByRole("combobox", { name: "Cliente" }), "Renata Ortiz");
await usuario.selectOptions(screen.getByRole("combobox", { name: "Producto" }), "Cafetera modelo A");
await usuario.click(screen.getByRole("button", { name: "Agregar línea" }));
// ... la Olla modelo E ...
await usuario.click(screen.getByRole("button", { name: "Crear pedido" }));
expect(await screen.findByRole("status")).toHaveTextContent("Pedido 60234 creado por 90,80 USD.");
```

La primera línea con `findByRole` no es decorado. En la primera versión de esta prueba no estaba, y la prueba pasaba casi siempre y fallaba a veces: elegía «Renata Ortiz» antes de que la respuesta de la API llenara la lista de clientes. A una prueba que pasa o falla sin que cambie el código se le llama **prueba inestable** (*flaky test*), y la causa más común en la interfaz es esa: no esperar lo que llega tarde. La cura es esperar algo que ve la persona (la opción en la lista), nunca un tiempo fijo.

> **Laboratorio interactivo: Rompe un componente y mira qué pruebas fallan y por qué**
>
> Elige un cambio en el panel: dos refactorizaciones que no cambian nada para la persona (renombrar una clase, cambiar `useState` por `useReducer`) y cinco fallas reales o visuales. La tabla muestra qué pasa con siete pruebas: una que revisa detalles de implementación y las seis del proyecto (componente, integración con MSW, formulario, punta a punta, visual y axe), con el mensaje de cada una que falla. Abajo se cuentan las falsas alarmas y las fallas que nadie atrapó. Los mensajes son los que imprimen Vitest y Playwright en el proyecto; la prueba de detalles es un ejemplo de lo que no conviene escribir.
>
> Siete pruebas sobre el panel de pedidos. Los mensajes de las seis del proyecto son los que imprimieron Vitest y Playwright con cada cambio, en la máquina donde se escribió el curso. La primera, «detalles», revisa cómo está hecho el componente por dentro (una clase CSS y su estado interno): es el tipo de prueba que el capítulo desaconseja. Las otras seis son las del proyecto `cap11_pruebas`.
>
> Se usa en la página: https://aaramirez.github.io/frontend/11-pruebas.html#11-lab-2

## Simular la API con MSW

Para probar la lista de pedidos hace falta que alguien responda `GET /api/v1/pedidos`. Hay tres opciones. La primera es levantar la API simulada de verdad (`npm run api`), que funciona pero hace a las pruebas lentas y dependientes de un proceso externo. La segunda es reemplazar `fetch` por una función falsa con `vi.fn()`, que es rápida pero ata la prueba a cómo hace las peticiones el componente: si mañana Olga cambia `fetch` por otro cliente HTTP, todas las pruebas se rompen aunque el panel funcione igual. La tercera es la que usa el capítulo: interceptar las peticiones a nivel de red.

> **Imagínalo así.** En un simulador de vuelo, la cabina es la de verdad: los mismos instrumentos, las mismas palancas. Lo simulado es el mundo de afuera: el viento, la pista, la torre de control. El piloto no sabe que no está volando, y por eso lo que aprende sirve en el avión. MSW hace eso con el panel: el componente, su cliente HTTP y su `fetch` son los de verdad; lo simulado es el servidor del otro lado.

**MSW** (*Mock Service Worker*) es una biblioteca de Artem Zakharchenko que intercepta las peticiones donde salen. En el navegador usa un **Service Worker**, el mismo mecanismo que permite a una aplicación funcionar sin conexión: un script que se interpone entre la página y la red. En Node, donde no hay Service Workers, intercepta los módulos de red. En los dos casos, las peticiones se atienden con **manejadores** (*handlers*) que tú escribes, y el código de la aplicación no se entera de nada. El proyecto usa MSW 3, que ya está en la raíz de `panel-ejemplo`.

*Diagrama: **Una petición atendida por MSW.** Cinco participantes con sus líneas de vida: la prueba, el componente `ListaPedidos`, el cliente `api.js`, el interceptor de MSW y el manejador. ① La prueba hace `render(<ListaPedidos />)`. ② El componente llama a `listarPedidos()`. ③ El cliente hace `fetch("…/api/v1/pedidos?limite=10")`, igual que en el navegador. ④ El interceptor la atrapa antes de que salga a la red (una barrera dibujada: «aquí no hay servidor»). ⑤ Busca un manejador que coincida con `GET */api/v1/pedidos` y lo llama. ⑥ El manejador responde `{data: [59521, 59530], meta: {total: 2}}`. ⑦ El cliente recibe la respuesta como si viniera del servidor y el componente dibuja dos filas. Abajo, la variante de error: `server.use(...)` cambia solo para esa prueba la respuesta por un `503 servicio-no-disponible` con `traceId`.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-3))

Los manejadores del capítulo están en `cap11_pruebas/src/pruebas/servidor.js`. Responden con el mismo sobre de [algunos lineamientos de referencia](https://aaramirez.github.io/backend/14-lineamientos.html) que la API de Diego Paz: `data` en el éxito, `error` con `codigo`, `mensaje` y `traceId` en el fallo.

```
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";

export const manejadores = [
  http.get("*/api/v1/pedidos", ({ request }) => {
    const estado = new URL(request.url).searchParams.get("estado");
    const data = estado ? pedidos.filter((p) => p.estado === estado) : pedidos;
    return HttpResponse.json({ data, meta: { limite: 10, total: data.length, siguienteCursor: null } });
  }),
  http.post("*/api/v1/pedidos", () =>
    HttpResponse.json({ data: pedido60234 }, { status: 201, headers: { Location: "/api/v1/pedidos/60234" } }),
  ),
];
export const server = setupServer(...manejadores);
```

El archivo `preparar.js` lo enciende antes de las pruebas (`server.listen`), devuelve los manejadores a los de fábrica después de cada una (`server.resetHandlers`) y lo apaga al final. La opción `onUnhandledRequest: "error"` hace que una prueba falle si el componente pide una ruta que nadie simuló: así no hay peticiones escapándose a una red real. Cada prueba puede cambiar la respuesta para su caso:

```
it("muestra el error con su código de rastreo cuando la API responde 503", async () => {
  server.use(http.get("*/api/v1/pedidos", () => errorApi(503, "servicio-no-disponible", "El servicio no está disponible.")));
  render(<ListaPedidos />);
  const alerta = await screen.findByRole("alert");
  expect(alerta).toHaveTextContent("servicio-no-disponible");
  expect(alerta).toHaveTextContent("4f9c2a7e1b3d5f60");
});
```

Con cuatro pruebas así se cubren los cuatro estados de la lista: cargando, con datos, vacía y con error. Otra comprueba el filtro: elige «pagado» en el desplegable y verifica que la petición llevó `estado=pagado` y que solo queda el 59530 de Martina García. Y una del formulario comprueba una regla que importa mucho en una tienda: que un doble clic en «Crear pedido» mande **una sola** petición, con la clave `Idempotency-Key` que se genera una vez por intención, como pide [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html).

Los mismos manejadores sirven en el navegador. Con `setupWorker` en lugar de `setupServer`, MSW registra su Service Worker y el panel funciona en desarrollo sin ninguna API levantada; en la pestaña Red de las DevTools, las respuestas aparecen marcadas como servidas por el Service Worker. Es útil para trabajar en una pantalla antes de que exista su ruta en el servidor, siempre que el contrato esté acordado.

## Playwright: pruebas de punta a punta

Las pruebas con jsdom y MSW tienen dos puntos ciegos: no hay navegador que dibuje, y no hay servidor de verdad. Una prueba **de punta a punta** quita las dos simulaciones: abre un navegador real, carga la aplicación servida como en desarrollo o producción y la usa contra una API que corre de verdad. Es la que más se parece a una persona usando el panel, y la más lenta y frágil de todas.

La historia de estas herramientas empieza con **Selenium** (2004), que controlaba el navegador desde afuera y cuyo protocolo se volvió la norma **WebDriver** del W3C en 2018. Después llegaron Cypress, que corre dentro del navegador, y Puppeteer, de Google, para controlar Chrome. En enero de 2020, parte del equipo que había hecho Puppeteer publicó en Microsoft **Playwright**, que controla Chromium, Firefox y WebKit con una sola API y que hoy es una de las herramientas más usadas para esto. Tres ideas lo hacen menos frágil que sus antecesores:

- **Localizadores** (*locators*) por rol y por texto, los mismos de Testing Library: `page.getByRole("button", { name: "Crear pedido" })`.
- **Espera automática** (*auto-waiting*): antes de hacer clic, espera a que el elemento exista, sea visible, esté habilitado y no se mueva. No hace falta escribir esperas fijas.
- **Aserciones que reintentan** (*web-first assertions*): `await expect(fila).toBeVisible()` vuelve a mirar hasta que se cumple o se agota el plazo (5 segundos por defecto).

El proyecto no descarga navegadores. La configuración de `cap11_pruebas/playwright.config.js` dice `channel: "chrome"`, que le pide a Playwright usar el Google Chrome que ya está instalado en la máquina en lugar de bajar su propia copia de Chromium. Esa configuración también levanta lo que la prueba necesita y lo apaga al terminar: la API simulada de la raíz y el servidor de Vite del capítulo, cada uno en su puerto (`PUERTO_API` y `PUERTO_WEB`, 8000 y 5173 si no se dice otro).

*Diagrama: **Las piezas de una prueba de punta a punta.** Tres franjas. A la izquierda, en Node: el ejecutor de Playwright con `crear-pedido.spec.js`. En el centro, el navegador: el Google Chrome instalado (`channel: "chrome"`), controlado por el ejecutor con el protocolo de herramientas de Chrome (CDP). A la derecha, los servidores que la configuración `webServer` levanta antes de la prueba y apaga después: Vite en `localhost:5173`, que sirve el panel y pasa `/api` al proxy, y la API simulada en `127.0.0.1:8000`, con los pedidos en memoria. Las flechas: el ejecutor manda «haz clic» a Chrome; Chrome pide la página a Vite; el panel pide `/api/v1/pedidos`; Vite la pasa a la API. Abajo, lo que vuelve: capturas, la traza y el informe HTML.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-4))

La prueba recorre lo que hace una persona del equipo de atención, en cinco pasos con nombre. `test.step` agrupa las acciones de cada paso en el informe, y la función `capturar` adjunta una captura de pantalla al final de cada uno:

```
test("crear el pedido 60234 de Renata desde el panel", async ({ page }) => {
  await test.step("1. abrir el panel", async () => {
    await page.goto("/");
    await expect(page.getByRole("row", { name: /59521/ })).toBeVisible();
    await capturar(page, "1-panel");
  });
  // 2. elegir a Renata Ortiz · 3. agregar 1 Cafetera modelo A y 1 Olla modelo E
  await test.step("4. crear el pedido", async () => {
    await page.getByRole("button", { name: "Crear pedido" }).click();
    const aviso = page.getByRole("region", { name: "Nuevo pedido" }).getByRole("status");
    await expect(aviso).toHaveText("Pedido 60234 creado por 90,80 USD.");
    await capturar(page, "4-creado");
  });
  // 5. verlo en la lista, en estado «creado»
});
```

El localizador del paso 4 tiene una historia. La primera versión decía solo `page.getByRole("status")` y falló con un error de **modo estricto** (*strict mode violation*): había dos elementos con ese rol, el aviso del formulario y el «Cargando pedidos…» de la lista, que se estaba recargando. Playwright se niega a adivinar cuál querías y falla. La corrección fue buscar el aviso dentro de la región «Nuevo pedido». Ninguna prueba con jsdom había mostrado ese choque, porque cada una montaba un componente suelto: es exactamente lo que una prueba de punta a punta encuentra y las demás no.

Como la API simulada guarda los pedidos en memoria y la configuración la levanta nueva en cada corrida, el pedido creado es siempre el 60234, el número que fija la ficha de Tienda Ejemplo. Si una prueba de punta a punta dependiera de datos que dejó la corrida anterior, sería inestable por diseño.

> **Laboratorio interactivo: Una prueba de punta a punta grabada: crea un pedido y mira cada paso con su captura**
>
> Avanza paso a paso o reproduce la prueba completa, y mira en cada paso la captura de la pantalla, la acción de Playwright y cuánto esperó. Después elige un problema en la aplicación (la API lenta, la API caída, el botón con otro nombre o la lista que no se refresca) y vuelve a correrla: verás en qué paso falla, con qué mensaje y por qué la espera automática aguanta una API lenta pero no una caída. Los tiempos son simulados, con valores parecidos a los del proyecto.
>
> La prueba `crear-pedido.spec.js` del capítulo, paso a paso. Elige si la aplicación tiene algún problema y avanza o reproduce: la captura muestra la pantalla al terminar cada paso. Los tiempos son simulados.
>
> Se usa en la página: https://aaramirez.github.io/frontend/11-pruebas.html#11-lab-1

### Práctica (en la terminal): El pedido 60234 creado por Chrome, con una captura por paso

Vas a correr las pruebas de Playwright del capítulo con el Google Chrome de tu máquina, sin descargar navegadores, y a abrir el informe con las capturas. Necesitas el proyecto instalado y Google Chrome. Desde la carpeta `panel-ejemplo`, la primera línea crea la captura de referencia de la prueba visual, que la sección siguiente usa; la segunda corre las tres pruebas y la tercera abre el informe.

```
# Windows (PowerShell)
npx playwright test --config cap11_pruebas/playwright.config.js --update-snapshots
npx playwright test --config cap11_pruebas/playwright.config.js
npx playwright show-report cap11_pruebas/playwright-report

# macOS y Linux
npx playwright test --config cap11_pruebas/playwright.config.js --update-snapshots
npx playwright test --config cap11_pruebas/playwright.config.js
npx playwright show-report cap11_pruebas/playwright-report
```

1. Si el puerto 8000 o el 5173 están ocupados, la configuración avisa; en ese caso define otro con `$env:PUERTO_API = "8100"` en PowerShell, o antepón `PUERTO_API=8100` al comando en macOS y Linux.
2. En el informe, abre la prueba «crear el pedido 60234 de Renata desde el panel», despliega los cinco pasos y mira las capturas adjuntas.
3. Detén el informe con Ctrl+C en la terminal.

**Qué observar:** la segunda línea imprime tres `ok` (la auditoría de accesibilidad, la creación del pedido y la prueba visual) y `3 passed`, en unos 14 segundos en la máquina donde se escribió el curso, de los que la creación del pedido tomó unos 2,6. Casi todo el resto es levantar los dos servidores y Chrome. En las capturas se ve el panel vacío, a Renata elegida, las dos líneas con el total de 90,80 USD, el aviso «Pedido 60234 creado» y la fila nueva en la lista. Si cambias el texto del botón «Crear pedido» por «Guardar pedido» en `NuevoPedido.jsx` y vuelves a correr, la prueba falla en el paso 4 con `locator.click: Test timeout of 30000ms exceeded` y `waiting for getByRole('button', { name: 'Crear pedido' })`: un clic espera hasta que se agota el plazo de la prueba, 30 segundos por defecto. Deja el texto como estaba al terminar.

## Regresión visual

Ninguna de las pruebas anteriores se da cuenta si la tabla de pedidos cambia de tamaño, si un color se vuelve ilegible o si un margen empuja el total fuera de la pantalla. Para eso existe la **regresión visual** (*visual regression testing*): sacar una captura de pantalla, compararla píxel por píxel con una **captura de referencia** (*baseline*) aprobada antes, y fallar si difieren más de un umbral.

*Diagrama: **Cómo decide una prueba visual.** Tres cuadros en fila con la lista de pedidos. El primero, «referencia», aprobada antes: 760 × 576 píxeles. El segundo, «actual», después de cambiar el relleno de las celdas de 8 a 10 píxeles: 760 × 620, la tabla un poco más alta. El tercero, «diferencia»: la misma imagen apagada con los píxeles distintos en rojo, que forman bandas en cada fila. Debajo, la cuenta: 13 220 píxeles distintos, el 3 % de la imagen, contra un umbral de 1 % (`maxDiffPixelRatio: 0.01`). Veredicto, en naranja: falla. Al costado, las dos salidas posibles: si el cambio fue a propósito, se aprueba la nueva referencia con `--update-snapshots`; si no, se corrige el código.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-5))

En Playwright es una línea: `await expect(lista).toHaveScreenshot("lista-pedidos.png")`. La primera vez no hay referencia, así que se crea con `--update-snapshots`. Las siguientes, compara. El archivo `visual.spec.js` del capítulo captura solo la región «Pedidos», con un tamaño de ventana fijo, y la configuración desactiva las animaciones y tolera hasta un 1 % de píxeles distintos.

Tres cuidados hacen que una prueba visual sirva en lugar de molestar:

1. **Datos fijos.** Si la lista mostrara la hora actual o pedidos al azar, cada captura sería distinta. La API simulada genera sus pedidos con una semilla fija, así que la lista es la misma en cada corrida. Lo que cambia solo (una fecha, un avatar) se tapa con la opción `mask`.
2. **Una referencia por sistema operativo.** Windows, macOS y Linux dibujan el texto con fuentes y suavizados distintos; la misma página da capturas distintas. Playwright agrega el sistema al nombre del archivo (`lista-pedidos-win32.png`) y las referencias de la integración continua se generan en el mismo sistema donde corre.
3. **Pocas y en lo que importa.** Una captura de página entera falla con cualquier cambio de texto. Conviene capturar componentes o regiones estables, y usar el resto de las pruebas para el comportamiento.

Hay servicios que hacen esto a escala, guardando las referencias en la nube y mostrando las diferencias para que alguien las apruebe en cada cambio; Chromatic (de los creadores de Storybook) y Percy son ejemplos del mercado. Las capturas de Playwright alcanzan para empezar.

### Práctica (en la terminal): Un cambio de dos píxeles que ninguna otra prueba ve

Vas a cambiar el relleno de las celdas de la tabla y a correr de nuevo la prueba visual, y después la de Vitest, para comparar qué ve cada una. Necesitas haber corrido la práctica anterior, que creó la referencia. Abre `cap11_pruebas/src/panel.css`, busca la regla `th, td` y cambia `padding: 8px` por `padding: 10px`. Después, desde `panel-ejemplo`:

```
npx playwright test --config cap11_pruebas/playwright.config.js visual
npx vitest run cap11_pruebas
```

1. Lee el mensaje de la prueba visual: los tamaños de las dos imágenes y el número de píxeles distintos.
2. Abre la carpeta `cap11_pruebas/test-results/` y mira las tres imágenes que dejó la prueba: `-expected`, `-actual` y `-diff`.
3. Vuelve a dejar `padding: 8px` en el CSS y borra la carpeta `cap11_pruebas/test-results/`.

**Qué observar:** la prueba visual falla con `Expected an image 760px by 576px, received 760px by 620px. 13220 pixels (ratio 0.03 of all image pixels) are different` en la máquina donde se escribió el curso; las cifras exactas dependen del sistema y sus fuentes. Las 12 pruebas de Vitest, en cambio, siguen pasando: para jsdom, que no dibuja nada, el relleno de una celda no existe. Si el cambio hubiera sido a propósito, la salida correcta sería aprobarlo con `--update-snapshots`, no relajar el umbral.

## Pruebas en la integración continua

Una prueba que nadie corre no protege nada. La **integración continua** (*continuous integration*, CI) es la práctica de correr automáticamente las pruebas en un servidor cada vez que alguien sube un cambio, antes de que se mezcle con el código de los demás. Cómo se diseña un sistema de integración y entrega continuas, sus etapas y sus entornos es tema de [DevOps](https://aaramirez.github.io/devops/temario.html); aquí interesa qué pruebas del frontend van ahí y en qué orden.

*Diagrama: **Las pruebas del panel en la integración continua.** Una banda horizontal con seis etapas, de izquierda a derecha, cada una con su tiempo aproximado en el proyecto: ① llega un cambio (*push* o *pull request*); ② `npm ci` instala exactamente lo de `package-lock.json`; ③ el *linter* y los tipos, en segundos; ④ `npm test` corre Vitest con jsdom y MSW, unos segundos; ⑤ el paquete con `vite build` y el presupuesto de peso; ⑥ Playwright con Chrome: punta a punta y axe, unos 15 segundos. Entre etapas, una compuerta: si una falla, las siguientes no corren y el cambio queda marcado en rojo. Abajo, la regla del orden: primero lo barato, que falla rápido; al final lo caro. Al costado de la última etapa, el informe de Playwright guardado como artefacto cuando algo falla.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-6))

El orden importa por el costo: si un error de tipos se detecta en diez segundos, no tiene sentido esperar a que Chrome arranque para enterarse. El archivo `cap11_pruebas/ci/pruebas.yml` es un flujo de **GitHub Actions**, el sistema de integración continua de GitHub, escrito para leer:

```
jobs:
  pruebas:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm test
      - run: npx playwright test --config cap11_pruebas/playwright.config.js --grep-invert "se ve igual"
      - uses: actions/upload-artifact@v4
        if: failure()
        with: { name: informe-playwright, path: cap11_pruebas/playwright-report }
```

Tres decisiones de ese archivo se repiten en casi cualquier proyecto:

- **`npm ci` en lugar de `npm install`.** Instala exactamente las versiones de `package-lock.json` y falla si no coinciden con `package.json`. En el servidor no se quiere que una prueba pase hoy y falle mañana porque salió una versión nueva de una dependencia.
- **El mismo Chrome, sin descargar.** La imagen `ubuntu-latest` de GitHub Actions ya trae Google Chrome instalado, así que `channel: "chrome"` funciona allí igual que en la máquina de Olga. Si un proyecto necesitara Firefox o WebKit, ahí sí se instalarían con Playwright.
- **La visual, aparte.** Las referencias de la prueba visual de Olga son de Windows, y el servidor es Linux. Por eso este flujo la excluye con `--grep-invert`; un equipo que la quiera en la integración continua genera y aprueba las referencias en el mismo sistema del servidor.

La configuración de Playwright también cambia en la integración continua: con la variable `CI` definida, reintenta dos veces una prueba que falla (`retries: enCI ? 2 : 0`). Los reintentos esconden la inestabilidad en lugar de curarla, así que el informe marca como **inestable** (*flaky*) la prueba que pasó al segundo intento; un equipo sano las revisa en lugar de ignorarlas. Y si la prueba falla de verdad, el informe con capturas y la **traza** (*trace*) quedan como artefacto para descargar: la traza de Playwright es una grabación con el DOM, la red y la consola de cada paso, que se abre con `npx playwright show-trace`.

> **En la práctica.** **Lo que cambia en el equipo cuando hay pruebas.** Antes de las pruebas, cada entrega del panel pasaba por una tarde de clics: Olga y alguien del equipo de atención abrían cada pantalla, creaban un pedido de prueba y revisaban la lista. Con la integración continua corriendo `npm test` y Playwright en cada cambio, esa tarde se convierte en unos minutos de espera y en una revisión enfocada en lo nuevo. Las pruebas no reemplazan a la persona que mira el panel con ojos de usuario (la prueba exploratoria encuentra lo que nadie pensó en automatizar), pero la liberan de repetir lo que ya se sabe que funciona. Y cuando una falla, falla con un mensaje que dice qué dejó de ver la persona: «no encuentro el botón Crear pedido», no «la variable `x` vale `undefined`».

## Lo que te llevas

**Probar el comportamiento que ve la persona, no los detalles de la implementación.** En el frontend, la pirámide toma forma de trofeo: análisis estático en la base, pocas unitarias para cálculos y formatos, muchas de integración que montan componentes reales con su cliente HTTP real contra una API simulada con MSW, y unas pocas de punta a punta con Playwright y un Chrome de verdad. Vitest corre las pruebas con la misma transformación de Vite y casi la misma API de Jest; jsdom pone un DOM sin dibujar nada. Testing Library obliga a buscar como una persona (rol, etiqueta, texto), y así las pruebas sobreviven a las refactorizaciones y empujan hacia el marcado accesible. MSW intercepta las peticiones en la red y permite probar los cuatro estados de cada pantalla sin servidor. Playwright espera solo, reintenta sus aserciones y encuentra lo que nadie ve al probar piezas sueltas. La regresión visual atrapa los píxeles que el resto ignora, y la integración continua corre todo en orden, de lo barato a lo caro, en cada cambio. En el capítulo siguiente, esas mismas piezas se ordenan en carpetas y patrones para que el panel siga siendo fácil de probar cuando crezca.

## Pruébate

### Pruébate

- **¿Por qué una prueba que busca la clase CSS `estado-entregado` es peor que una que busca el texto «entregado»?**
  Respuesta: Porque la clase es un detalle de implementación: la primera falla si alguien la renombra aunque nada cambie para la persona, y sigue pasando si el texto desaparece y solo queda el color. La segunda falla justo cuando la persona deja de ver el estado.
- **¿Qué diferencia hay entre `getByRole`, `queryByRole` y `findByRole`?**
  Respuesta: `getBy…` falla si no encuentra el elemento; `queryBy…` devuelve `null`, para comprobar que algo no está; `findBy…` devuelve una promesa que espera, reintentando, a que el elemento aparezca, para lo que llega después de una petición.
- **¿Por qué MSW es preferible a reemplazar `fetch` con una función falsa?**
  Respuesta: Porque intercepta a nivel de red: el componente y su cliente HTTP son los reales, y la prueba no depende de cómo se hace la petición. Si se cambia `fetch` por otro cliente, las pruebas siguen sirviendo.
- **La prueba visual falla y la de Vitest pasa después de cambiar el relleno de una celda. ¿Por qué?**
  Respuesta: Porque jsdom no dibuja: no calcula tamaños ni posiciones, así que para Vitest el relleno no existe. La prueba visual compara una captura real de Chrome con la referencia y ve 13 220 píxeles distintos.
- **¿Qué es una prueba inestable y cuál es su causa más común en la interfaz?**
  Respuesta: Una que pasa o falla sin que cambie el código. En la interfaz, casi siempre es no esperar lo que llega tarde, como las opciones que se llenan después de una respuesta de la API. Se cura esperando algo visible, no un tiempo fijo.
- **¿Por qué el flujo de integración continua corre Vitest antes que Playwright?**
  Respuesta: Porque Vitest tarda segundos y Playwright necesita levantar servidores y un navegador. Si hay un error que una prueba barata detecta, se sabe antes y no se gasta tiempo en las caras.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el árbol de accesibilidad del navegador y cómo calcula el «nombre accesible» de un botón o un campo?
   Pista: busca «Accessible Name and Description Computation» del W3C.
2. ¿Qué es el protocolo de herramientas de Chrome (CDP) y en qué se diferencia de WebDriver BiDi?
   Pista: busca «Chrome DevTools Protocol» y «WebDriver BiDi W3C».
3. ¿Cómo funciona por dentro el ciclo de vida de un Service Worker (registro, instalación y activación)?
   Pista: busca «Service Worker lifecycle» en web.dev o MDN.
4. ¿Qué es la prueba de mutación y qué mide que la cobertura no mide?
   Pista: busca «mutation testing Stryker JavaScript».
5. ¿Qué son las pruebas de contrato dirigidas por el consumidor y cómo se usarían entre el panel y la API de pedidos?
   Pista: busca «consumer-driven contract testing Pact».

## Para saber más

### Para saber más

- [Guiding Principles](https://testing-library.com/docs/guiding-principles) · los principios de Testing Library y su frase central, en inglés
- [About Queries](https://testing-library.com/docs/queries/about) · las consultas y su orden de prioridad, en inglés
- [Mock Service Worker](https://mswjs.io/docs/) · la documentación de MSW: manejadores, navegador y Node, en inglés
- [Browsers: Google Chrome & Microsoft Edge](https://playwright.dev/docs/browsers) · cómo usar con Playwright el Chrome instalado con channel, en inglés
- [Visual comparisons](https://playwright.dev/docs/test-snapshots) · toHaveScreenshot, referencias por sistema y umbrales, en inglés
- [The Testing Trophy and Testing Classifications](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications) · el artículo de Kent C. Dodds sobre el trofeo de pruebas, en inglés

---

# Patrones y arquitectura del frontend

*El panel de pedidos empezó con cinco archivos y hoy tiene decenas: listas, filtros, formularios, el flujo de pago y sus pruebas. Cada cambio toca cuatro carpetas y nadie se anima a borrar nada. Este capítulo reúne los patrones que ordenan una aplicación de frontend cuando crece: separar la lógica de la presentación, componer en lugar de heredar, compartir lógica con hooks propios, el flujo unidireccional de Flux y Redux, una máquina de estados para el pago del pedido 60234 que no permite combinaciones imposibles, carpetas por funcionalidad con fronteras que se comprueban solas, cuándo valen la pena los micro frontends y una forma recomendada de armar todo con piezas públicas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/12-patrones.html.

## Componentes contenedores y de presentación

El panel de pedidos de Olga Montoya funciona y está probado (el [capítulo 11](https://aaramirez.github.io/frontend/11-pruebas.html) lo dejó con pruebas en cada nivel). Pero creció como crecen todas las aplicaciones: un componente más por cada pedido nuevo del equipo de atención, un archivo de utilidades que ya hace de todo, un estado global que nadie sabe quién cambia. Este capítulo trata de cómo se ordena ese crecimiento. De dónde viene cada patrón (el MVC del cliente, el flujo unidireccional, los componentes) está contado en [Aplicaciones web, cap. 15 «El árbol de patrones»](https://aaramirez.github.io/aplicaciones-web/15-arbol-de-patrones.html); aquí se usan en el panel, con su código.

> **Imagínalo así.** En la cocina de un restaurante, el cocinero no sale a tomar pedidos ni el mozo cocina. El mozo sabe qué quiere la mesa y lo lleva a la cocina; el cocinero recibe una comanda y devuelve un plato. El cocinero puede cocinar el mismo plato para cualquier mesa, y el mozo puede atender aunque cambie el cocinero. Cada uno es fácil de reemplazar porque sabe solo lo suyo.

El primer patrón separa dos trabajos que un componente suele mezclar: **conseguir los datos** y **dibujarlos**. Un **componente contenedor** (*container component*) sabe de dónde salen las cosas: llama a la API, lee la tienda de estado, decide qué hacer cuando la persona cambia un filtro. Un **componente de presentación** (*presentational component*) recibe todo por props, dibuja y avisa hacia arriba con eventos, como en la regla del [capítulo 2](https://aaramirez.github.io/frontend/02-componentes.html): datos hacia abajo, eventos hacia arriba. No sabe que existe una API.

En `cap12_patrones`, la lista de pedidos está partida así. El contenedor:

```
export default function ListaPedidos() {
  const estado = useFiltros((s) => s.estado);              // estado de la interfaz (Zustand)
  const elegirEstado = useFiltros((s) => s.elegirEstado);
  const { pedidos, total, cargando, error } = usePedidos({ estado });   // estado del servidor
  return <TablaPedidos pedidos={pedidos} total={total} cargando={cargando} error={error}
                       estado={estado} alCambiarEstado={elegirEstado} />;
}
```

Y la presentación, `TablaPedidos`, recibe esas seis props y dibuja el desplegable, los estados de carga, error y vacío, y la tabla. Se prueba con props inventadas, sin red y sin tiendas, y la misma tabla sirve para otra pantalla que consiga los pedidos de otra forma.

*Diagrama: **Contenedor y presentación.** Arriba, el contenedor `ListaPedidos` en una caja del color de los sistemas, con dos conexiones hacia afuera: a la izquierda, la tienda `useFiltros` (Zustand, estado de la interfaz: «estado = pagado»); a la derecha, el hook `usePedidos` (TanStack Query, estado del servidor), que habla con `GET /api/v1/pedidos?estado=pagado`. Abajo, la presentación `TablaPedidos` en una caja neutra. Entre las dos, flechas hacia abajo con las seis props (`pedidos`, `total`, `cargando`, `error`, `estado`, `alCambiarEstado`) y una flecha hacia arriba con el evento `alCambiarEstado("pagado")`. A la derecha de la presentación, una nota: «se prueba sin red: solo props». A la derecha del contenedor: «no dibuja nada propio».* ([ver el diagrama](https://aaramirez.github.io/frontend/12-patrones.html#12-diagrama-1))

El patrón lo popularizó Dan Abramov en un artículo de 2015, cuando la lógica de un componente de React vivía en clases y separarla en otro componente era la forma más limpia de reutilizarla. En 2019, después de la llegada de los hooks, él mismo agregó una nota al artículo: ya no recomendaba partir así por regla, porque un hook propio separa la lógica sin crear un componente extra. La idea de fondo sigue intacta y es la que conviene llevarse: **la lógica de datos y la presentación cambian por razones distintas**, y conviene que no estén enredadas. Hoy la separación se hace a veces con dos componentes, como en el panel, y a veces con un hook propio y un componente, como en la sección siguiente.

## Composición frente a herencia

En la programación orientada a objetos clásica, una pieza que se parece a otra hereda de ella: `TarjetaDePedido extends Tarjeta`. Los patrones de diseño de 1994 ya aconsejaban preferir la composición de objetos a la herencia de clases (está en [Ingeniería de software, cap. 5](https://aaramirez.github.io/desarrollo-de-aplicaciones/05-patrones-gof.html)), y React lo lleva al extremo. Su documentación lo decía sin rodeos: en miles de componentes, en Facebook no habían encontrado ningún caso en que recomendaran jerarquías de herencia de componentes.

La **composición** (*composition*) arma una pieza con otras, pasándolas como props. La forma más común es `children`, el contenido que va entre las etiquetas de apertura y cierre, que se vio en el capítulo 2. La `Tarjeta` del panel no sabe qué lleva adentro:

```
export default function Tarjeta({ titulo, acciones, children }) {
  return (
    <section className="tarjeta" aria-labelledby={id}>
      <header>
        <h2 id={id}>{titulo}</h2>
        {acciones && <div className="acciones">{acciones}</div>}
      </header>
      {children}
    </section>
  );
}
```

La capa de la aplicación la usa dos veces, con contenidos que no tienen nada que ver:

```
<Tarjeta titulo="Pagar el pedido 60234">
  <FlujoPago pedido={pedido60234} />
</Tarjeta>
<Tarjeta titulo="Pedidos">
  <ListaPedidos />
</Tarjeta>
```

La prop `acciones` es un segundo espacio con nombre, lo que Vue y los Web Components llaman **slot** (ranura): la tarjeta decide dónde va, quien la usa decide qué va. Con herencia, una «tarjeta de pedidos» y una «tarjeta de pago» serían subclases que sobrescriben métodos de una clase base, y cualquier cambio en la base se propagaría a todas. Con composición, la tarjeta no conoce a sus contenidos ni sus contenidos a la tarjeta: se combinan en el lugar donde se usan.

La **especialización** también se hace componiendo: un `TarjetaDeAviso` es una función que devuelve `<Tarjeta titulo="Aviso">` con algo adentro, no una clase hija. Y cuando hace falta compartir comportamiento, no apariencia, aparece la siguiente familia de patrones.

## Hooks propios, *render props* y componentes de orden superior

Tres componentes del panel necesitan lo mismo: «dame los pedidos de este estado, con su estado de carga». A lo largo de la historia de React hubo tres respuestas a cómo compartir esa lógica, y las tres siguen apareciendo en código y bibliotecas. El archivo `cap12_patrones/src/patrones/compartir-logica.jsx` escribe la misma pieza de las tres formas.

Un **componente de orden superior** (*higher-order component*, HOC) es una función que recibe un componente y devuelve otro, envuelto, con props de más. El nombre viene de las funciones de orden superior de la programación funcional. Fue la forma estándar hasta 2018: `connect` de React Redux y `withRouter` de React Router eran HOC.

```
export function conPedidos(Componente) {
  function ConPedidosInyectados(props) {
    const datos = usePedidos({ estado: props.estado });
    return <Componente {...props} pedidosInfo={datos} />;
  }
  ConPedidosInyectados.displayName = `conPedidos(${Componente.displayName ?? Componente.name})`;
  return ConPedidosInyectados;
}
export const ResumenConHOC = conPedidos(Resumen);
```

Una ***render prop*** es una prop que es una función, y que el componente llama para saber qué dibujar. El componente hace el trabajo; quien lo usa decide la apariencia. Bibliotecas de formularios y de listas desplegables la usaron mucho desde 2017.

```
<ConPedidos estado="pagado">
  {({ total, cargando }) => <p>{cargando ? "Cargando…" : `${total} pedidos`}</p>}
</ConPedidos>
```

Un **hook propio** (*custom hook*) es una función que empieza con `use` y llama a otros hooks. Llegaron con React 16.8, en febrero de 2019, y son la forma recomendada hoy, porque no agregan ningún componente al árbol: la lógica se comparte como se comparte cualquier función.

```
export function usePedidos({ estado = "" } = {}) {
  const consulta = useQuery({ queryKey: ["pedidos", { estado }], queryFn: () => listarPedidos({ estado }) });
  return { pedidos: consulta.data?.data ?? [], total: consulta.data?.meta.total ?? 0,
           cargando: consulta.isPending, error: consulta.error };
}
```

*Diagrama: **La misma lógica, tres formas, tres árboles.** Tres columnas con el árbol de componentes que se ve en las herramientas de React para el mismo resumen «1 pedidos». Hook propio: un solo nodo, `ResumenConHook`, con `usePedidos` como etiqueta lateral. *Render prop*: `ResumenConRenderProp` → `ConPedidos` → la función anónima → `<p>`. HOC: `conPedidos(Resumen)` → `Resumen` → `<p>`. Debajo de cada columna, su costo: el hook, ninguno; la *render prop*, anidamiento cuando se combinan varias (dibujado como una escalera de cuatro niveles, «el infierno de los envoltorios»); el HOC, props que aparecen sin que se vea de dónde vienen y choques de nombres si dos HOC inyectan la misma prop.* ([ver el diagrama](https://aaramirez.github.io/frontend/12-patrones.html#12-diagrama-2))

La prueba `patrones.test.jsx` monta las tres versiones contra la API simulada con MSW del capítulo 11 y verifica que las tres muestran «1 pedidos» para el estado `pagado`. El resultado en pantalla es el mismo; cambia lo que paga el código. Con varios HOC encadenados (`conPedidos(conUsuario(conTema(Resumen)))`), las props llegan de lugares invisibles y dos HOC pueden pisarse una prop con el mismo nombre. Con varias *render props* anidadas, el JSX se convierte en una escalera. Con hooks, cada fuente de datos es una línea: `const pedidos = usePedidos(...)`, `const usuario = useUsuario()`.

¿Quedaron obsoletos los otros dos? No del todo. Una *render prop* sigue siendo la forma natural cuando un componente necesita que quien lo usa decida qué dibujar en un lugar preciso, como las filas de una lista virtualizada del [capítulo 10](https://aaramirez.github.io/frontend/10-rendimiento.html). Y un HOC sigue sirviendo para envolver componentes que no controlas, por ejemplo para medir sus renders o protegerlos con un límite de errores. Para compartir lógica entre tus propios componentes, la respuesta por defecto es un hook propio.

## Flux y Redux como patrón

El [capítulo 4](https://aaramirez.github.io/frontend/04-estado.html) mostró Redux Toolkit y Zustand como herramientas para el estado global de la interfaz. Aquí interesa el patrón que hay debajo, porque reaparece en lugares que no se llaman Redux: el `useReducer` de React, las tiendas de Pinia en Vue, los servicios con señales de Angular.

En 2014, Facebook presentó **Flux** para un problema concreto: el contador de mensajes sin leer de su sitio volvía a aparecer después de leerlos, porque varios modelos se actualizaban entre sí en cadena y nadie podía seguir quién cambió qué. La respuesta fue un **flujo unidireccional** (*unidirectional data flow*): los datos van siempre en la misma dirección, en un ciclo. En 2015, Dan Abramov y Andrew Clark publicaron **Redux**, que simplificó Flux a tres principios: una sola fuente de verdad (una tienda), un estado que solo se lee (para cambiarlo se describe lo que pasó con una acción) y cambios hechos por funciones puras (los reductores). El origen del patrón, en el linaje de la interfaz como función del estado, está en [Aplicaciones web, cap. 12](https://aaramirez.github.io/aplicaciones-web/12-react.html).

*Diagrama: **El ciclo del flujo unidireccional.** Cuatro estaciones en un círculo que se recorre en el sentido de las agujas del reloj. ① La vista: la persona elige «pagado» en el filtro. ② La acción: un objeto que describe lo que pasó, `{type: "filtros/estadoElegido", payload: "pagado"}`, enviado con `dispatch`. ③ El reductor: una función pura `(estado, acción) → estado nuevo` que devuelve `{estado: "pagado", texto: ""}` sin tocar el anterior. ④ La tienda guarda el estado nuevo y avisa a sus suscriptores, y la vista se vuelve a dibujar. En el centro, la regla en una frase: «el estado solo cambia en un lugar, y siempre por una acción». A un costado, en gris, lo que el ciclo evita: una flecha de la vista directo al estado, tachada.* ([ver el diagrama](https://aaramirez.github.io/frontend/12-patrones.html#12-diagrama-3))

El patrón cabe en veinte líneas. `cap12_patrones/src/patrones/fluxMinimo.js` lo escribe a mano, para leer:

```
export function crearTienda(reductor, estadoInicial) {
  let estado = estadoInicial;
  const oyentes = new Set();
  return {
    getState: () => estado,
    dispatch(accion) {
      estado = reductor(estado, accion); // el único lugar donde cambia el estado
      oyentes.forEach((oyente) => oyente());
      return accion;
    },
    subscribe(oyente) { oyentes.add(oyente); return () => oyentes.delete(oyente); },
  };
}
```

`filtrosSlice.js` escribe el mismo reductor con Redux Toolkit (`createSlice`), y la prueba `flux.test.js` les manda las mismas cuatro acciones a las dos tiendas y comprueba que llegan al mismo estado. Lo que Redux Toolkit agrega no es otro patrón, sino comodidad: genera las acciones, deja escribir «mutaciones» que la biblioteca Immer convierte en copias, y trae las herramientas de depuración que muestran cada acción con el estado antes y después.

El valor del patrón es la **trazabilidad**: como todo cambio pasa por una acción, se puede registrar cada una, reproducir una sesión entera o volver atrás. Su costo es la ceremonia: tres piezas (acción, reductor, suscripción) para cambiar un filtro. Por eso hoy se reserva para el estado global de la interfaz que muchos componentes leen y cambian. El estado del servidor ya no va en una tienda de Redux, sino en una caché como la de TanStack Query, y el estado local de un componente se queda en su `useState`.

## Máquinas de estado para flujos complejos

El flujo de pago del pedido 60234 de Renata Ortiz (90,80 USD, contra la Pasarela Ejemplo, la pasarela ficticia de los cursos) tiene más casos de los que parece: la persona revisa y paga; la pasarela aprueba, rechaza o no responde; si no responde, se puede reintentar, pero con la **misma** clave de idempotencia, como enseña [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html); si rechaza, se puede elegir otro método, que es otra intención y lleva otra clave; y nunca se debe poder pagar dos veces un pago aprobado.

La primera versión que todos escriben usa banderas: `cobrando`, `error`, `aprobado`. Está en `pagoConBanderas.js`, con dos errores típicos a propósito. Tres booleanos dan ocho combinaciones, y solo cuatro tienen sentido; las otras («cobrando y rechazado», «aprobado y rechazado») aparecen cuando una función olvida apagar una bandera. Es el problema de los **estados imposibles** (*impossible states*).

> **Imagínalo así.** Un semáforo no tiene tres interruptores independientes para el rojo, el amarillo y el verde. Si los tuviera, alguna vez se prenderían el rojo y el verde a la vez. Tiene un solo selector que está en una posición, y cada posición sabe a cuál puede pasar: del verde al amarillo, del amarillo al rojo. Una máquina de estados es ese selector.

Una **máquina de estados finitos** (*finite state machine*) describe un proceso con un conjunto de **estados**, uno solo activo a la vez, y **transiciones** que dicen a qué estado se pasa con cada **evento**. Lo que no está escrito no puede pasar: un evento que el estado actual no acepta se ignora. En 1987, David Harel publicó los **diagramas de estados** (*statecharts*), que extienden las máquinas con estados anidados, paralelos y acciones, y que hoy implementa **XState**, la biblioteca de David Khourshid que usa el proyecto en su versión 5.

*Diagrama: **El flujo de pago como máquina de estados.** Siete estados como cápsulas. A la izquierda, «revisando» (el inicial, con un punto negro que entra). Con `PAGAR` pasa a «cobrando», en el color de la aplicación, donde se invoca a la Pasarela Ejemplo. De «cobrando» salen tres flechas, una por respuesta: «aprueba» a «aprobado» (verde, final, con el cobro `PE-7F3A21`); «rechaza» a «rechazado» (naranja); «no responde» a «sin respuesta» (naranja). De «sin respuesta», `REINTENTAR` vuelve a «cobrando» con la etiqueta «misma clave» si quedan intentos, o va a «por confirmar» (final) después del tercero. De «rechazado», `CAMBIAR_METODO` vuelve a «revisando» con la etiqueta «clave nueva»; `CANCELAR` va a «cancelado» (final), igual que desde «revisando». Al pie, lo que la máquina impide: no hay flecha `PAGAR` desde «aprobado» ni `CANCELAR` desde «cobrando».* ([ver el diagrama](https://aaramirez.github.io/frontend/12-patrones.html#12-diagrama-4))

La máquina del proyecto está en `cap12_patrones/src/features/pago/model/maquinaPago.js`. Cada estado lista los eventos que acepta:

```
states: {
  revisando: { on: { PAGAR: "cobrando", CANCELAR: "cancelado" } },
  cobrando: {
    entry: assign({ intentos: ({ context }) => context.intentos + 1, error: null }),
    invoke: {
      src: "cobrar",
      input: ({ context }) => ({ pedidoId: context.pedidoId, total: context.total, clave: context.clave }),
      onDone: { target: "aprobado", actions: assign({ cobro: ({ event }) => event.output }) },
      onError: [
        { guard: "fueRechazo", target: "rechazado", actions: assign({ error: ({ event }) => event.error }) },
        { target: "sinRespuesta", actions: assign({ error: ({ event }) => event.error }) },
      ],
    },
  },
  sinRespuesta: {
    on: { REINTENTAR: [{ guard: "quedanIntentos", target: "cobrando" }, { target: "porConfirmar" }] },
  },
  rechazado: { on: { CAMBIAR_METODO: { target: "revisando", actions: assign({ clave: ({ context }) => context.nuevaClave() }) } } },
  aprobado: { type: "final" },
  // porConfirmar y cancelado, también finales
}
```

Cuatro piezas de XState aparecen en ese fragmento. El **contexto** (*context*) guarda los datos que acompañan al estado: el pedido, la clave, los intentos, el cobro. Una **guarda** (*guard*) es una condición que decide entre dos transiciones: `quedanIntentos` permite reintentar hasta tres veces. **`invoke`** arranca un proceso al entrar en un estado (el cobro) y define a dónde ir cuando termina bien o mal. Y el **actor** `cobrar` es la pasarela: la máquina no sabe si es la simulada del navegador o una función falsa de una prueba, porque se la entregan desde afuera con `maquinaPago.provide(...)`.

El componente `FlujoPago` queda muy simple: dibuja un mensaje según el estado y muestra solo los botones que ese estado permite, preguntándole a la máquina con `estado.can(evento)`. No decide ninguna transición. Si la persona hace doble clic en «Pagar», el segundo `PAGAR` llega cuando la máquina ya está en «cobrando», que no lo acepta, y se ignora. El doble cobro no se evita con una bandera más, sino porque no hay una flecha por donde pasar.

La máquina se prueba sin React y sin red: `maquinaPago.test.js` crea un actor con una pasarela simulada que sigue un guion (`["no-responde", "aprueba"]`) y verifica, entre otras cosas, que los dos intentos usaron la misma clave y que la pasarela tiene un solo cobro. Las cinco pruebas tardan entre 3 y 16 ms cada una.

> **Laboratorio interactivo: Un flujo de pago modelado como máquina de estados: dispara eventos y mira las transiciones**
>
> Dispara eventos con los botones: pagar, las tres respuestas de la Pasarela Ejemplo, reintentar, cambiar de método y cancelar. El diagrama enciende el estado actual y la transición que se tomó; el registro anota cada evento, también los que el estado ignora. A la derecha, la misma secuencia aplicada a la versión con banderas sueltas: mira cuándo aparecen dos banderas encendidas a la vez y cuántos cobros hace cada versión. Simulado, sin red.
>
> El pago del pedido 60234 (90,80 USD) con la Pasarela Ejemplo simulada. Los botones de la pasarela representan su respuesta mientras se cobra. Todos los botones están siempre activos: así ves qué hace cada versión con un evento que no corresponde.
>
> Se usa en la página: https://aaramirez.github.io/frontend/12-patrones.html#12-lab-2

### Práctica (en la terminal): La máquina de pago, sus pruebas y la versión con banderas que falla

Vas a correr las 21 pruebas del capítulo y después la prueba roja, que le pide a la versión con banderas lo mismo que cumple la máquina. Necesitas `panel-ejemplo` instalado (la práctica del capítulo 11 explica cómo descargarlo y hacer `npm install`). Desde su carpeta:

```
npx vitest run cap12_patrones --reporter=verbose
npx vitest run --config cap12_patrones/vitest.rojo.config.js
```

1. En la primera corrida, busca las cinco pruebas de `maquinaPago.test.js` y sus tiempos.
2. En la segunda, lee los dos mensajes de error y compáralos con las pruebas de la máquina que verifican lo mismo.

**Qué observar:** la primera termina con `Tests 21 passed (21)`; las pruebas de la máquina tardan milisegundos porque no dibujan nada ni esperan a la red. La segunda termina con `Tests 2 failed (2)`: `expected [ 'cobrando', 'rechazado' ] to deeply equal [ 'cobrando' ]` (después de un rechazo y un nuevo intento, la pantalla diría «cobrando» y «rechazado» a la vez) y `expected 2 to be 1` (un segundo clic en «Pagar» cobró otra vez). La máquina pasa las mismas comprobaciones porque esas combinaciones no son estados que existan.

No todo merece una máquina. Un desplegable que se abre y se cierra está bien con un booleano. La señal para usarla es la del pago: varios pasos, respuestas asíncronas que pueden llegar en cualquier orden, reglas sobre qué se puede hacer en cada momento y errores caros si se rompen. Los asistentes de varios pasos, la carga de archivos con reintentos y las llamadas en vivo son candidatos típicos.

## Arquitectura por funcionalidades (*feature-sliced*) y la estructura de carpetas

La forma más común de empezar un proyecto de React es por **tipo** de archivo: una carpeta `components/`, otra `hooks/`, otra `services/`, otra `utils/`. Funciona con diez archivos. Con cien, pedir «agrega el filtro por canal a la lista de pedidos» obliga a abrir cuatro carpetas, y borrar la funcionalidad de pago es una búsqueda del tesoro por todo el proyecto.

La alternativa es organizar por **funcionalidad** (*feature*): todo lo de los pedidos en una carpeta, todo lo del pago en otra, cada una con su interfaz, su lógica y su acceso a la API. La metodología pública más detallada de esta idea es **Feature-Sliced Design** (FSD), que ordena el código en capas (de arriba hacia abajo: `app`, `pages`, `widgets`, `features`, `entities` y `shared`), parte cada capa en rebanadas por tema de negocio y fija una regla de dependencias: un módulo solo importa de capas que están debajo, y dos rebanadas de la misma capa no se importan entre sí. El panel usa una versión reducida de tres capas:

```
cap12_patrones/src/
  app/                 une las funcionalidades: App.jsx, proveedores, estilos
  features/
    pedidos/
      index.js         la API pública: ListaPedidos, TablaPedidos, usePedidos
      api/             pedidosApi.js
      model/           usePedidos.js, filtrosStore.js
      ui/              ListaPedidos.jsx, TablaPedidos.jsx y sus pruebas
    pago/
      index.js         FlujoPago, maquinaPago
      model/           maquinaPago.js, pasarelaSimulada.js
      ui/              FlujoPago.jsx
  shared/
    lib/dinero.js      no conoce ninguna funcionalidad
    ui/Tarjeta.jsx
```

*Diagrama: **Las mismas doce piezas, por tipo y por funcionalidad.** Dos columnas. A la izquierda, por tipo: `components/` con seis archivos mezclados (lista, tabla, fila, flujo de pago, tarjeta y la aplicación), `hooks/`, `stores/`, `services/` (la API de pedidos junto a la pasarela simulada), `machines/` y `utils/`. A la derecha, por funcionalidad: `app/`, `features/pedidos/` (con `ui`, `model`, `api` e `index.js`), `features/pago/` (`ui`, `model`, `index.js`) y `shared/`. Un mismo cambio, «filtrar también por canal», se pinta en naranja en las dos: a la izquierda toca cuatro carpetas; a la derecha, una sola. Debajo, las flechas de dependencia permitidas a la derecha: `app` → `features` → `shared`, nunca al revés, y ninguna flecha entre `pedidos` y `pago`.* ([ver el diagrama](https://aaramirez.github.io/frontend/12-patrones.html#12-diagrama-5))

Tres reglas sostienen la estructura, y el proyecto las comprueba solo:

1. **`shared/` no conoce a nadie.** El formato de dinero y la tarjeta no importan de ninguna funcionalidad. Si lo hicieran, dejarían de ser compartibles.
2. **Las funcionalidades no se importan entre sí.** El pago no sabe que existen los pedidos. Cuando una pantalla necesita las dos, las une la capa `app`, que en el panel le pasa a `FlujoPago` el pedido 60234 como prop.
3. **Se entra a una funcionalidad por su `index.js`.** Ese archivo es su **API pública**: lo que exporta se puede usar desde afuera; lo demás es interno y se puede cambiar sin avisar.

Una regla que nadie revisa se rompe en la tercera semana. Por eso `cap12_patrones/fronteras.mjs` es un revisor de unas cincuenta líneas, sin dependencias, que lee los `import` de cada archivo y aplica las tres reglas; la prueba `arquitectura.test.js` lo corre dentro de `npm test`, así que una importación prohibida detiene el cambio en la integración continua como cualquier prueba roja. En proyectos grandes, lo mismo se hace con reglas del *linter* (por ejemplo `eslint-plugin-boundaries` o la regla `no-restricted-imports` de ESLint) o con herramientas como dependency-cruiser.

> **Laboratorio interactivo: Reorganiza el panel de carpetas por tipo a carpetas por funcionalidad, y mira las dependencias entre módulos**
>
> Cambia la organización del panel entre «por tipo», «por funcionalidad» y «por funcionalidad con fronteras». La matriz muestra cuántas importaciones van de cada carpeta a cada otra. Después elige un cambio que pide el equipo de atención (filtrar por canal, cambiar la pasarela, otro formato de dinero o quitar el pago) y mira qué archivos y cuántas carpetas toca en cada organización. Por último, agrega una importación prohibida y mira quién la detecta.
>
> Las doce piezas del panel y sus importaciones reales (quién importa a quién en `cap12_patrones`, más la fila de pedido del capítulo 11). Cambia la organización y el cambio pedido; la matriz cuenta cuántas importaciones van de cada carpeta (fila) a cada otra (columna).
>
> Se usa en la página: https://aaramirez.github.io/frontend/12-patrones.html#12-lab-1

### Práctica (en la terminal): Una importación prohibida, detectada antes de entrar

Vas a correr el revisor de fronteras, a romper una regla a propósito y a ver cómo lo detectan el revisor y `npm test`. Necesitas `panel-ejemplo` instalado. Desde su carpeta:

```
node cap12_patrones/fronteras.mjs
```

Después abre `cap12_patrones/src/features/pago/ui/FlujoPago.jsx` y agrega como primera línea:

```
import { usePedidos } from "../../pedidos/index.js";
```

Y vuelve a correr el revisor y las pruebas de arquitectura:

```
node cap12_patrones/fronteras.mjs
npx vitest run cap12_patrones/src/arquitectura.test.js
```

1. Compara la salida del revisor antes y después del cambio.
2. Lee el mensaje de la prueba que falla.
3. Borra la línea que agregaste y corre el revisor otra vez.

**Qué observar:** antes del cambio, el revisor imprime `Fronteras: 18 archivos revisados, 0 violaciones.` Después, sale con código 1 y dice `features/pago/ui/FlujoPago.jsx → features/pedidos/index.js: la funcionalidad «pago» no puede importar de «pedidos»`, y la prueba de arquitectura falla con el mismo texto. La importación pasa por el `index.js` de los pedidos, así que la regla 3 se cumple, pero rompe la regla 2: el pago dejaría de poder moverse, probarse o borrarse sin los pedidos. Si la necesidad fuera real, la salida correcta es que la capa `app` le pase al pago lo que necesita.

## Micro frontends: cuándo valen la pena

Las carpetas por funcionalidad separan el código de un solo proyecto. Los **micro frontends** (*micro frontends*) llevan la separación más lejos: cada funcionalidad es una aplicación aparte, con su repositorio, su equipo, sus versiones y su despliegue, y una aplicación **contenedora** (*shell* o *host*) las junta en una sola página. El término apareció en el Technology Radar de ThoughtWorks en noviembre de 2016, como la versión del frontend de los microservicios, y en 2019 Cam Jackson le dedicó un artículo extenso en el sitio de Martin Fowler.

*Diagrama: **Un panel hecho de micro frontends.** Arriba, el navegador con una sola página. Debajo, la aplicación contenedora, que trae el menú, la sesión y el enrutado, y carga tres aplicaciones de tres equipos, cada una en su franja con su repositorio y su despliegue: «pedidos» (el equipo de Olga), «pagos» y «catálogo». Cada una se publica en su propio servidor de archivos estáticos y la contenedora la carga en el momento: con Module Federation, con Web Components o con un `iframe`. Abajo, en una banda gris, lo que se comparte con cuidado: React en una sola versión, el sistema de diseño y el contrato de eventos entre aplicaciones. A la derecha, una balanza: «autonomía de los equipos y despliegues independientes» contra «más peso, más piezas que operar y una experiencia que se puede fragmentar».* ([ver el diagrama](https://aaramirez.github.io/frontend/12-patrones.html#12-diagrama-6))

Hay varias formas de integrarlos. En **tiempo de compilación**, cada micro frontend se publica como un paquete de npm y la contenedora los instala; es la más simple, pero cualquier cambio obliga a volver a desplegar la contenedora, lo que anula buena parte de la gracia. En **tiempo de ejecución**, la contenedora los carga desde sus servidores al abrir la página: con **Module Federation**, que llegó con Webpack 5 en 2020 y hoy existe también para otros empaquetadores; con **Web Components**, donde cada aplicación se publica como un elemento propio (`<tienda-pagos>`); con bibliotecas orquestadoras como single-spa; o con el viejo `iframe`, que aísla todo y por eso mismo complica el diseño, la navegación y la accesibilidad.

Valen la pena cuando el problema es de **organización**, no de código: varios equipos que necesitan desplegar sin coordinarse, una aplicación vieja que se migra pieza por pieza a otro framework, o partes con ciclos de vida muy distintos. Su costo es real: cada aplicación puede traer su propia copia de React o de las bibliotecas comunes (más peso, contra todo lo del capítulo 10), hay más piezas que versionar y monitorear, y mantener una experiencia coherente exige un sistema de diseño compartido como el del [capítulo 8](https://aaramirez.github.io/frontend/08-estilos.html). Para un panel con un equipo, como el de Olga, la respuesta es no: las carpetas por funcionalidad con fronteras comprobadas dan casi toda la independencia del código sin ninguno de esos costos. Si mañana la tienda tuviera cinco equipos tocando el mismo panel, la estructura por funcionalidades sería, además, el mejor punto de partida para separarlo.

## Una forma recomendada según algunos lineamientos de referencia: estado, formularios, pruebas y *quality gates*

Con tantas opciones (Redux o Zustand, HOC o hooks, carpetas por tipo o por funcionalidad), un equipo pierde mucho tiempo decidiendo lo mismo en cada proyecto. Por eso conviene fijar una forma por defecto, que se cambia cuando hay una razón y no por gusto. Estos lineamientos de referencia continúan los de la API (el sobre `data`, los errores con `codigo` y `traceId` de [Backend y APIs, cap. 14](https://aaramirez.github.io/backend/14-lineamientos.html)) y se arman con buenas prácticas públicas y bibliotecas abiertas:

| Tema | Por defecto | Por qué | Dónde se vio |
|---|---|---|---|
| Estado del servidor | TanStack Query | caché, revalidación, reintentos y estados de carga sin escribirlos | [cap. 4](https://aaramirez.github.io/frontend/04-estado.html) |
| Estado de la interfaz | `useState` local; si se comparte, contexto o una tienda pequeña de Zustand | lo mínimo que alcanza; Redux Toolkit si hay mucho estado global y se quiere su trazabilidad | cap. 4 y este |
| Flujos con pasos y reglas | una máquina de estados (XState) | sin estados imposibles, probada sin interfaz | este capítulo |
| Formularios | React Hook Form con un esquema de Zod | un esquema como fuente única, en el cliente y en el servidor | [cap. 6](https://aaramirez.github.io/frontend/06-formularios.html) |
| Cliente de la API | uno solo, que traduce el sobre y los errores a estados de la interfaz | el contrato del servidor en un lugar | [cap. 5](https://aaramirez.github.io/frontend/05-consumir-apis.html) |
| Lógica compartida | hooks propios | sin envoltorios en el árbol | este capítulo |
| Estructura | carpetas por funcionalidad con API pública y fronteras comprobadas | cada cambio toca una carpeta | este capítulo |
| Pruebas | Vitest y Testing Library por comportamiento, MSW para la red, Playwright para los caminos principales | confianza sin atarse a la implementación | [cap. 11](https://aaramirez.github.io/frontend/11-pruebas.html) |

La última pieza son los **quality gates** (compuertas de calidad): comprobaciones automáticas que un cambio tiene que pasar en la integración continua antes de entrar. La palabra importante es *automáticas*: lo que depende de que alguien se acuerde, se olvida. Los lineamientos fijan cuatro:

1. **Lint y tipos.** ESLint con las reglas de React y de los hooks, y las fronteras entre carpetas; los tipos de [TypeScript](https://aaramirez.github.io/typescript/temario.html) si el proyecto los usa.
2. **Pruebas.** `npm test` completo, con las de arquitectura incluidas, y Playwright en los caminos principales.
3. **Presupuesto de peso.** El paquete que baja el navegador no pasa de un límite acordado, medido con compresión. Es la versión automática de los presupuestos del [capítulo 10](https://aaramirez.github.io/frontend/10-rendimiento.html).
4. **Auditoría de accesibilidad.** axe-core sobre las páginas principales, sin violaciones nuevas, como la prueba `accesibilidad.spec.js` del capítulo 11; lo que una herramienta automática no ve se revisa con el teclado y un lector de pantalla, como enseña el [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html).

El proyecto trae los dos que no existían en los capítulos anteriores. Las fronteras ya se vieron. El presupuesto de peso es `cap12_patrones/presupuesto.mjs`: lee los archivos que dejó `vite build`, los comprime con gzip como lo haría un servidor y falla si el JavaScript pasa de 110 kB o el CSS de 5 kB. El límite no sale de ninguna norma: cada equipo fija el suyo a partir de lo que mide hoy, con margen, y lo baja cuando puede.

### Práctica (en la terminal): El presupuesto de peso del panel

Vas a armar el paquete de producción del capítulo y a pasarlo por el presupuesto de peso, como lo haría la integración continua. Necesitas `panel-ejemplo` instalado. Desde su carpeta:

```
npx vite build cap12_patrones --config vite.config.js
node cap12_patrones/presupuesto.mjs
```

1. Lee lo que informa Vite al terminar el paquete: el tamaño del JavaScript sin comprimir y con gzip.
2. Lee la salida del presupuesto y su veredicto.
3. Abre `presupuesto.mjs`, baja el límite de `js` a `80` y vuelve a correr la segunda línea. Después déjalo en `110` y borra la carpeta `cap12_patrones/dist`.

**Qué observar:** en la máquina donde se escribió el curso, Vite informó `301.24 kB │ gzip: 93.80 kB` para el JavaScript, y el presupuesto, `ok js: 92.8 kB gzip de 110 kB permitidos`. La diferencia entre las dos cifras de gzip es el nivel de compresión de cada herramienta. Con el límite en 80, el presupuesto imprime `FALLA` y sale con código 1, que es lo que detiene el cambio en la integración continua. Casi todo ese peso es React, TanStack Query, Zustand y XState, no el código del panel: el presupuesto es también una forma de preguntarse, antes de agregar una biblioteca, cuánto cuesta.

> **En la práctica.** **Lo que fija un equipo y lo que deja abierto.** Los lineamientos de un equipo de frontend no dicen cómo escribir cada componente; dicen qué se decide una sola vez. En el caso de Olga, eso es una página: las bibliotecas por defecto de la tabla, la estructura de carpetas con sus tres reglas, las cuatro compuertas de la integración continua y cómo pedir una excepción (por ejemplo, usar Redux Toolkit en una funcionalidad con mucho estado compartido). Lo demás queda a criterio de quien escribe, porque ya está protegido por las pruebas y las compuertas. Una buena señal de que los lineamientos funcionan es que las revisiones de código dejan de discutir dónde va un archivo o qué biblioteca usar, y se concentran en si el cambio resuelve lo que el equipo de atención pidió.

## Lo que te llevas

**Organizar por funcionalidad y separar la lógica de la presentación.** Un contenedor consigue los datos y una presentación los dibuja; hoy esa separación se hace muchas veces con un hook propio, que comparte lógica sin agregar componentes al árbol, mejor que las *render props* y los HOC que le precedieron. Las piezas se combinan por composición, con `children` y espacios con nombre, no por herencia. El flujo unidireccional de Flux y Redux hace que el estado cambie en un solo lugar, siempre por una acción, y se reserva para el estado global de la interfaz. Una máquina de estados convierte un flujo delicado como el pago en estados y transiciones, donde los estados imposibles y el doble cobro no existen. Las carpetas por funcionalidad, con su API pública y tres reglas de dependencia que se comprueban en `npm test`, hacen que cada cambio toque una carpeta. Los micro frontends resuelven un problema de equipos, no de código, y cobran caro. Y una forma recomendada, con estado del servidor en TanStack Query, formularios con React Hook Form y Zod, pruebas por comportamiento y cuatro compuertas automáticas, ahorra decidir lo mismo en cada proyecto. En el capítulo siguiente, todo esto se convierte en instrucciones para que un asistente de programación genere un frontend de producción y no una demo.

## Pruébate

### Pruébate

- **¿Qué diferencia a un componente contenedor de uno de presentación?**
  Respuesta: El contenedor sabe de dónde salen los datos (la API, la tienda de estado) y se los pasa a la presentación; la presentación recibe todo por props, dibuja y avisa con eventos, sin saber que existe una API. Por eso la presentación se prueba y se reutiliza sin red.
- **¿Por qué un hook propio suele ser mejor que un HOC para compartir lógica?**
  Respuesta: Porque no agrega componentes al árbol, se ve de dónde viene cada dato y no hay choques de nombres entre props inyectadas. Con varios HOC encadenados, las props llegan de lugares invisibles.
- **¿Cuáles son los tres principios de Redux?**
  Respuesta: Una sola fuente de verdad (una tienda), un estado que solo se lee y se cambia describiendo lo que pasó con una acción, y cambios hechos por funciones puras, los reductores.
- **En la versión con banderas, ¿cómo aparece el estado «cobrando y rechazado»?**
  Respuesta: Después de un rechazo, `pagar()` enciende `cobrando` pero no apaga `error`. Con la máquina de estados no puede pasar, porque hay un solo estado activo y «cobrando» limpia el error al entrar.
- **¿Por qué el segundo clic en «Pagar» no cobra dos veces con la máquina?**
  Respuesta: Porque cuando llega, la máquina ya está en «cobrando» o en «aprobado», y ninguno de esos estados acepta el evento `PAGAR`: se ignora. No hay una transición por donde pasar.
- **¿Por qué la funcionalidad de pago no puede importar de la de pedidos, ni siquiera por su `index.js`?**
  Respuesta: Porque las funcionalidades de una misma capa no se conocen entre sí: así se pueden mover, probar o borrar por separado. Cuando una pantalla necesita las dos, las une la capa `app`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los estados jerárquicos y paralelos de los *statecharts* de Harel, y qué problema de las máquinas planas resuelven?
   Pista: busca «statecharts state explosion hierarchical parallel states».
2. ¿Qué es el modelo de actores y por qué XState 5 describe sus máquinas como actores?
   Pista: busca «actor model Carl Hewitt» y «XState actors».
3. ¿Cómo comparte dependencias Module Federation entre aplicaciones que se despliegan por separado, y qué pasa si piden versiones distintas de React?
   Pista: busca «Module Federation shared singleton requiredVersion».
4. ¿Qué es la arquitectura de Elm y qué tomó Redux de ella?
   Pista: busca «The Elm Architecture model update view».
5. ¿Qué es la ley de Conway y qué dice sobre la relación entre los equipos y la forma de un sistema?
   Pista: busca «Conway's law 1968».

## Para saber más

### Para saber más

- [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks) · la documentación de React sobre hooks propios, en inglés
- [Three Principles](https://redux.js.org/understanding/thinking-in-redux/three-principles) · los tres principios de Redux en su documentación oficial, en inglés
- [XState](https://stately.ai/docs/xstate) · la documentación de XState 5: máquinas, actores, guardas e invoke, en inglés
- [Feature-Sliced Design](https://feature-sliced.design/) · la metodología de capas, rebanadas y API pública, en inglés
- [Micro Frontends](https://martinfowler.com/articles/micro-frontends.html) · el artículo de Cam Jackson de 2019 en el sitio de Martin Fowler, con sus técnicas y sus costos, en inglés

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
