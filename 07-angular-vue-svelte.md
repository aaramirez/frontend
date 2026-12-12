---
titulo: "Angular, Vue y Svelte comparados"
curso: "Frontend"
posicion: "Capítulo 07 de 13"
url: https://aaramirez.github.io/frontend/07-angular-vue-svelte.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
