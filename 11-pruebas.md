---
titulo: "Pruebas de interfaz"
curso: "Frontend"
posicion: "Capítulo 11 de 13"
url: https://aaramirez.github.io/frontend/11-pruebas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pruebas de interfaz

*Olga Montoya cambia una línea del panel de pedidos y no sabe si rompió algo. Puede abrir el navegador y probar a mano cada pantalla, cada filtro y el formulario de nuevo pedido, o puede dejar que unas pruebas lo hagan en segundos, cada vez. Este capítulo arma esas pruebas por niveles: funciones con Vitest, componentes con Testing Library buscando lo que ve la persona, la API simulada con MSW, Playwright con el Chrome instalado creando el pedido 60234 de Renata de punta a punta, capturas que detectan un cambio de un píxel y todo junto en la integración continua.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/frontend/11-pruebas.html.

## Qué probar en el frontend. La pirámide y TDD están en Ingeniería de software

Olga Montoya ya tiene el panel de pedidos de Tienda Ejemplo: la lista que el equipo de atención filtra por estado, la tabla con sus estados de carga, vacío y error del [capítulo 5](https://aaramirez.github.io/frontend/05-consumir-apis.html) y el formulario de nuevo pedido del [capítulo 6](https://aaramirez.github.io/frontend/06-formularios.html). Cada semana le piden algo nuevo, y cada cambio puede romper lo que ya andaba. Este capítulo arma la red que la protege: pruebas automáticas, escritas una vez y repetidas en cada cambio.

> **Imagínalo así.** Un piloto no confía en su memoria antes de despegar: recorre una lista de chequeo. No revisa cómo se fabricó cada tornillo, sino lo que importa para volar: que los flaps se muevan, que los instrumentos marquen, que el combustible alcance. Y la lista no se hace una vez al comprar el avión, sino antes de cada vuelo. Las pruebas de interfaz son esa lista: revisan lo que la persona va a usar, y se repiten antes de cada entrega.

Qué es una prueba automática, por qué se escriben, la **pirámide de pruebas** (*test pyramid*) con sus unitarias, de integración y de punta a punta, los dobles de prueba y el ciclo de **TDD** (*Test-Driven Development*, desarrollo guiado por pruebas) están explicados en [Ingeniería de software, cap. 8 «Pruebas»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html). Aquí se usan esas ideas y se adaptan a la interfaz, que tiene tres particularidades:

1. **La interfaz se usa, no se llama.** Una función del servidor recibe parámetros; un componente recibe clics, teclas y lectores de pantalla. Lo que hay que probar es lo que pasa cuando una persona hace algo.
2. **Casi todo depende de la red.** La lista de pedidos no existe sin la API. Hay que decidir en cada nivel si la red es real, simulada o ninguna.
3. **Lo que se ve también es comportamiento.** Un botón tapado por otro, un total que se sale de su celda o un texto gris sobre gris no rompen ninguna función, pero rompen la pantalla.

Por eso en el frontend la pirámide se dibuja con otra forma. En 2018, Kent C. Dodds, el autor de Testing Library, propuso el **trofeo de pruebas** (*testing trophy*): una base de **análisis estático** (tipos y *linter*, que atrapan errores sin ejecutar nada), una capa delgada de **unitarias**, un cuerpo ancho de **pruebas de integración** (varios componentes juntos, con su cliente HTTP real y la red simulada) y una punta de pruebas **de punta a punta** (*end-to-end*, E2E) en un navegador de verdad. El argumento es de costo y confianza: las de integración dan casi tanta confianza como las de punta a punta y cuestan casi tan poco como las unitarias.

*Diagrama: **La pirámide del frontend, con forma de trofeo.** De abajo hacia arriba, cuatro capas con un ejemplo del panel en cada una. Estáticas: el *linter* y los tipos marcan una variable sin usar. Unitarias: `formatearDinero` convierte `173.70` en «173,70 USD». De componentes e integración, la capa más ancha: la lista con su cliente HTTP real contra la API simulada con MSW. De punta a punta: Playwright abre Chrome y crea el pedido 60234. A la izquierda, una flecha que sube: más confianza en que la persona puede usar el panel. A la derecha, otra: más lentas y más caras de mantener. Las cifras de tiempo son las del proyecto del capítulo en la máquina donde se escribió: de 1 a 4 ms una unitaria, de 9 a 712 ms una de componente, unos 2,6 s la de punta a punta.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-1))

La regla que ordena todo el capítulo viene de Testing Library, y la cumplen las cuatro capas: **cuanto más se parezcan las pruebas a la forma en que se usa el programa, más confianza pueden dar**. Una prueba que revisa que el componente tenga la clase CSS `estado-entregado` sabe cómo está hecho por dentro; una que busca el texto «entregado» sabe lo que ve la persona. La primera falla cuando alguien cambia el nombre de la clase, aunque nada cambió para el usuario; la segunda falla solo cuando la persona deja de ver el estado. A los detalles internos (nombres de variables, clases, el estado de un `useState`, cuántas veces se dibujó algo) se les llama **detalles de implementación** (*implementation details*), y una buena prueba de interfaz no los toca.

¿Qué conviene probar, entonces? En el panel de Olga, lo que el equipo de atención notaría si se rompe:

| Qué | Ejemplo en el panel | Nivel que lo atrapa |
|---|---|---|
| Cálculos y formatos | 90,80 USD como suma de 22,90 y 67,90 | unitaria |
| Lo que muestra un componente | el estado «entregado» como texto, no solo como color | de componente |
| Los cuatro estados de una petición | cargando, vacío, error con `traceId` y con datos | de integración con MSW |
| Reglas de interacción | un doble clic en «Crear pedido» manda una sola petición | de integración |
| El camino principal completo | crear el 60234 y verlo en la lista | de punta a punta |
| Cómo se ve | la tabla no cambió de tamaño ni de color | regresión visual |
| Que se pueda usar con teclado y lector | etiquetas, roles, contraste | auditoría con axe |

## Vitest y Jest

Un **ejecutor de pruebas** (*test runner*) busca los archivos de prueba, los corre, compara lo que pasó con lo que se esperaba y te dice qué falló. En JavaScript, durante casi una década el ejecutor de referencia fue **Jest**, creado en Facebook y, desde 2022, a cargo de la OpenJS Foundation. Jest trajo todo en una caja: el ejecutor, las aserciones con `expect`, los dobles de prueba con `jest.fn()` y las capturas de texto (*snapshots*).

**Vitest** nació en el ecosistema de Vite con una idea sencilla: si el proyecto ya transforma su código con Vite (JSX, módulos ES, alias, CSS), las pruebas deberían usar la misma transformación en lugar de una configuración aparte. Su API es casi la misma de Jest (`describe`, `it`, `expect`; `vi.fn()` en lugar de `jest.fn()`), así que pasar de uno a otro suele ser cambiar las importaciones. La diferencia práctica más visible está en los módulos ES: Vitest los usa de fábrica, mientras que la documentación de Jest todavía describe su soporte de ECMAScript Modules como experimental. Jest sigue siendo enorme y estable, sobre todo en proyectos con Babel, React Native o configuraciones antiguas; Vitest es lo habitual en un proyecto nuevo con Vite, como el del curso.

En `panel-ejemplo`, la configuración común de la raíz (`vite.config.js`) ya trae Vitest con **jsdom**, una implementación en JavaScript del DOM y de las API del navegador que corre en Node. jsdom permite montar componentes de React sin abrir un navegador, con una limitación que conviene recordar: no dibuja nada. No calcula tamaños ni posiciones (`getBoundingClientRect` devuelve ceros) y no sabe si un botón está tapado por otro. Por eso hay cosas que solo puede probar un navegador de verdad.

La prueba más simple del capítulo no necesita ni el DOM. Es `cap11_pruebas/src/dinero.test.js`:

```
import { describe, expect, it } from "vitest";
import { formatearDinero, totalDeLineas } from "./dinero.js";
import { productos } from "./pruebas/datos.js";

describe("formatearDinero", () => {
  it("usa coma decimal y la moneda al final", () => {
    expect(formatearDinero({ monto: "173.70", moneda: "USD" })).toBe("173,70 USD");
  });
});

describe("totalDeLineas", () => {
  it("suma en centavos: 1 cafetera + 1 olla = 90,80", () => {
    const lineas = [{ productoId: 40, cantidad: 1 }, { productoId: 61, cantidad: 1 }];
    expect(totalDeLineas(lineas, productos)).toEqual({ monto: "90.80", moneda: "USD" });
  });
});
```

Cada `it` es un caso: un nombre que dice qué se espera, una preparación, una acción y una verificación, la estructura de tres pasos del capítulo 8 de Ingeniería de software. `toBe` compara con `===`; `toEqual` compara la forma completa de un objeto.

### Práctica (en la terminal): Las pruebas del panel y la que falla a propósito

Vas a descargar el proyecto del curso, instalarlo una vez y correr las 12 pruebas de Vitest del capítulo, y después la prueba roja contra una versión rota de la fila de pedido. Necesitas Node 22.18 o más nuevo. Si ya tienes `panel-ejemplo` instalado de un capítulo anterior, entra en su carpeta y empieza por la línea de `npx vitest`.

```
# Windows (PowerShell)
curl.exe -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
tar -xf panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap11_pruebas --reporter=verbose
npx vitest run --config cap11_pruebas/vitest.rojo.config.js

# macOS y Linux
curl -L -o panel-ejemplo.zip https://aaramirez.github.io/frontend/panel-ejemplo.zip
unzip panel-ejemplo.zip
cd panel-ejemplo
npm install
npx vitest run cap11_pruebas --reporter=verbose
npx vitest run --config cap11_pruebas/vitest.rojo.config.js
```

1. En la primera corrida, lee el tiempo de cada prueba: las de `dinero.test.js`, las de `FilaPedido.test.jsx` y las de `NuevoPedido.test.jsx`.
2. En la segunda, lee los dos mensajes de error y abre `cap11_pruebas/src/roto/FilaPedido.jsx` para ver qué se rompió.

**Qué observar:** la primera corrida termina con `Tests 12 passed (12)`. En la máquina donde se escribió el curso, las unitarias tardaron de 1 a 4 ms, las de componente entre 9 y 172 ms y las del formulario, entre 423 y 712 ms: cada nivel cuesta unas cien veces más que el anterior. La segunda termina con `Tests 2 failed (2)`, y los mensajes no hablan de clases ni de variables, sino de lo que la persona no encontró: `Unable to find an element with the text: 173,70 USD` y `... with the text: entregado`. La versión rota muestra `173.70` y un punto de color. Los tiempos cambian de una máquina a otra.

## Testing Library: probar como lo usa una persona

**Testing Library** es una familia de bibliotecas (para React, Vue, Angular, Svelte y el DOM a secas) que Kent C. Dodds publicó en 2018. Su aporte no es técnico sino de disciplina: te obliga a buscar los elementos como los busca una persona, y te hace difícil tocar los detalles de implementación. No tiene una función para leer el estado de un componente ni para llamar a sus métodos; tiene funciones para encontrar «el botón que se llama Crear pedido» o «el campo cuya etiqueta es Cliente».

Esas funciones se llaman **consultas** (*queries*), y la documentación las ordena por preferencia:

*Diagrama: **Qué consulta usar, en orden de preferencia.** Una escalera de siete peldaños, del más parecido a una persona al menos. Arriba, en verde, `getByRole`: busca por el rol de accesibilidad y su nombre, como un lector de pantalla (`getByRole("button", { name: "Crear pedido" })`). Después `getByLabelText` (el campo de la etiqueta «Cliente»), `getByPlaceholderText`, `getByText` (el texto «173,70 USD»), `getByDisplayValue` y `getByAltText` o `getByTitle`. Abajo, en gris, `getByTestId`, la salida de emergencia: un atributo `data-testid` que la persona no ve. A la derecha de cada peldaño, quién encuentra lo mismo: «una persona que ve y una que usa lector de pantalla», «solo quien ve», «nadie: solo la prueba».* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-2))

La consulta preferida, `getByRole`, tiene un efecto secundario valioso: si la prueba no encuentra el botón por su rol y su nombre, es probable que un lector de pantalla tampoco. Escribir la prueba con roles empuja a escribir el marcado accesible del [capítulo 9](https://aaramirez.github.io/frontend/09-accesibilidad.html). Las variantes de cada consulta dicen qué pasa si no hay nada: `getBy…` falla al instante, `queryBy…` devuelve `null` (para comprobar que algo **no** está) y `findBy…` espera, reintentando hasta un plazo, a que aparezca (para lo que llega después de una petición).

La prueba de la fila del pedido 59521 se lee casi como la describiría una persona:

```
it("muestra el número, la fecha, el estado y el total del pedido 59521", () => {
  render(<table><tbody><FilaPedido pedido={pedido59521} /></tbody></table>);
  const fila = screen.getByRole("row", { name: /59521/ });
  expect(within(fila).getByRole("rowheader")).toHaveTextContent("59521");
  expect(within(fila).getByText("14-10-2026 19:32")).toBeInTheDocument();
  expect(within(fila).getByText("173,70 USD")).toBeInTheDocument();
});
```

`render` monta el componente en el DOM de jsdom; `screen` es la pantalla entera; `within` limita la búsqueda a una parte. `toBeInTheDocument` y `toHaveTextContent` vienen de **jest-dom**, un conjunto de comparadores para el DOM que la raíz del proyecto carga en `vitest.setup.js`.

Para interactuar se usa **user-event**, que simula lo que hace una persona con la secuencia completa de eventos del navegador: al hacer clic, primero el puntero entra, luego se presiona, luego se suelta; al escribir, una tecla por vez. Es la diferencia con disparar a mano un evento `click` suelto, que se salta pasos que un componente real sí recibe. El formulario de nuevo pedido se prueba así:

```
const usuario = userEvent.setup();
render(<NuevoPedido />);
await screen.findByRole("option", { name: "Renata Ortiz" });      // espera a que lleguen los clientes
await usuario.selectOptions(screen.getByRole("combobox", { name: "Cliente" }), "Renata Ortiz");
await usuario.selectOptions(screen.getByRole("combobox", { name: "Producto" }), "Cafetera modelo A");
await usuario.click(screen.getByRole("button", { name: "Agregar línea" }));
// ... la Olla modelo E ...
await usuario.click(screen.getByRole("button", { name: "Crear pedido" }));
expect(await screen.findByRole("status")).toHaveTextContent("Pedido 60234 creado por 90,80 USD.");
```

La primera línea con `findByRole` no es decorado. En la primera versión de esta prueba no estaba, y la prueba pasaba casi siempre y fallaba a veces: elegía «Renata Ortiz» antes de que la respuesta de la API llenara la lista de clientes. A una prueba que pasa o falla sin que cambie el código se le llama **prueba inestable** (*flaky test*), y la causa más común en la interfaz es esa: no esperar lo que llega tarde. La cura es esperar algo que ve la persona (la opción en la lista), nunca un tiempo fijo.

> **Laboratorio interactivo: Rompe un componente y mira qué pruebas fallan y por qué**
>
> Elige un cambio en el panel: dos refactorizaciones que no cambian nada para la persona (renombrar una clase, cambiar `useState` por `useReducer`) y cinco fallas reales o visuales. La tabla muestra qué pasa con siete pruebas: una que revisa detalles de implementación y las seis del proyecto (componente, integración con MSW, formulario, punta a punta, visual y axe), con el mensaje de cada una que falla. Abajo se cuentan las falsas alarmas y las fallas que nadie atrapó. Los mensajes son los que imprimen Vitest y Playwright en el proyecto; la prueba de detalles es un ejemplo de lo que no conviene escribir.
>
> Siete pruebas sobre el panel de pedidos. Los mensajes de las seis del proyecto son los que imprimieron Vitest y Playwright con cada cambio, en la máquina donde se escribió el curso. La primera, «detalles», revisa cómo está hecho el componente por dentro (una clase CSS y su estado interno): es el tipo de prueba que el capítulo desaconseja. Las otras seis son las del proyecto `cap11_pruebas`.
>
> Se usa en la página: https://aaramirez.github.io/frontend/11-pruebas.html#11-lab-2

## Simular la API con MSW

Para probar la lista de pedidos hace falta que alguien responda `GET /api/v1/pedidos`. Hay tres opciones. La primera es levantar la API simulada de verdad (`npm run api`), que funciona pero hace a las pruebas lentas y dependientes de un proceso externo. La segunda es reemplazar `fetch` por una función falsa con `vi.fn()`, que es rápida pero ata la prueba a cómo hace las peticiones el componente: si mañana Olga cambia `fetch` por otro cliente HTTP, todas las pruebas se rompen aunque el panel funcione igual. La tercera es la que usa el capítulo: interceptar las peticiones a nivel de red.

> **Imagínalo así.** En un simulador de vuelo, la cabina es la de verdad: los mismos instrumentos, las mismas palancas. Lo simulado es el mundo de afuera: el viento, la pista, la torre de control. El piloto no sabe que no está volando, y por eso lo que aprende sirve en el avión. MSW hace eso con el panel: el componente, su cliente HTTP y su `fetch` son los de verdad; lo simulado es el servidor del otro lado.

**MSW** (*Mock Service Worker*) es una biblioteca de Artem Zakharchenko que intercepta las peticiones donde salen. En el navegador usa un **Service Worker**, el mismo mecanismo que permite a una aplicación funcionar sin conexión: un script que se interpone entre la página y la red. En Node, donde no hay Service Workers, intercepta los módulos de red. En los dos casos, las peticiones se atienden con **manejadores** (*handlers*) que tú escribes, y el código de la aplicación no se entera de nada. El proyecto usa MSW 3, que ya está en la raíz de `panel-ejemplo`.

*Diagrama: **Una petición atendida por MSW.** Cinco participantes con sus líneas de vida: la prueba, el componente `ListaPedidos`, el cliente `api.js`, el interceptor de MSW y el manejador. ① La prueba hace `render(<ListaPedidos />)`. ② El componente llama a `listarPedidos()`. ③ El cliente hace `fetch("…/api/v1/pedidos?limite=10")`, igual que en el navegador. ④ El interceptor la atrapa antes de que salga a la red (una barrera dibujada: «aquí no hay servidor»). ⑤ Busca un manejador que coincida con `GET */api/v1/pedidos` y lo llama. ⑥ El manejador responde `{data: [59521, 59530], meta: {total: 2}}`. ⑦ El cliente recibe la respuesta como si viniera del servidor y el componente dibuja dos filas. Abajo, la variante de error: `server.use(...)` cambia solo para esa prueba la respuesta por un `503 servicio-no-disponible` con `traceId`.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-3))

Los manejadores del capítulo están en `cap11_pruebas/src/pruebas/servidor.js`. Responden con el mismo sobre de [algunos lineamientos de referencia](https://aaramirez.github.io/backend/14-lineamientos.html) que la API de Diego Paz: `data` en el éxito, `error` con `codigo`, `mensaje` y `traceId` en el fallo.

```
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";

export const manejadores = [
  http.get("*/api/v1/pedidos", ({ request }) => {
    const estado = new URL(request.url).searchParams.get("estado");
    const data = estado ? pedidos.filter((p) => p.estado === estado) : pedidos;
    return HttpResponse.json({ data, meta: { limite: 10, total: data.length, siguienteCursor: null } });
  }),
  http.post("*/api/v1/pedidos", () =>
    HttpResponse.json({ data: pedido60234 }, { status: 201, headers: { Location: "/api/v1/pedidos/60234" } }),
  ),
];
export const server = setupServer(...manejadores);
```

El archivo `preparar.js` lo enciende antes de las pruebas (`server.listen`), devuelve los manejadores a los de fábrica después de cada una (`server.resetHandlers`) y lo apaga al final. La opción `onUnhandledRequest: "error"` hace que una prueba falle si el componente pide una ruta que nadie simuló: así no hay peticiones escapándose a una red real. Cada prueba puede cambiar la respuesta para su caso:

```
it("muestra el error con su código de rastreo cuando la API responde 503", async () => {
  server.use(http.get("*/api/v1/pedidos", () => errorApi(503, "servicio-no-disponible", "El servicio no está disponible.")));
  render(<ListaPedidos />);
  const alerta = await screen.findByRole("alert");
  expect(alerta).toHaveTextContent("servicio-no-disponible");
  expect(alerta).toHaveTextContent("4f9c2a7e1b3d5f60");
});
```

Con cuatro pruebas así se cubren los cuatro estados de la lista: cargando, con datos, vacía y con error. Otra comprueba el filtro: elige «pagado» en el desplegable y verifica que la petición llevó `estado=pagado` y que solo queda el 59530 de Martina García. Y una del formulario comprueba una regla que importa mucho en una tienda: que un doble clic en «Crear pedido» mande **una sola** petición, con la clave `Idempotency-Key` que se genera una vez por intención, como pide [Backend y APIs, cap. 16](https://aaramirez.github.io/backend/16-idempotencia.html).

Los mismos manejadores sirven en el navegador. Con `setupWorker` en lugar de `setupServer`, MSW registra su Service Worker y el panel funciona en desarrollo sin ninguna API levantada; en la pestaña Red de las DevTools, las respuestas aparecen marcadas como servidas por el Service Worker. Es útil para trabajar en una pantalla antes de que exista su ruta en el servidor, siempre que el contrato esté acordado.

## Playwright: pruebas de punta a punta

Las pruebas con jsdom y MSW tienen dos puntos ciegos: no hay navegador que dibuje, y no hay servidor de verdad. Una prueba **de punta a punta** quita las dos simulaciones: abre un navegador real, carga la aplicación servida como en desarrollo o producción y la usa contra una API que corre de verdad. Es la que más se parece a una persona usando el panel, y la más lenta y frágil de todas.

La historia de estas herramientas empieza con **Selenium** (2004), que controlaba el navegador desde afuera y cuyo protocolo se volvió la norma **WebDriver** del W3C en 2018. Después llegaron Cypress, que corre dentro del navegador, y Puppeteer, de Google, para controlar Chrome. En enero de 2020, parte del equipo que había hecho Puppeteer publicó en Microsoft **Playwright**, que controla Chromium, Firefox y WebKit con una sola API y que hoy es una de las herramientas más usadas para esto. Tres ideas lo hacen menos frágil que sus antecesores:

- **Localizadores** (*locators*) por rol y por texto, los mismos de Testing Library: `page.getByRole("button", { name: "Crear pedido" })`.
- **Espera automática** (*auto-waiting*): antes de hacer clic, espera a que el elemento exista, sea visible, esté habilitado y no se mueva. No hace falta escribir esperas fijas.
- **Aserciones que reintentan** (*web-first assertions*): `await expect(fila).toBeVisible()` vuelve a mirar hasta que se cumple o se agota el plazo (5 segundos por defecto).

El proyecto no descarga navegadores. La configuración de `cap11_pruebas/playwright.config.js` dice `channel: "chrome"`, que le pide a Playwright usar el Google Chrome que ya está instalado en la máquina en lugar de bajar su propia copia de Chromium. Esa configuración también levanta lo que la prueba necesita y lo apaga al terminar: la API simulada de la raíz y el servidor de Vite del capítulo, cada uno en su puerto (`PUERTO_API` y `PUERTO_WEB`, 8000 y 5173 si no se dice otro).

*Diagrama: **Las piezas de una prueba de punta a punta.** Tres franjas. A la izquierda, en Node: el ejecutor de Playwright con `crear-pedido.spec.js`. En el centro, el navegador: el Google Chrome instalado (`channel: "chrome"`), controlado por el ejecutor con el protocolo de herramientas de Chrome (CDP). A la derecha, los servidores que la configuración `webServer` levanta antes de la prueba y apaga después: Vite en `localhost:5173`, que sirve el panel y pasa `/api` al proxy, y la API simulada en `127.0.0.1:8000`, con los pedidos en memoria. Las flechas: el ejecutor manda «haz clic» a Chrome; Chrome pide la página a Vite; el panel pide `/api/v1/pedidos`; Vite la pasa a la API. Abajo, lo que vuelve: capturas, la traza y el informe HTML.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-4))

La prueba recorre lo que hace una persona del equipo de atención, en cinco pasos con nombre. `test.step` agrupa las acciones de cada paso en el informe, y la función `capturar` adjunta una captura de pantalla al final de cada uno:

```
test("crear el pedido 60234 de Renata desde el panel", async ({ page }) => {
  await test.step("1. abrir el panel", async () => {
    await page.goto("/");
    await expect(page.getByRole("row", { name: /59521/ })).toBeVisible();
    await capturar(page, "1-panel");
  });
  // 2. elegir a Renata Ortiz · 3. agregar 1 Cafetera modelo A y 1 Olla modelo E
  await test.step("4. crear el pedido", async () => {
    await page.getByRole("button", { name: "Crear pedido" }).click();
    const aviso = page.getByRole("region", { name: "Nuevo pedido" }).getByRole("status");
    await expect(aviso).toHaveText("Pedido 60234 creado por 90,80 USD.");
    await capturar(page, "4-creado");
  });
  // 5. verlo en la lista, en estado «creado»
});
```

El localizador del paso 4 tiene una historia. La primera versión decía solo `page.getByRole("status")` y falló con un error de **modo estricto** (*strict mode violation*): había dos elementos con ese rol, el aviso del formulario y el «Cargando pedidos…» de la lista, que se estaba recargando. Playwright se niega a adivinar cuál querías y falla. La corrección fue buscar el aviso dentro de la región «Nuevo pedido». Ninguna prueba con jsdom había mostrado ese choque, porque cada una montaba un componente suelto: es exactamente lo que una prueba de punta a punta encuentra y las demás no.

Como la API simulada guarda los pedidos en memoria y la configuración la levanta nueva en cada corrida, el pedido creado es siempre el 60234, el número que fija la ficha de Tienda Ejemplo. Si una prueba de punta a punta dependiera de datos que dejó la corrida anterior, sería inestable por diseño.

> **Laboratorio interactivo: Una prueba de punta a punta grabada: crea un pedido y mira cada paso con su captura**
>
> Avanza paso a paso o reproduce la prueba completa, y mira en cada paso la captura de la pantalla, la acción de Playwright y cuánto esperó. Después elige un problema en la aplicación (la API lenta, la API caída, el botón con otro nombre o la lista que no se refresca) y vuelve a correrla: verás en qué paso falla, con qué mensaje y por qué la espera automática aguanta una API lenta pero no una caída. Los tiempos son simulados, con valores parecidos a los del proyecto.
>
> La prueba `crear-pedido.spec.js` del capítulo, paso a paso. Elige si la aplicación tiene algún problema y avanza o reproduce: la captura muestra la pantalla al terminar cada paso. Los tiempos son simulados.
>
> Se usa en la página: https://aaramirez.github.io/frontend/11-pruebas.html#11-lab-1

### Práctica (en la terminal): El pedido 60234 creado por Chrome, con una captura por paso

Vas a correr las pruebas de Playwright del capítulo con el Google Chrome de tu máquina, sin descargar navegadores, y a abrir el informe con las capturas. Necesitas el proyecto instalado y Google Chrome. Desde la carpeta `panel-ejemplo`, la primera línea crea la captura de referencia de la prueba visual, que la sección siguiente usa; la segunda corre las tres pruebas y la tercera abre el informe.

```
# Windows (PowerShell)
npx playwright test --config cap11_pruebas/playwright.config.js --update-snapshots
npx playwright test --config cap11_pruebas/playwright.config.js
npx playwright show-report cap11_pruebas/playwright-report

# macOS y Linux
npx playwright test --config cap11_pruebas/playwright.config.js --update-snapshots
npx playwright test --config cap11_pruebas/playwright.config.js
npx playwright show-report cap11_pruebas/playwright-report
```

1. Si el puerto 8000 o el 5173 están ocupados, la configuración avisa; en ese caso define otro con `$env:PUERTO_API = "8100"` en PowerShell, o antepón `PUERTO_API=8100` al comando en macOS y Linux.
2. En el informe, abre la prueba «crear el pedido 60234 de Renata desde el panel», despliega los cinco pasos y mira las capturas adjuntas.
3. Detén el informe con Ctrl+C en la terminal.

**Qué observar:** la segunda línea imprime tres `ok` (la auditoría de accesibilidad, la creación del pedido y la prueba visual) y `3 passed`, en unos 14 segundos en la máquina donde se escribió el curso, de los que la creación del pedido tomó unos 2,6. Casi todo el resto es levantar los dos servidores y Chrome. En las capturas se ve el panel vacío, a Renata elegida, las dos líneas con el total de 90,80 USD, el aviso «Pedido 60234 creado» y la fila nueva en la lista. Si cambias el texto del botón «Crear pedido» por «Guardar pedido» en `NuevoPedido.jsx` y vuelves a correr, la prueba falla en el paso 4 con `locator.click: Test timeout of 30000ms exceeded` y `waiting for getByRole('button', { name: 'Crear pedido' })`: un clic espera hasta que se agota el plazo de la prueba, 30 segundos por defecto. Deja el texto como estaba al terminar.

## Regresión visual

Ninguna de las pruebas anteriores se da cuenta si la tabla de pedidos cambia de tamaño, si un color se vuelve ilegible o si un margen empuja el total fuera de la pantalla. Para eso existe la **regresión visual** (*visual regression testing*): sacar una captura de pantalla, compararla píxel por píxel con una **captura de referencia** (*baseline*) aprobada antes, y fallar si difieren más de un umbral.

*Diagrama: **Cómo decide una prueba visual.** Tres cuadros en fila con la lista de pedidos. El primero, «referencia», aprobada antes: 760 × 576 píxeles. El segundo, «actual», después de cambiar el relleno de las celdas de 8 a 10 píxeles: 760 × 620, la tabla un poco más alta. El tercero, «diferencia»: la misma imagen apagada con los píxeles distintos en rojo, que forman bandas en cada fila. Debajo, la cuenta: 13 220 píxeles distintos, el 3 % de la imagen, contra un umbral de 1 % (`maxDiffPixelRatio: 0.01`). Veredicto, en naranja: falla. Al costado, las dos salidas posibles: si el cambio fue a propósito, se aprueba la nueva referencia con `--update-snapshots`; si no, se corrige el código.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-5))

En Playwright es una línea: `await expect(lista).toHaveScreenshot("lista-pedidos.png")`. La primera vez no hay referencia, así que se crea con `--update-snapshots`. Las siguientes, compara. El archivo `visual.spec.js` del capítulo captura solo la región «Pedidos», con un tamaño de ventana fijo, y la configuración desactiva las animaciones y tolera hasta un 1 % de píxeles distintos.

Tres cuidados hacen que una prueba visual sirva en lugar de molestar:

1. **Datos fijos.** Si la lista mostrara la hora actual o pedidos al azar, cada captura sería distinta. La API simulada genera sus pedidos con una semilla fija, así que la lista es la misma en cada corrida. Lo que cambia solo (una fecha, un avatar) se tapa con la opción `mask`.
2. **Una referencia por sistema operativo.** Windows, macOS y Linux dibujan el texto con fuentes y suavizados distintos; la misma página da capturas distintas. Playwright agrega el sistema al nombre del archivo (`lista-pedidos-win32.png`) y las referencias de la integración continua se generan en el mismo sistema donde corre.
3. **Pocas y en lo que importa.** Una captura de página entera falla con cualquier cambio de texto. Conviene capturar componentes o regiones estables, y usar el resto de las pruebas para el comportamiento.

Hay servicios que hacen esto a escala, guardando las referencias en la nube y mostrando las diferencias para que alguien las apruebe en cada cambio; Chromatic (de los creadores de Storybook) y Percy son ejemplos del mercado. Las capturas de Playwright alcanzan para empezar.

### Práctica (en la terminal): Un cambio de dos píxeles que ninguna otra prueba ve

Vas a cambiar el relleno de las celdas de la tabla y a correr de nuevo la prueba visual, y después la de Vitest, para comparar qué ve cada una. Necesitas haber corrido la práctica anterior, que creó la referencia. Abre `cap11_pruebas/src/panel.css`, busca la regla `th, td` y cambia `padding: 8px` por `padding: 10px`. Después, desde `panel-ejemplo`:

```
npx playwright test --config cap11_pruebas/playwright.config.js visual
npx vitest run cap11_pruebas
```

1. Lee el mensaje de la prueba visual: los tamaños de las dos imágenes y el número de píxeles distintos.
2. Abre la carpeta `cap11_pruebas/test-results/` y mira las tres imágenes que dejó la prueba: `-expected`, `-actual` y `-diff`.
3. Vuelve a dejar `padding: 8px` en el CSS y borra la carpeta `cap11_pruebas/test-results/`.

**Qué observar:** la prueba visual falla con `Expected an image 760px by 576px, received 760px by 620px. 13220 pixels (ratio 0.03 of all image pixels) are different` en la máquina donde se escribió el curso; las cifras exactas dependen del sistema y sus fuentes. Las 12 pruebas de Vitest, en cambio, siguen pasando: para jsdom, que no dibuja nada, el relleno de una celda no existe. Si el cambio hubiera sido a propósito, la salida correcta sería aprobarlo con `--update-snapshots`, no relajar el umbral.

## Pruebas en la integración continua

Una prueba que nadie corre no protege nada. La **integración continua** (*continuous integration*, CI) es la práctica de correr automáticamente las pruebas en un servidor cada vez que alguien sube un cambio, antes de que se mezcle con el código de los demás. Cómo se diseña un sistema de integración y entrega continuas, sus etapas y sus entornos es tema de [DevOps](https://aaramirez.github.io/devops/temario.html); aquí interesa qué pruebas del frontend van ahí y en qué orden.

*Diagrama: **Las pruebas del panel en la integración continua.** Una banda horizontal con seis etapas, de izquierda a derecha, cada una con su tiempo aproximado en el proyecto: ① llega un cambio (*push* o *pull request*); ② `npm ci` instala exactamente lo de `package-lock.json`; ③ el *linter* y los tipos, en segundos; ④ `npm test` corre Vitest con jsdom y MSW, unos segundos; ⑤ el paquete con `vite build` y el presupuesto de peso; ⑥ Playwright con Chrome: punta a punta y axe, unos 15 segundos. Entre etapas, una compuerta: si una falla, las siguientes no corren y el cambio queda marcado en rojo. Abajo, la regla del orden: primero lo barato, que falla rápido; al final lo caro. Al costado de la última etapa, el informe de Playwright guardado como artefacto cuando algo falla.* ([ver el diagrama](https://aaramirez.github.io/frontend/11-pruebas.html#11-diagrama-6))

El orden importa por el costo: si un error de tipos se detecta en diez segundos, no tiene sentido esperar a que Chrome arranque para enterarse. El archivo `cap11_pruebas/ci/pruebas.yml` es un flujo de **GitHub Actions**, el sistema de integración continua de GitHub, escrito para leer:

```
jobs:
  pruebas:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm test
      - run: npx playwright test --config cap11_pruebas/playwright.config.js --grep-invert "se ve igual"
      - uses: actions/upload-artifact@v4
        if: failure()
        with: { name: informe-playwright, path: cap11_pruebas/playwright-report }
```

Tres decisiones de ese archivo se repiten en casi cualquier proyecto:

- **`npm ci` en lugar de `npm install`.** Instala exactamente las versiones de `package-lock.json` y falla si no coinciden con `package.json`. En el servidor no se quiere que una prueba pase hoy y falle mañana porque salió una versión nueva de una dependencia.
- **El mismo Chrome, sin descargar.** La imagen `ubuntu-latest` de GitHub Actions ya trae Google Chrome instalado, así que `channel: "chrome"` funciona allí igual que en la máquina de Olga. Si un proyecto necesitara Firefox o WebKit, ahí sí se instalarían con Playwright.
- **La visual, aparte.** Las referencias de la prueba visual de Olga son de Windows, y el servidor es Linux. Por eso este flujo la excluye con `--grep-invert`; un equipo que la quiera en la integración continua genera y aprueba las referencias en el mismo sistema del servidor.

La configuración de Playwright también cambia en la integración continua: con la variable `CI` definida, reintenta dos veces una prueba que falla (`retries: enCI ? 2 : 0`). Los reintentos esconden la inestabilidad en lugar de curarla, así que el informe marca como **inestable** (*flaky*) la prueba que pasó al segundo intento; un equipo sano las revisa en lugar de ignorarlas. Y si la prueba falla de verdad, el informe con capturas y la **traza** (*trace*) quedan como artefacto para descargar: la traza de Playwright es una grabación con el DOM, la red y la consola de cada paso, que se abre con `npx playwright show-trace`.

> **En la práctica.** **Lo que cambia en el equipo cuando hay pruebas.** Antes de las pruebas, cada entrega del panel pasaba por una tarde de clics: Olga y alguien del equipo de atención abrían cada pantalla, creaban un pedido de prueba y revisaban la lista. Con la integración continua corriendo `npm test` y Playwright en cada cambio, esa tarde se convierte en unos minutos de espera y en una revisión enfocada en lo nuevo. Las pruebas no reemplazan a la persona que mira el panel con ojos de usuario (la prueba exploratoria encuentra lo que nadie pensó en automatizar), pero la liberan de repetir lo que ya se sabe que funciona. Y cuando una falla, falla con un mensaje que dice qué dejó de ver la persona: «no encuentro el botón Crear pedido», no «la variable `x` vale `undefined`».

## Lo que te llevas

**Probar el comportamiento que ve la persona, no los detalles de la implementación.** En el frontend, la pirámide toma forma de trofeo: análisis estático en la base, pocas unitarias para cálculos y formatos, muchas de integración que montan componentes reales con su cliente HTTP real contra una API simulada con MSW, y unas pocas de punta a punta con Playwright y un Chrome de verdad. Vitest corre las pruebas con la misma transformación de Vite y casi la misma API de Jest; jsdom pone un DOM sin dibujar nada. Testing Library obliga a buscar como una persona (rol, etiqueta, texto), y así las pruebas sobreviven a las refactorizaciones y empujan hacia el marcado accesible. MSW intercepta las peticiones en la red y permite probar los cuatro estados de cada pantalla sin servidor. Playwright espera solo, reintenta sus aserciones y encuentra lo que nadie ve al probar piezas sueltas. La regresión visual atrapa los píxeles que el resto ignora, y la integración continua corre todo en orden, de lo barato a lo caro, en cada cambio. En el capítulo siguiente, esas mismas piezas se ordenan en carpetas y patrones para que el panel siga siendo fácil de probar cuando crezca.

## Pruébate

### Pruébate

- **¿Por qué una prueba que busca la clase CSS `estado-entregado` es peor que una que busca el texto «entregado»?**
  Respuesta: Porque la clase es un detalle de implementación: la primera falla si alguien la renombra aunque nada cambie para la persona, y sigue pasando si el texto desaparece y solo queda el color. La segunda falla justo cuando la persona deja de ver el estado.
- **¿Qué diferencia hay entre `getByRole`, `queryByRole` y `findByRole`?**
  Respuesta: `getBy…` falla si no encuentra el elemento; `queryBy…` devuelve `null`, para comprobar que algo no está; `findBy…` devuelve una promesa que espera, reintentando, a que el elemento aparezca, para lo que llega después de una petición.
- **¿Por qué MSW es preferible a reemplazar `fetch` con una función falsa?**
  Respuesta: Porque intercepta a nivel de red: el componente y su cliente HTTP son los reales, y la prueba no depende de cómo se hace la petición. Si se cambia `fetch` por otro cliente, las pruebas siguen sirviendo.
- **La prueba visual falla y la de Vitest pasa después de cambiar el relleno de una celda. ¿Por qué?**
  Respuesta: Porque jsdom no dibuja: no calcula tamaños ni posiciones, así que para Vitest el relleno no existe. La prueba visual compara una captura real de Chrome con la referencia y ve 13 220 píxeles distintos.
- **¿Qué es una prueba inestable y cuál es su causa más común en la interfaz?**
  Respuesta: Una que pasa o falla sin que cambie el código. En la interfaz, casi siempre es no esperar lo que llega tarde, como las opciones que se llenan después de una respuesta de la API. Se cura esperando algo visible, no un tiempo fijo.
- **¿Por qué el flujo de integración continua corre Vitest antes que Playwright?**
  Respuesta: Porque Vitest tarda segundos y Playwright necesita levantar servidores y un navegador. Si hay un error que una prueba barata detecta, se sabe antes y no se gasta tiempo en las caras.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el árbol de accesibilidad del navegador y cómo calcula el «nombre accesible» de un botón o un campo?
   Pista: busca «Accessible Name and Description Computation» del W3C.
2. ¿Qué es el protocolo de herramientas de Chrome (CDP) y en qué se diferencia de WebDriver BiDi?
   Pista: busca «Chrome DevTools Protocol» y «WebDriver BiDi W3C».
3. ¿Cómo funciona por dentro el ciclo de vida de un Service Worker (registro, instalación y activación)?
   Pista: busca «Service Worker lifecycle» en web.dev o MDN.
4. ¿Qué es la prueba de mutación y qué mide que la cobertura no mide?
   Pista: busca «mutation testing Stryker JavaScript».
5. ¿Qué son las pruebas de contrato dirigidas por el consumidor y cómo se usarían entre el panel y la API de pedidos?
   Pista: busca «consumer-driven contract testing Pact».

## Para saber más

### Para saber más

- [Guiding Principles](https://testing-library.com/docs/guiding-principles) · los principios de Testing Library y su frase central, en inglés
- [About Queries](https://testing-library.com/docs/queries/about) · las consultas y su orden de prioridad, en inglés
- [Mock Service Worker](https://mswjs.io/docs/) · la documentación de MSW: manejadores, navegador y Node, en inglés
- [Browsers: Google Chrome & Microsoft Edge](https://playwright.dev/docs/browsers) · cómo usar con Playwright el Chrome instalado con channel, en inglés
- [Visual comparisons](https://playwright.dev/docs/test-snapshots) · toHaveScreenshot, referencias por sistema y umbrales, en inglés
- [The Testing Trophy and Testing Classifications](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications) · el artículo de Kent C. Dodds sobre el trofeo de pruebas, en inglés
