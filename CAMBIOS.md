# Historial de cambios de WebPEC

Numeración **X.YY**:
- cambios pequeños suben las centésimas (2.00 → 2.01);
- si una versión trae muchos cambios, se salta a la décima siguiente (2.07 → 2.10);
- los cambios realmente grandes cambian la unidad (2.xx → 3.00).

La versión en uso está en el fichero `VERSION` y se ve junto al nombre de la aplicación.
Cada versión queda guardada en git con su etiqueta (`git tag` las muestra).

## 3.52 — 2026-12-30

- **Firmas que faltaban en los documentos:** en los avisos del 7,5 % vuelve a salir el «Fdo.:» con el nombre de
  Jefatura de Estudios, y en las confirmaciones del 15 %, la línea «Fdo.: ____» del «Recibí». Se perdían desde que se
  corrigieron las erratas de las plantillas (27/10/2026). Los documentos ya generados no cambian: si hace falta que
  alguno lleve la firma, se puede añadir a mano, o anular el aviso y reprocesar el último informe del módulo.
- **Ayuda:** al pulsar «Ayuda» (o el botón de apagado), la pestaña de WebPEC ya no se queda en blanco: sigue en la
  sección en la que estaba.

## 3.51 — 2026-12-07

- **Sin carpetas fuera de WebPEC:** el PDF y el texto de los correos que se preparan para Thunderbird ya no se dejan en
  `WebPEC_correo` de la carpeta personal, sino en `TMP/` dentro de la carpeta de WebPEC. Con el Thunderbird instalado
  como snap (Ubuntu), que no puede leer otros discos, van a su propia carpeta, `~/snap/thunderbird/common/WebPEC_correo`.
  Al arrancar se borra la `~/WebPEC_correo` antigua (solo tenía copias de correos ya preparados).
- **Se guardan los ficheros de correos importados:** al importar los correos del alumnado (p. ej. el CSV de
  participantes del aula virtual), el fichero se guarda tal cual en `DATOS/CORREOS_AULA_VIRTUAL/`, sin pisar otro
  distinto con el mismo nombre. Se ven y se descargan en Informes → «Correos del alumnado importados». Los que ya
  hubiera en esa carpeta también aparecen.

## 3.50 — 2026-11-19

- **Reprocesar** el último informe de un módulo (Informes → Informes ya procesados, y en la simulación de Avisos):
  lo vuelve a pasar con los datos de ahora y genera al momento los avisos que falten, con la fecha del informe, sin
  esperar a un informe nuevo de Raíces. Sirve tras anular un aviso por un error de datos o tras cambiar el criterio de
  faltas. Lo ya emitido no se repite. Solo el último de cada módulo (los informes de Raíces son acumulados). Antes de
  generar, muestra la lista de lo que falta con casillas; lo que ya se había anulado (quizá a propósito) sale sin
  marcar y con el motivo de la anulación.
- **Dos informes del mismo día** (p. ej. mañana y tarde): antes el segundo se quedaba como «Ya procesado» y no se
  procesaba nunca. Ahora, si trae más faltas, sale como «Más reciente del mismo día», se procesa (solo salen los
  avisos nuevos) y sustituye al anterior, que se borra. Si es igual o más antiguo, sigue como «Ya procesado».
- **Cambiar el criterio y aplicarlo ya:** al pasar un módulo a «FI + FJ» (o a «Solo FI») desde la simulación, el
  botón «Cambiar y reprocesar ya» genera en ese momento los avisos del criterio nuevo. La simulación indica también
  lo que falta por generar con el criterio actual (botón «Reprocesar») y marca como «con el siguiente informe» las
  pérdidas del 15 % que no pueden salir al reprocesar (aviso dado en ese mismo informe).
- **Avisos más compactos:** la tabla cabe sin desplazamiento horizontal. Las acciones de cada fila son iconos (ver,
  descargar, correo, entregado) con su texto al pasar el ratón; el módulo aparece por sus siglas (nombre completo al
  pasar el ratón) y el nombre del alumno/a se recorta si no cabe. En ventanas estrechas se ocultan las columnas del
  profesor/a y de la fecha.
- **Instrucciones rápidas** de una página dentro del programa (`INSTRUCCIONES.html` y `INSTRUCCIONES.pdf`), con
  enlace desde el manual (pestaña Ayuda) y en `/instrucciones`.
- Se quita `LEEME.txt`, que repetía el manual (se borra solo al actualizar); el manual recoge lo que solo estaba allí.

## 3.40 — 2026-11-12

- **Faltas justificadas (FJ).** WebPEC lee ahora también la columna FJ de los informes de Raíces. Cada módulo tiene su
  **criterio de faltas**: «FI + FJ» (injustificadas y justificadas, como pide la normativa) o «Solo FI»
  (injustificadas, como hasta ahora). Se elige al dar de alta el módulo («FI + FJ» viene marcado) y se cambia en
  Módulos (columna «Faltas»); antes de guardar el cambio, WebPEC dice cuántos avisos nuevos saldrían con el último
  informe. Los módulos que ya existían siguen con «Solo FI» hasta que su profesor/a decida.
- **Simular con el otro criterio** (pestaña Avisos): para cada módulo, cómo quedarían los porcentajes y qué avisos
  saldrían con el otro criterio, con el último informe procesado; no genera ni guarda nada. Desde ahí se puede
  cambiar el criterio del módulo.
- Avisos, Alumnado, Registro, resumen de procesado, informe para la evaluación (pantalla y Excel) y correos muestran
  las FJ (entre paréntesis, las que no cuentan en ese módulo) y calculan el % con el criterio del módulo. Cada aviso
  guarda sus FI, FJ y el criterio con el que se generó. La pérdida del 15 % sigue exigiendo más faltas que en el aviso,
  contadas con el mismo criterio; en avisos de antes de la 3.40 (sin FJ guardadas) se comparan solo las FI.
- **Aviso de versión nueva.** Al abrir, WebPEC comprueba en GitHub (<https://github.com/jj99211/WebPEC>) si hay una
  versión más moderna, sin enviar ningún dato, y lo avisa arriba con un enlace a las novedades. Se puede desactivar o
  comprobar en el momento en Configuración. Sin Internet, no avisa.
- **Actualizar ahora**: descarga la versión nueva, la comprueba, se apaga, la instala en la misma carpeta (sin tocar
  los datos, con copia del programa anterior en `DATOS/COPIAS_SEGURIDAD/programa_vX.YY_…`; se guardan las tres
  últimas) y vuelve a abrirse en la misma pestaña. Si algo falla, sigue la versión que había. Instalador:
  `webpec.py --instalar --destino CARPETA` actualiza sin preguntas (lo usa «Actualizar ahora»).
- El instalador solo reescribe los ficheros que cambian, a través de un temporal, y también guarda copia del
  programa anterior al actualizar a mano.
- Aviso de **uso interno del IES Rosa Chacel** en el pie, el manual, `LEEME.txt` y la portada del repositorio.
- Formato de datos 7 (se migra solo al arrancar, con copia previa): columna «Faltas que cuentan» en
  `PEC_MODULOS.xlsx` y columnas `faltas_justificadas` y `criterio` en el registro.

## 3.30 — 2026-10-30

- **Informe para la evaluación** (pestaña Alumnado): listado por grupo (o de todos, uno por página) para la sesión de
  evaluación. Tabla alumnado × módulos con las faltas injustificadas, el porcentaje y la situación de cada casilla
  (aviso, pérdida, «≥ 7,5 % sin aviso», baja) en colores, avisos y pérdidas de cada alumno/a, resumen del grupo,
  datos de los módulos y alumnado dado de baja. Se abre listo para imprimir o guardar en PDF (A4 horizontal) o se
  descarga en Excel (una hoja por grupo). Queda anotado en la Actividad.

## 3.22 — 2026-10-28

- El pie con el contacto y la licencia tiene fondo propio y una línea encima: los listados ya no se mezclan con su
  texto al desplazarse. Las dos líneas del pie están algo más separadas.
- Pantalla de cierre: la atribución y la licencia CC van en líneas separadas y con más espacio.
- La barra de selección de Avisos sube un poco para no tocar el pie.

## 3.21 — 2026-10-28

- **Bajas por módulo**: al dar de baja se eligen los módulos (el de la fila viene marcado) o «Todos sus módulos del
  grupo» (baja en el centro, también para módulos de informes futuros). Antes la baja quitaba al alumno/a de todos
  sus módulos. «Alumnado dado de baja» muestra el módulo de cada baja y se recupera módulo a módulo.
- Las bajas de la 3.20 se conservan como bajas en todos los módulos de su grupo (formato de datos 6: pasan a
  `bajas_alumnado.csv`; se migra solo al arrancar, con copia previa).
- Alumnado: la tabla ya no se corta por la derecha («Editar» y «Baja» van uno encima del otro).

## 3.20 — 2026-10-28

- **Dar de baja a un alumno/a** (pestaña Alumnado, enlace «Baja»): para quien ha dejado el centro pero sigue en los
  informes de Raíces. Desaparece de la lista y no vuelve a recibir avisos en ningún módulo de su grupo. Sus avisos ya
  generados y el registro se conservan (si tiene avisos en Pendientes, WebPEC lo indica para anularlos). Las bajas
  se ven al final de la pestaña, en «Alumnado dado de baja», donde se pueden **recuperar** si fueron un error.
- **Editar un alumno/a** (enlace «Editar»): corregir a mano su nombre o su correo. El nombre corregido se usa en los
  listados, en los correos y en los avisos nuevos; los informes de Raíces se siguen reconociendo por el original.
- Formato de datos 5: `correos_alumnado.csv` pasa a `alumnado.csv` (se migra solo al arrancar, con copia previa).

## 3.12 — 2026-10-28

- Avisos: la barra de selección (Imprimir, Descargar ZIP, Enviar por correo, Entregados, Anular…) se ve en una sola
  línea cuando cabe; antes se partía en tres y los botones se montaban unos sobre otros.

## 3.11 — 2026-10-28

- **Enviar por correo** (botón en cada aviso y en la barra de selección): Thunderbird abre un correo por aviso con
  la dirección del alumno/a (si se importó), el asunto, un texto explicativo y el PDF adjunto, listo para revisar y
  enviar. Sin Thunderbird (o eligiéndolo en Configuración), se descarga un borrador `.eml` por aviso. Los adjuntos se
  copian a `~/WebPEC_correo` (Thunderbird instalado como snap no puede leer otros discos); se limpia sola.
- **Profesor/a con el nombre escrito de otra forma**: si el nombre de un informe se parece al de alguien de la lista
  (p. ej. dado de alta a mano sin el segundo nombre), al procesar se pregunta si es la misma persona; al confirmarlo
  se guarda con el nombre de Raíces y conserva su firma.
- La pestaña Avisos muestra el correo de cada alumno/a.

## 3.10 — 2026-10-28

- **El instalador instala y actualiza solo.** Pregunta dónde instalar: si ya hay un WebPEC en el ordenador (lo
  reconoce por el icono del escritorio), ofrece **actualizarlo** conservando sus datos; si no, propone
  `Documentos/WebPEC`; también se puede dejar donde está o escribir otra carpeta. Copia el programa (nunca los
  datos), quita los ficheros que ya no se usan, pide cerrar WebPEC si está abierto, rehace el icono y arranca.
  Ya no hace falta copiar carpetas a mano: basta con descomprimir el ZIP y hacer doble clic en el instalador.
- **¿Quién eres?** Al abrir WebPEC se elige el propio nombre (bajo el título se ve y se cambia). Quien aún no tiene
  informes procesados elige «Soy nuevo/a» y escribe nombre y apellidos como en Raíces: así su primer informe ya lo
  reconoce. También desde Módulos → **Añadir profesor/a…** (y **Borrar** en cada fila).
- **Quién hace cada acción**: el registro anota quién genera, entrega (y cuándo) y anula cada aviso, y la nueva
  sección **Actividad** (en Registro) lista todas las acciones con fecha y persona (`DATOS/actividad.csv`).
- Nueva pestaña **Alumnado**: situación de cada alumno/a en cada módulo según el último informe procesado (faltas,
  porcentaje, umbrales, aviso o pérdida, y quién supera el 7,5 % sin aviso vigente), con filtros.
- **Importar correos del alumnado** desde un CSV o Excel (columnas reconocidas solas). Solo como dato: WebPEC no
  envía nada.
- **Exportar e importar todos los datos** en un ZIP (Configuración), con copia previa al importar. Sirve como copia
  de seguridad o para llevar los datos a otro ordenador; admite datos de versiones anteriores.
- Pestaña **Ayuda**: el manual de usuario en el navegador, con botón para imprimirlo o guardarlo en PDF. El paquete
  incluye `MANUAL_USUARIO.pdf`.
- Formato de datos 4 (se migra solo al arrancar, con copia previa).

## 3.00 — 2026-10-28

- **Datos separados del programa**, en la carpeta `DATOS/`. Actualizar WebPEC es descomprimir la versión nueva
  encima: los datos no se tocan.
- **Migración automática de datos.** Al arrancar, si los datos son de una versión anterior (también los de la 2.x,
  sueltos en la carpeta del programa), WebPEC guarda antes un ZIP con todos ellos en
  `DATOS/COPIAS_SEGURIDAD/`, los pone al día y muestra un aviso con lo que ha hecho (queda anotado en
  `DATOS/migraciones.log`). Si algo falla a medias (p. ej. un fichero abierto en Excel), basta con cerrarlo y volver a
  arrancar.
- **Anular avisos**, en lugar de borrarlos. Desde Avisos (botón «Anular…») o desde el Registro (enlace «Anular»),
  con motivo obligatorio: el aviso queda tachado en el registro con fecha y motivo, su documento pasa a la nueva
  bandeja **Anulados** y el siguiente informe puede volver a generarlo. Una pérdida del 15 % hay que anularla antes
  que su aviso del 7,5 % (o las dos a la vez). Sirve también para los avisos cuyo documento se borró en la 2.x.
- Desaparece el «Borrar» de avisos sueltos (y de la pregunta tras imprimir). «Borrar avisos…» se mantiene para
  limpiar documentos al terminar el curso.
- **Instalador**: `Instalar_WebPEC.bat` (Windows) e `Instalar_WebPEC.sh` (Linux) comprueban Python, crean el icono
  del escritorio (y del menú en Linux), preparan los datos y arrancan. Sustituyen a `Crear_acceso_directo.*`.
- **Licencia Creative Commons BY-NC-SA 4.0** (Departamento de Informática del IES Rosa Chacel): en el pie de la
  pantalla principal, en la pantalla de cierre y en `LICENCIA.txt`.
- Manual de usuario (`MANUAL_USUARIO.md`) y `LEEME.txt` al día.
- Linux: si falta Python 3 o WebPEC no puede arrancar, la terminal espera para que se pueda leer el mensaje.

## 2.04 — 2026-10-26

- Avisos: confirmación de entrega. Antes de pasar avisos a **Entregados**, WebPEC recuerda que la entrega la hace
  el profesor en persona o por correo electrónico y pide marcar «Confirmo que se han entregado» (el botón no se
  activa hasta marcarla). Vale para la barra de selección, para la pregunta tras imprimir/descargar y para el
  nuevo enlace «Entregado» de cada fila.
- Texto de ayuda sobre la tabla de pendientes explicando las casillas de selección.

## 2.03 — 2026-10-26

- Corregido: en el ZIP de instalación, `WebPEC.sh`, `Crear_acceso_directo.sh` y `webpec.py` no
  tenían permiso de ejecución, y en Linux el doble clic no los arrancaba.

## 2.02 — 2026-10-26

- Icono en el escritorio con un doble clic: `Crear_acceso_directo.bat` (Windows) y
  `Crear_acceso_directo.sh` (Linux), o `webpec.py --crear-acceso-directo`.
  - Windows: acceso directo «WebPEC» con el escudo; la ventana del servidor arranca minimizada.
  - Linux: icono en el escritorio y en el menú de aplicaciones.
- Escudo en formato `.ico` (`web/escudo.ico`).

## 2.01 — 2026-10-26

- El escudo del IES Rosa Chacel sustituye al logo anterior (cabecera, icono de la pestaña
  y pantalla de cierre).

## 2.00 — 2026-10-26

- El procesado ya no empieza solo: la pantalla de Informes muestra los informes pendientes
  (con el nombre que recibirán) y todo se hace al pulsar **Procesar informes**: renombrado,
  petición de datos de módulos y profesores nuevos y generación de los avisos. Al guardar los
  datos que faltan, el procesado continúa solo.
- Botón **Borrar todos los informes procesados** en la pantalla de Informes.
- Botón **Borrar avisos…** en la pestaña Avisos: pendientes, entregados o todos.
- Botón **Vaciar registro** en la pestaña Registro.
- Botón **Borrar todos los módulos y profesores** en la pestaña Módulos, para empezar con
  una hoja limpia (por ejemplo, en otro departamento).
- Antes de vaciar el registro o la hoja de módulos se guarda una copia en `COPIAS_SEGURIDAD/`.
- Control de versiones: fichero `VERSION`, este historial y repositorio git.

## 1.00 — 2026-10-26

- Primera versión publicada: aplicación web local (Windows y Linux) para subir los informes
  de faltas de Raíces, registrar módulos y profesores, generar los avisos del 7,5 % y las
  pérdidas del 15 %, imprimirlos, descargarlos y marcarlos como entregados.
