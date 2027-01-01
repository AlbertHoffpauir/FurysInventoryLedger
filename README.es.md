![Fury's Inventory Toolset](docs/images/banner.png)

# Fury's Inventory Toolset

Antes Fury's Inventory Ledger. Su carpeta en AddOns sigue siendo `FurysInventoryLedger`.

[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | **Español** | [Русский](README.ru.md) | [日本語](README.jp.md) | [简体中文](README.zh.md)

**Sitio web:** guías, vídeos y novedades. [toolset.furyous.me](https://toolset.furyous.me/addons/inventory.html) (en inglés)

*Traducción automática del README en inglés. Si hay diferencias, vale el original en inglés. El addon muestra sus textos en el idioma de tu cliente del juego.*

**Aviso sobre IA:** El código de este addon se escribió con la ayuda de IA, a partir de mis diseños e indicaciones. Pruebo cada versión en el juego con mis propios personajes antes de publicarla, y me encargo de mantenerlo.

<!-- md-only -->
**Cada objeto que tienes, en una sola lista.**
<!-- /md-only -->

¿Te has preguntado alguna vez dónde acabó aquel objeto, o cuántos tienes de verdad de algo? El addon guarda una lista de cada objeto que tienes: en cada personaje, en el banco, el arcón de artesanía, el almacén de tu casa, la Cámara de mobiliario y los muebles colocados en tus casas. También guarda tu oro y cualquier otro tipo de dinero. Consúltalo todo en una sola página de resumen, encuentra cualquier objeto en segundos o lleva la lista a Excel.

**Tutorial en vídeo:** mira cómo funciona todo en mi vídeo. [Verlo en YouTube](https://youtube.com/live/t_zxZSmJ8zw) (en inglés).

## Lo que necesitas

Necesitas tres bibliotecas pequeñas. Son gratis, y el addon no carga sin ellas. Busca cada una en Minion e instálala.

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html) (versión 43 o más reciente). Crea la página de ajustes.
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html) (2026.12.29.08 o posterior). Contiene el aspecto, las ventanas emergentes y las ventanas de ajustes que comparten todos los addons de Fury.
- [LibAsync](https://www.esoui.com/downloads/info2125-LibAsync.html) (3.1.6 o más reciente), de votan, Sharlikran y Dack. Reparte el trabajo del addon para que el juego siga fluido.

**Solo para el Valor de mercado (opcional):** un addon de precios. Tamriel Trade Centre funciona por sí solo. O usa LibPrice con Tamriel Trade Centre, Master Merchant o Arkadius' Trade Tools.

El addon está hecho para teclado y ratón. No está hecho ni probado para el modo mando.

## Tus primeros cinco minutos

1. Instala el addon y las tres bibliotecas, y luego inicia el juego.
2. Inicia sesión con uno de tus personajes.
3. Escribe `/fledger` en el chat y pulsa Enter. Se abre el resumen.
4. La primera vez se abre también la guía **Empieza aquí**. Síguela. Lleva unos dos minutos.
5. Inicia sesión una vez con cada uno de tus otros personajes. Abre una vez cada cofre de almacenamiento y la Cámara de mobiliario. Entra una vez en cada casa que tengas.

Eso es todo. A partir de ahora la lista se mantiene al día sola mientras juegas.

## La guía «Empieza aquí»

Empieza aquí es una guía corta con los interruptores reales del addon. Lo que ajustas en la guía queda ajustado de verdad. Tiene 6 pasos y lleva unos 2 minutos.

- Se abre sola la primera vez que abres el resumen.
- **Atrás**, **Siguiente** y **Saltar** están abajo. **Saltar** cierra la guía para siempre, la X solo por ahora. Haz clic en un punto para ir a cualquier paso.
- Nada se enciende solo. La línea en las descripciones emergentes de objetos lleva la marca **(recomendado)** como un buen primer intento, pero sigue apagada hasta que haces clic en ella.
- El último paso muestra qué está activado y qué no.
- El primer y el último paso tienen un botón para el vídeo de introducción.
- ¿Otra vez? Haz clic en **Empieza aquí** en la barra de título del resumen, o escribe `/fledger start`.

Los 6 pasos:

1. **Te damos la bienvenida a Fury's Inventory Toolset**: Una sola lista de todo lo que tienes: cada personaje, el banco, el arcón de artesanía y tus casas.
2. **Ábrelo y llénalo**: El resumen es la ventana principal. Una lista llamada Por leer te dice lo que falta.
3. **Busca cualquier cosa que tengas**: ¿Buscas un objeto? El addon sabe dónde está.
4. **La ventana de inventario**: Una segunda ventana muestra todos los objetos de todas las cuentas. Puede ponerse junto a tu bolsa o al banco.
5. **Extras: valor y copia**: Mira cuánto vale todo. Copia tu lista en una hoja de cálculo.
6. **Todo listo**: Buen trabajo. Esto es lo que has activado.

## Cómo abrir cada cosa

- **Resumen:** escribe `/fledger` y pulsa Enter.
- **Ventana de inventario:** escribe `/fledger window`, o actívala junto a la bolsa o el banco (ver más abajo).
- **Teclas:** pulsa Esc, haz clic en **Controles** y luego en **Fury's Addons**. Bajo **Fury's Inventory Toolset** puedes poner una tecla para abrir o cerrar el resumen, la ventana de copia y la ventana de inventario. Todas empiezan sin tecla.

## Qué lista

- **Cada personaje:** sus bolsas, el equipo que lleva, el equipo de su compañero y su dinero (oro, Puntos de Alianza, Tel Var, vales de encargos).
- **Toda tu cuenta:** el banco, el arcón de artesanía, el dinero del banco y el dinero compartido por la cuenta, como los Cristales de transmutación y las Llaves de los Intrépidos.
- **Almacén de casa:** cada cofre, por su nombre o apodo, y la **Cámara de mobiliario**.
- **Muebles colocados:** contados por casa, en las casas que tienes.

El mismo objeto en el mismo lugar se suma. Las copias robadas tienen su propia fila.

## Cuándo lee

- Cuando inicias sesión, y un momento después de que cambie algo en tus bolsas, el banco o el arcón de artesanía.
- Almacén de casa y Cámara de mobiliario: cuando los abres y los cierras.
- Muebles colocados: cuando entras en una casa que tienes, y después de colocar o recoger muebles allí.
- Tus otros personajes solo se actualizan cuando inicias sesión con ellos.
- ¿Falta algo? La lista **Por leer** del resumen te dice qué falta y cómo añadirlo. Desaparece cuando no queda nada.

## El resumen

Escribe `/fledger`. Es una sola página larga. Desplázate hacia abajo para verla entera.

- **Cuenta (arriba a la izquierda):** aparece cuando se ha leído más de una cuenta en este PC. Elige **Todas las cuentas** para sumarlas todas, o una cuenta por su nombre. La página recuerda tu elección. Empieza en la cuenta con la que has iniciado sesión. Otra cuenta muestra lo que tenía la última vez que jugaste con ella. En el modo sigilo, las cuentas que ocultas no salen en la lista ni en los totales.
- **Buscar (arriba a la derecha):** escribe parte del nombre de un objeto o set. La página muestra cada coincidencia, cuántos tienes y dónde, en todos los personajes y cuentas. Vacía la casilla para volver. En el chat, `/fledger find dreugh wax` hace lo mismo.
- **Fichas:** total de objetos, objetos distintos, montones, oro, lo que valen vendidos en una tienda (valor en tienda) y personajes leídos. Los números pequeños muestran el cambio desde ayer.
- **Monedas:** cada tipo de dinero de tus personajes y del banco, con el total y cuánto ha cambiado hoy y en los últimos 7 días. El dinero compartido por toda la cuenta cuenta como banco.
- **Oro a lo largo del tiempo:** una barra por cada día guardado, hasta 120 días.
- **Dónde está:** objetos, montones y valor de cada lugar: personajes, compañeros, banco, arcón de artesanía, almacén de casa, Cámara de mobiliario y muebles colocados.
- **Espacio libre:** huecos usados y libres en el banco, cada cofre y la Cámara de mobiliario. Casi lleno se ve en ámbar, lleno en rosa. Los huecos libres en la bolsa de cada personaje están en la lista Personajes.
- **Por tipo de objeto** y **Por calidad:** cuántos tienes de cada uno.
- **Los que más tienes:** tus 25 objetos principales, y dónde los guardas.
- **Montones repartidos:** el mismo objeto guardado en más de un lugar, y cuántos hay en cada uno. Útil para ordenar.
- **Equipo por set:** tus sets por número de piezas, y quién los tiene.
- **Personajes:** lo que lleva y viste cada uno, su oro y cuándo se leyó por última vez. Los personajes aún sin leer también aparecen.

Los números verdes subieron. Los números en rosa bajaron. El oro se ve en dorado con el icono de la moneda.

**Sobre las columnas de cambio:** el addon guarda tus totales una vez al día (cuando cierras sesión, recargas, cambias de zona o abres el resumen). Así que los números de cambio empiezan en tu segundo día. Si no hay ningún total guardado de exactamente ayer o de hace 7 días, el encabezado muestra la fecha con la que compara. Los totales guardados se conservan 120 días.

## Descripciones emergentes de objetos

Activa **Mostrar lo que tengo en las descripciones emergentes** (ajustes de Inventory Toolset > Descripciones emergentes, o en la guía Empieza aquí). Luego deja el ratón sobre cualquier objeto. Verás una línea como «Tienes 412: Banco 200, Arcón de artesanía 212». Cuenta todos los personajes y cuentas que el addon ha leído.

Activa también **Una línea por lugar**, y cada lugar tiene su propia línea con un pequeño icono (bolsa, equipado, banco, arcón de artesanía, casa) y su cuenta. Hasta 10 lugares.

## La ventana de inventario

Una lista de cada objeto que tienes en todas las cuentas, con filtros. Puede ir junto a la bolsa, el banco, el banco del gremio y el almacén de casa. Cada una empieza apagada: actívalas en ajustes de Inventory Toolset > Ventana de inventario. O ábrela por separado con `/fledger window` o una tecla.

Cómo usarla:

1. Elige una **Cuenta** y un **Lugar** arriba (bolsa, equipado, compañero, banco, arcón de artesanía, almacén, Cámara de mobiliario, colocado).
2. Haz clic en un **botón de tipo**, como las pestañas de la bolsa del juego. Un clic elige un tipo. Ctrl+clic añade o quita uno.
3. Acota con **Ranura**, **Peso**, **Calidad** y **Rasgo**. Cada lista admite varias elecciones. Las elecciones de una lista significan «cualquiera de estas». Las listas juntas significan «todas estas». Así, Cabeza + Hombros, Pesada, Legendario muestra solo cascos y hombreras pesados dorados.
4. Escribe en **Buscar** para buscar por nombre, o solo por nombre de set.
5. La línea **Mostrando:** dice qué está filtrado. **Limpiar** lo devuelve todo.

Más:

- Deja el ratón sobre una fila para ver el objeto. Haz doble clic para enlazarlo en el chat. Clic derecho para enlazarlo, mostrar solo ese objeto o mostrar su set entero.
- Deja el ratón sobre la moneda, o haz clic en ella, para ver cada tipo de dinero en todas las cuentas y el oro por cuenta. Marca cuentas en el filtro de cuentas para contar solo esas. Déjalo sobre la bolsa para ver el espacio de bolsa y banco.
- Arrastra el título para mover la ventana. Arrastra un borde o una esquina para cambiar su tamaño. Junto a la bolsa y por separado, cada una recuerda su propio sitio. **Restablecer posición y tamaño** en los ajustes la devuelve a su sitio.

**Bancos del gremio (opcional):** activa ajustes de Inventory Toolset > Ventana de inventario > **Leer bancos del gremio**. Luego abre una vez el banco de cada gremio. Los bancos del gremio aparecen en la lista Lugar. Se mantienen aparte de lo que tienes: las descripciones emergentes de objetos listan cada banco del gremio en su propia línea, y el resumen, Buscar y el archivo de Excel los dejan fuera.

## Valor de mercado (opcional)

Lo que valdrían tus objetos vendidos a otros jugadores. Actívalo en ajustes de Inventory Toolset > Valor de mercado, y elige de dónde salen los precios en **Precios de**. Solo se listan los addons de precios que tienes activados.

- **Resumen:** una ficha Valor de mercado junto a Valor en tienda, y una columna Valor de mercado en Dónde está, Por tipo de objeto y Por calidad. La fila del arcón de artesanía te dice cuánto valen tus materiales de artesanía.
- **Ventana de inventario:** una columna Valor por la que puedes ordenar, y el valor total de lo que muestran los filtros. Un segundo interruptor en la misma casilla oculta la columna.
- **Qué precio:** la media de ventas de Tamriel Trade Centre, o su precio sugerido para objetos sin ventas recientes. Master Merchant y Arkadius' Trade Tools dan su precio medio de venta.
- **Qué cuenta:** solo los objetos que no están ligados ni son robados. Los objetos de bancos del gremio nunca cuentan.
- **Sin precio:** los objetos sin precio dicen «sin precio» y quedan fuera de los totales. El resumen y la ventana dicen cuántos son.
- **Precios viejos:** cuando los precios de Tamriel Trade Centre tienen más de 2 días, el resumen y la ventana te lo dicen. Ejecuta el TTC Client para actualizarlos.
- **Ligero para tu juego:** los precios solo se consultan mientras el resumen o la ventana están abiertos, de pocos en pocos, nunca en combate, en una estación de artesanía ni justo después de que se muevan objetos.

## Llevarlo a Excel

**La forma rápida (en el juego):**

1. Haz clic en **Exportar / Copiar** en el resumen, o escribe `/fledger copy`. Se abre la ventana de copia.
2. Usa **Lista** para limitarla a esta cuenta, un personaje o un tipo de lugar, y **Tipo** para un tipo de objeto, si quieres.
3. Haz clic en **Seleccionar todo**, pulsa Ctrl+C y pega en Excel.

Las listas grandes se dividen en páginas. Pega cada página debajo de la anterior. La ventana de copia deja fuera la columna Item Link para que las páginas sean pequeñas. Las columnas se separan con tabuladores (en pantalla se ven como marcas |). En los ajustes puedes elegir comas en su lugar.

**El archivo completo (Windows):**

1. En el juego, haz clic en **Preparar el archivo de Excel** en el resumen o en los ajustes, o escribe `/fledger export`. Prepara la lista y pregunta antes de recargar la interfaz, porque el juego solo guarda cuando recarga o cuando cierras sesión.
2. Descarga una vez [Fury's Tools](https://toolset.furyous.me/windows-tools/), un solo programa gratuito de Windows para todos los addons de Fury: haz clic en **Descargar Fury's Tools** en los ajustes, o escribe `/fledger tools`. El juego pregunta antes de abrir tu navegador. Ábrelo y activa **Inventory Toolset**. Es una descarga aparte porque los zip de addons de ESOUI solo pueden contener archivos del addon.
3. Haz clic en **Export to Excel** en Inventory Toolset. Escribe `ESO Inventory <date time>.csv` en tu Escritorio y lo abre.

Haz el paso 1 cada vez que quieras un archivo nuevo. La lista solo se queda un día en el archivo guardado, así que el archivo sigue siendo pequeño.

Para este archivo, Fury's Tools solo lee el archivo guardado del propio addon y escribe un archivo CSV en tu Escritorio. No toca los archivos del juego. [Su código fuente](https://github.com/AlbertHoffpauir/FurysAddonTestBench/tree/main/FurysTools) está en GitHub.

**Columnas:** Account, Character, Location, Container, Item, Qty, Quality, Item Type, Sub Type, Equip Slot, Armor/Weapon, Trait, Set, Style, Level, CP, Bound, Stolen, Crafted, Vendor Value (each), Vendor Value (total), Item ID, Scanned, Item Link.

## Ajustes

Ábrelos con el engranaje del resumen o de la ventana de copia, o en Ajustes > Addons > Fury's Inventory Toolset, o con `/fledger settings`. Cada función tiene su propia casilla. Haz clic en una casilla para abrirla.

- **Ventana de copia:** tabulador o coma entre columnas, y un botón para abrirla.
- **Descripciones emergentes:** la línea «Tienes», y una línea por lugar.
- **Ventana de inventario:** junto a la bolsa, el banco, el banco del gremio y el almacén de casa, leer bancos del gremio, abrirla, y restablecer su posición y tamaño.
- **Valor de mercado:** activarlo, elegir de dónde salen los precios, y la columna Valor.
- **Lectura:** volver a leer ahora mismo este personaje y tu almacenamiento.
- **Herramientas de Windows:** preparar el archivo de Excel y obtener las herramientas.
- **Mensajes del chat:** cuántas líneas de chat muestran los addons de Fury: Todo, Solo lo importante o Nada.
- **Tema:** el tema de Fury (azul marino y violeta) o el tema de ESO (el aspecto del juego). Vale para todos los addons de Fury a la vez y se ve tras recargar.
- **Fichas del Command Center:** solo con Fury's Command Center instalado. Con cuántos espacios libres se considera poco espacio, y qué materiales mantener en reserva.

## Comandos

Los nombres antiguos (`/ledger`, `/ledgersettings`) siguen funcionando.

- `/fledger`, `/finv` abre el resumen
- `/fledger start` la guía Empieza aquí
- `/fledger guide` cómo funciona el addon, en una página
- `/fledger window` la ventana de inventario (también `/fledger inv`)
- `/fledger find <words>` dónde está un objeto o set, en todos los personajes y cuentas
- `/fledger copy` la ventana de copia
- `/fledger export` prepara el archivo de Excel completo (pregunta antes de recargar)
- `/fledger scan` lee ahora mismo todo lo que se puede leer
- `/fledger chars` los personajes leídos hasta ahora, y los que aún faltan
- `/fledger forget <name>` quita un personaje borrado
- `/fledger sep tab` o `comma` qué va entre columnas en la ventana de copia
- `/fledger settings` la página de ajustes
- `/fledger tools` la página de descarga de Fury's Tools

## Preguntas

**Falta un objeto.** Mira **Por leer** en el resumen. El addon solo puede listar los lugares que ha visto. Inicia sesión con ese personaje, o abre ese cofre una vez.

**Borré un personaje, pero sigue en la lista.** Escribe `/fledger forget` y su nombre.

**¿Aparecen mis otras cuentas?** Sí. Cada cuenta que juega en este PC guarda en el mismo archivo. Cada una aparece después de iniciar sesión una vez con el addon activado. NA y EU se mantienen aparte.

**¿Juegas con dos ventanas del juego a la vez?** Cada ventana escribe su propia copia del archivo guardado cuando cierra sesión o recarga, así que gana la que guarda la última. Deja que una ventana cierre sesión antes de que la otra inicie sesión.

**¿Funciona en mi idioma?** Sí. Los nombres, calidades y tipos de los objetos vienen del juego en tu idioma. Los encabezados de las columnas están en inglés.

## Opcional: Fury's Command Center

Con [Fury's Command Center](https://www.esoui.com/downloads/info5131.html) instalado, este addon añade fichas a la barra del Command Center y una tarjeta a su ventana: poco espacio en bolsa o banco, materiales que se agotan, oro en todos los personajes y ventas de la tienda del gremio que acaban pronto. Ajústalas en ajustes de Inventory Toolset > Fichas del Command Center: cuántos huecos libres cuentan como poco espacio, y qué materiales mantener con existencias.

## Datos guardados

`SavedVariables\FurysInventoryLedger.lua`. Un solo archivo para todo tu PC, separado por cuenta y megaservidor. Nada sale de tu PC.

## Más de Fury

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html): haz que tus otras cuentas de este PC coincidan con la principal: ajustes, teclas, ajustes de addons y builds.
- [Fury's Addon Test Bench](https://www.esoui.com/downloads/info5329-FurysAddonTestBench.html) (alfa): para autores de addons y curiosos: qué addon lanza errores y cuál cuesta tiempo.
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html): más builds que huecos tiene la armería: variaciones ilimitadas de habilidades, barras, atributos, equipo y puntos de campeón, cargadas con una lista de comprobación paso a paso.
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html): todos tus personajes en un solo tablero: líneas de habilidades, artesanía, investigación, encargos diarios, monedero y equipo.
- [Fury's Command Center](https://www.esoui.com/downloads/info5131.html): una pequeña tira de contadores en vivo de todos tus addons de Fury (solicitudes, alertas de banco, encargos, espacio en la bolsa y más), y una ventana con una tarjeta para cada uno.
- [Fury's DPS Toolset](https://www.esoui.com/downloads/info5271-FurysDPSToolset.html) (beta): para DPS: una barra de rotación que muestra tu siguiente habilidad, una repetición de tu rotación después de cada combate, y dos hojas que dicen qué corregir primero.
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html): la caja de herramientas de un oficial: alertas de banco, informes de miembros e inactividad, totales semanales del comerciante, sorteos, inscripciones a eventos y reclutamiento.
- [Fury's Healer Toolset](https://www.esoui.com/downloads/info5265.html) (beta): para sanadores: las ventajas del grupo de un vistazo, alertas de lo que el grupo necesita, y un desglose de cada combate y cada muerte.
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html): un addon lleno de pequeñas ayudas: tareas hechas por ti, alertas a tiempo, menos ventanas de confirmación, barras y ventanas propias, y un chat con memoria.
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html): para tanques: un aviso cuando tu objetivo no está provocado, una lista de provocaciones con temporizadores, un medidor, tu mitigación frente a los límites, y un desglose completo de cada combate que guardes.

Todos gratis en ESOUI y en Minion.

<!-- md-only -->
## Descargas

- El addon: [ESOUI](https://www.esoui.com/downloads/info5099.html) o Minion.
- La exportación a Excel: [Fury's Tools](https://toolset.furyous.me/windows-tools/), un programa gratuito para Windows para todos los addons de Fury.

## Licencia

Licencia: libre de usar y compartir con fines no comerciales bajo la [PolyForm Noncommercial License 1.0.0](LICENSE). Venderlo, o cualquier otro uso comercial, requiere una licencia aparte mía: abre una issue aquí en GitHub o envíame un mensaje privado en ESOUI.

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
