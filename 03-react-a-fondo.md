---
titulo: "React a fondo: hooks, efectos y contexto"
curso: "Frontend"
posicion: "Capítulo 03 de 13"
url: https://aaramirez.github.io/frontend/03-react-a-fondo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
