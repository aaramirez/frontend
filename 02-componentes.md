---
titulo: "Componentes: props, composición y ciclo de vida"
curso: "Frontend"
posicion: "Capítulo 02 de 13"
url: https://aaramirez.github.io/frontend/02-componentes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
