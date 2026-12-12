---
titulo: "Tabla de contenido"
curso: "Frontend"
url: https://aaramirez.github.io/frontend/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
