# Lector de KDMs — Cines Babel

Herramienta de un solo archivo (`index.html`) para revisar KDMs sin necesitar el resumen de la distribuidora, y para saber si un DCP está encriptado antes de ingestarlo.

## Qué hace
### DCPs
- Acepta la carpeta de un DCP, varias, el disco entero o la CPL suelta. Solo lee los `.xml`; los archivos `.mxf` (imagen y sonido) se ignoran, así que va al instante aunque el DCP pese cientos de GB.
- Cada DCP sale en una ficha con el veredicto bien visible: **Encriptado · necesita KDM** o **Libre · no necesita KDM**, cuántas claves lleva y qué pistas están encriptadas (imagen, sonido, subtítulos). Se sabe leyendo la CPL: cada pista encriptada lleva un `<KeyId>`.
- Datos de la ficha: tipo (largo, tráiler, corto…), duración, resolución y formato (2K/4K, Flat/Scope, 3D), fps, sonido (5.1/7.1, Atmos), subtítulos, bobinas, SMPTE o Interop, carpeta y estudio.
- Si además se cargan KDMs, la ficha del DCP muestra las que corresponden a esa versión exacta y su estado.
- Los discos de DCP suelen venir formateados en ext2/ext3 (Linux): para verlos desde Mac o Windows hace falta un programa que monte ese formato.

### KDMs
- Lee los `.zip` (incluidos ZIP dentro de ZIP) o `.xml` de KDM. Se pueden cargar a la vez varios archivos de películas distintas, o una carpeta entera con subcarpetas, arrastrándolos o seleccionándolos.
- Muestra arriba un listado con una línea por película: número de KDMs y de versiones, salas, primera y última fecha, y avisos (caducadas, no cubren el periodo, no coinciden con la CPL…). Al pulsar una película se ve solo esa.
- Agrupa las KDMs por versión de la película (título CPL) y muestra para cada servidor:
  - desde cuándo y hasta cuándo es válida, en hora local;
  - el estado: válida, caduca pronto (< 48 h), aún no válida o caducada.
- **Comprobar periodo**: indicas el primer y el último día de proyección y te dice qué KDMs no lo cubren.
- Si el ZIP trae la CPL, comprueba que la KDM corresponde a esa CPL y que incluye todas sus claves.
- **Salas de los servidores** (opcional): asocias cada servidor a su sala (Sala 1–5) una sola vez. Se guarda en Supabase (tabla `kdm_servidores`, en el proyecto de la Lista de Ingestas del Babel), así que todos los ordenadores ven las mismas; qué servidor está en cada sala no aparece en el código. Cada navegador guarda una copia para funcionar sin conexión. La tabla se crea una vez con `supabase-kdm-servidores.sql`.
- **Envío a la Lista de Ingestas (Babel y Mostra)**: el panel de envío tiene dos pestañas, **Babel** (la Lista de Ingestas normal, tabla `peliculas`, desde la v1.23 de la lista) y **Mostra** (tabla `mostra_peliculas`), cada una con su conexión, su emparejado de películas y su opción de envío automático. Con los DCPs marca la encriptación de cada película (LIBRE o KDMs). Con las KDMs, además, rellena la KDM de cada película (salas S1–S5, válida desde y hasta) y la marca como *KDMs*. Solo modifica los campos `kdm` y `enc`; el resto de la película no se toca. Las películas se emparejan por el nombre de archivo (si la CPL está en el campo Archivo de la película) o por el título; si no las encuentra, se eligen a mano y la elección se recuerda. En el Babel, si el título está repetido (por ejemplo, un reestreno), se elige la película añadida más recientemente. En la Mostra, si la película tiene un archivo marcado «a proyectar», solo cuentan las KDMs de esa versión. Las salas que ya estaban marcadas se mantienen. Se envía aunque no se sepa la sala de ningún servidor: siempre van las fechas; se marcan las salas conocidas; si hay KDMs para los 5 servidores se marcan todas; y los servidores sin sala se apuntan en la nota de la película para marcarlos a mano en la lista. Hay una opción para enviar automáticamente al cargar las KDMs (se activa por separado en cada pestaña).
- **Etiqueta para el pen**: con las KDMs cargadas (por ejemplo, todo el pen), genera una etiqueta imprimible de 1/4 de A4 horizontal (148,5 × 105 mm, una por hoja, en la esquina superior izquierda de un A4) con el nombre de cada película, los números 1–5 para rodear con boli las salas en que se han ingestado, y la fecha y hora en que se imprimió. El nombre se toma de la Lista de Ingestas (Babel o Mostra) si la película está allí; si no, del título de la CPL. Se puede corregir o quitar cada película antes de imprimir. Caben 7 películas por etiqueta; si hay más, sale una etiqueta por hoja.
- Botones para copiar un resumen en texto y para exportar CSV (separado por `;`, se abre en Excel).
- Modo claro/oscuro.

Los archivos se procesan en el navegador y no se suben a ningún sitio; a Supabase solo se envían las fechas y las salas. No tiene dependencias externas.

Credenciales de Supabase: si el lector está en el mismo dominio que la Lista de Ingestas (`pabloogooitia.github.io`), cada pestaña usa las que ya estén guardadas en ese navegador: la de Babel, las de la Lista de Ingestas; la de Mostra, las de la Mostra (o las de la lista normal si no hay). Si no hay ninguna, se introducen con el botón **Conectar**.

## Changelog
- **v1.7** (11/12/2026): etiqueta imprimible para el pen (1/4 de A4 horizontal) con las películas, los números de sala 1–5 y la fecha de impresión.
- **v1.6** (11/12/2026): las salas de los servidores se guardan en Supabase (tabla `kdm_servidores`) y se comparten entre ordenadores, en vez de solo en cada navegador.
- **v1.5** (03/12/2026): envío también a la Lista de Ingestas del Babel (tabla `peliculas`). Pestañas Babel / Mostra en el panel de envío, con conexión y envío automático propios.
- **v1.4** (31/10/2026): lectura de DCPs (encriptado o libre, datos técnicos y KDMs que lo cubren) y envío de la encriptación a la Mostra.
- **v1.3** (31/10/2026): se puede enviar a la Mostra aunque falte la sala de algún servidor.
- **v1.2** (31/10/2026): envío de las KDMs a la Lista de Ingestas de la Mostra (Supabase). La sala de cada servidor se elige en un desplegable (Sala 1–5).
- **v1.1** (31/10/2026): listado resumen por película (pulsar para filtrar), carga de carpetas enteras, plegar/desplegar cada versión.
- **v1.0** (31/10/2026): primera versión.
