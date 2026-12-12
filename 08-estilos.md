---
titulo: "Estilos y sistemas de diseño"
curso: "Frontend"
posicion: "Capítulo 08 de 13"
url: https://aaramirez.github.io/frontend/08-estilos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
