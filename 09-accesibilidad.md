---
titulo: "Accesibilidad de aplicaciones"
curso: "Frontend"
posicion: "Capítulo 09 de 13"
url: https://aaramirez.github.io/frontend/09-accesibilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
