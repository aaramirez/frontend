---
titulo: "Patrones y arquitectura del frontend"
curso: "Frontend"
posicion: "Capítulo 12 de 13"
url: https://aaramirez.github.io/frontend/12-patrones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
