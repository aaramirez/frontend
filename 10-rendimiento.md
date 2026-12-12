---
titulo: "Rendimiento: Core Web Vitals"
curso: "Frontend"
posicion: "Capítulo 10 de 13"
url: https://aaramirez.github.io/frontend/10-rendimiento.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
