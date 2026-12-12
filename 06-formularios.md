---
titulo: "Formularios y validación"
curso: "Frontend"
posicion: "Capítulo 06 de 13"
url: https://aaramirez.github.io/frontend/06-formularios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
