---
titulo: "Estado: local, global y del servidor"
curso: "Frontend"
posicion: "Capítulo 04 de 13"
url: https://aaramirez.github.io/frontend/04-estado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
