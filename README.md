# Libreta de Clase

Página web para llevar la libreta del docente por día de clase: asistencia, actividades y notas de cada estudiante, con un resumen del grupo y descarga a Excel.

Es un solo archivo (`index.html`), sin servidor ni instalación.

## Qué hace

- **Varios grupos**, cada uno con su lista de estudiantes y sus columnas.
- **Clase del día:** elegís la fecha, creás la clase y marcás cada celda:
  - Presente: `P` presente · `A` ausente · `T` tarde · `J` falta justificada (`A2` / `J2`: faltó 2 horas de esa clase)
  - Actividad: `✓` hecho · `½` parcial · `✗` no hecho
  - Nota: de 1 a 10 (verde si es 5 o más, ámbar si es de 1 a 4)
  - Conducta: `MB` muy buena · `B` buena · `R` regular · `M` mala
  - Observación: texto libre
- **Tema con formato y dictado:** el tema de cada clase se escribe en un cuadro de varias líneas con negrita, cursiva, subrayado, listas y links. El botón 🎤 dicta por voz (Chrome y Edge; el audio lo procesa el servicio de voz del navegador). En Windows también funciona el dictado del sistema con **Windows + H**. En Google Sheets el tema va en una celda combinada a lo alto de la clase, con su formato y links.
- **Carga por voz de la clase:** el botón **🎤 Cargar por voz** (Chrome y Edge) escucha y marca solo. Se dice primero el nombre y después lo que hay que marcar, y se pueden decir varios seguidos: «Ana presente, Luis ausente dos horas, Mateo nota 8, Sofía conducta muy buena, María observación no trajo la computadora, el resto presente». Alcanza con el nombre o el apellido si no se repite en el grupo; si se repite («Sánchez»), la libreta avisa y pide nombre y apellido. Reconoce variantes de cómo transcribe el dictado («Thiago» por Tihago, «Naomi» por Nahomi). Las notas se pueden decir con palabras («siete y medio») y en las columnas del día («Luis escrito 6»). Lo mismo se puede escribir en el cuadro de al lado. Cada comando queda en un historial y se deshace con **↶ Deshacer** o diciendo «deshacer»; «terminar» apaga el micrófono. Dentro de claude.ai el micrófono no está disponible, pero el cuadro para escribir comandos funciona igual.
- **Atajos de teclado:** en una celda de asistencia, **P**, **A**, **T** o **J** marcan y pasan solos al estudiante siguiente. En actividad, **S**, **P** o **N**; en conducta, **1** a **4** (MB, B, R, M). **Supr** borra, las flechas ↑ ↓ cambian de estudiante y **Enter** baja en las notas y observaciones.
- **Ficha del estudiante:** al tocar un nombre (en la clase o en el resumen) se abre su historial: asistencia, fictas, notas, conducta y observaciones de todas las clases. Se cierra con **Esc**.
- **Clase anterior y siguiente:** las flechas ‹ › al lado de la fecha saltan entre las clases registradas.
- **Imprimir:** el resumen y la ficha tienen un botón **Imprimir** (también sirve para guardar como PDF). En la versión de claude.ai no está disponible.
- **Resumen del grupo:** % de asistencia (en rojo si es menos de 75 %), faltas, entregas, promedio, situación (**Aprobado** con 5 o más, **APE** de 1 a 4) y conducta (cantidad de MB/B/R/M y la última registrada).
- **Faltas por horas y fictas:** cada clase tiene su cantidad de horas (el grupo trae un valor por defecto, por ejemplo 2 o 3, y en cada día se puede cambiar). Un ausente en una clase de 3 horas cuenta 3 faltas. Si faltó solo una parte (se retiró antes o llegó a otra hora), al marcar `A` o `J` aparece un chip con las horas (`3h`): tocándolo baja a `2h`, `1h` y vuelve a `3h`; la celda queda como `A2` o `J2`. Fictas = `horas A + horas J/2 + tardes/2` (cada llegada tarde es media falta). Se ven al lado de cada nombre en la clase del día, en el resumen, en el Excel y en la hoja del grupo en Google Sheets. En *Estudiantes y columnas → Grupo* se configuran las horas por clase, y el porcentaje límite (por defecto 25 %), que se calcula sobre las horas dictadas (las clases registradas). Ámbar al llegar al 80 % del límite, rojo al pasarlo.
- **Calificaciones:** pestaña con tres vistas.
  - **Notas:** todas las evaluaciones del período (columna Nota con notas y columnas del día de tipo nota), editables en una sola tabla; **Nueva evaluación** agrega una columna del día a la clase elegida. Enter baja al estudiante siguiente.
  - **Por bimestre:** promedio ponderado de cada período de ANEP (Mar-Abr, May-Jun-Jul, Ago-Set, Oct-Nov; diciembre cuenta en Oct-Nov), con nivel de avance, y la nota final del año.
  - **Cierre:** de un bimestre o la nota final, con calificación entera, nivel de avance y juicio (automático o escrito; los de cada bimestre se guardan en `juiciosPer`). **Copiar el cierre … para ANEP** arma el paquete para «Cerrar promedios».
- **Bibliografía:** en cada grupo, la **documentación del curso** (programa, planificación, normativa, rúbricas, material…) y la **bibliografía** (libros, capítulos, artículos, sitios, videos, documentos oficiales, software), con enlace y una nota de para qué se usa. Cada referencia se arma en **APA 7** (sin autor va primero el título; sin año, «s.f.») y se copia con cursivas, de a una o toda la lista ordenada. Se puede traer lo cargado en otro grupo. Se guarda en el grupo (`biblio`), en la misma celda de Sheets, y avisa si el grupo se acerca a los 49.000 caracteres.
- **Excel:** descarga una planilla con tres hojas (Planilla, Resumen, Detalle).
- **Estudiantes:** se agregan de a uno, pegando una lista o importando la plantilla de Excel (lee la fila con `fecha | presente | actividad | nota | nombres…`).
- **Columnas de un solo día:** en la clase del día, abajo de la tabla, se agregan columnas solo para esa clase (botones rápidos **+ Escrito**, **+ Oral**, o una con el nombre y tipo que quieras: nota, entrega o texto). En el resumen se juntan por nombre: todos los "Escrito" dan un promedio de escritos, todos los "Oral" un promedio de orales, y además aparece un **promedio ponderado**. El peso de cada tipo de nota se configura en *Estudiantes y columnas → Ponderación de notas* (por ejemplo Escrito 60, Oral 40); sin configurar, todos pesan igual. Se quitan con la ✕ del encabezado.
- **Columnas configurables:** por ejemplo "Ejercicio 2" o "Tarea domiciliaria".

## Dónde se guardan los datos

Hay tres modos, y la página muestra arriba a la derecha cuál está usando:

| Modo | Cuándo | Dónde quedan los datos |
|---|---|---|
| **Google Sheets** | Fuera de claude.ai, con una planilla conectada | En tu planilla de Google. Se ven desde cualquier equipo. |
| **Navegador** | Fuera de claude.ai, sin planilla conectada | Solo en ese navegador (`localStorage`). Si borrás los datos del navegador, se pierden. |
| **Nube de claude.ai** | Abriendo la libreta como artifact en claude.ai | En claude.ai, automático. |

En cualquier modo podés usar **Estudiantes y columnas → Respaldo** para exportar un `.json` y restaurarlo después.

### Conectar Google Sheets (una sola vez)

1. Creá una planilla nueva en Google Sheets.
2. Abrí **Extensiones → Apps Script**, borrá lo que haya y pegá el contenido de [`google-apps-script/Codigo.gs`](google-apps-script/Codigo.gs).
3. Guardá (💾). Después, en la planilla, recargá la página y usá el menú **Libreta → Configurar clave** para poner tu clave. Queda guardada aparte, así que al pegar una versión nueva del código no hay que volver a escribirla.
4. **Implementar → Nueva implementación**, tipo **Aplicación web**:
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier usuario**
5. Autorizá los permisos (Google avisa que la app no está verificada: **Configuración avanzada → Ir a…**, porque el script es tuyo).
6. Copiá la URL que termina en `/exec`.
7. En la libreta: **Estudiantes y columnas → Google Sheets**, pegá la URL y la clave, y tocá **Conectar**.
8. Si ya tenías datos en el navegador, tocá **Copiar a Sheets lo guardado en este navegador**.

La planilla queda así:

- **`_datos`**: un registro por grupo y por clase. Es lo que lee la libreta; no lo edites a mano.
- **Una hoja "Resumen" por grupo**: una fila por estudiante con % de asistencia, horas de falta, tardes, fictas, límite, promedio de cada tipo de nota, promedio ponderado y situación.
- **Una hoja por grupo** con la libreta armada (fecha, tema, dato y una columna por estudiante, con colores). Se rehace sola en cada cambio, así que lo que escribas a mano ahí se pierde.

Notas:

- La URL y la clave quedan guardadas en ese navegador. En otro equipo, conectala una vez más con los mismos datos.
- Para rehacer a mano las hojas de todos los grupos: en la planilla, menú **Libreta → Rehacer hojas de los grupos** (aparece al recargar la planilla).
- Si la libreta muestra un aviso amarillo de script desactualizado, pegá el `Codigo.gs` nuevo y creá una nueva versión de la implementación.
- Si cambiás el código del script: **Implementar → Gestionar implementaciones → Editar (lápiz) → Versión: Nueva versión**. Así la URL sigue siendo la misma.
- Cualquiera que tenga la URL **y** la clave puede leer y modificar los datos. No publiques la clave.

## Publicarla con GitHub Pages

1. Subí la carpeta a un repositorio.
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En un par de minutos queda en `https://<tu-usuario>.github.io/<repositorio>/`.

## Configuración

Al principio del script de `index.html`:

```js
const NOTA_MAX = 10, APRUEBA = 5; // 5 o más aprueba; de 1 a 4 va al APE de diciembre
```

## Dependencias

Se cargan desde CDN, así que la página necesita internet la primera vez:

- [SheetJS (xlsx 0.18.5)](https://cdnjs.com/libraries/xlsx) para importar y exportar Excel.
- Google Fonts: Bricolage Grotesque, Atkinson Hyperlegible, IBM Plex Mono.

## Privacidad

Si el repositorio es público, el código queda a la vista de cualquiera, pero los datos de los estudiantes **no**. Viven en tu navegador, en tu planilla de Google o en tus archivos de respaldo. No subas los `.json` de respaldo ni los Excel exportados a un repositorio público.

## Migrar al Portafolio Docente de ANEP

En **Resumen del grupo → ⇪ Migrar a ANEP** la libreta arma tres paquetes y los copia al portapapeles:

| Botón | Qué lleva | Dónde se completa |
|---|---|---|
| Copiar asistencia | Horas de falta injustificada (A) y justificada (J) de una clase | «Pasaje de Lista» (Registro de inasistencias de UTU), con la misma fecha |
| Copiar evaluación | Notas de una columna en una clase, tipo de actividad de ANEP, fecha y descripción | Calificaciones → Evaluación grupal → Nueva evaluación grupal, **o** Calificaciones → Evaluación individual (período abierto y «Calificaciones del 1 al 10»): completa tipo, nota, fecha y comentario del casillero de cada estudiante; el botón opcional «Guardar … una por una» aprieta el disquete de cada uno (con confirmación) |
| Copiar cierre | Promedio redondeado a entero y juicio conceptual | Calificaciones → Cerrar promedios |

La libreta no puede escribir dentro del Portafolio (es otro sitio y usa la sesión de ANEP). Lo completa el marcador **📒 Migrar desde la Libreta**, que se instala una sola vez desde [`anep.html`](https://adelvalle2010.github.io/carpeta-clase/anep.html). El marcador nunca aprieta «Guardar».

- Los **juicios** se escriben en la tabla del paso 3 y quedan guardados en el grupo (`juicios`).
- El **tipo de actividad** se elige una vez por columna de nota (`anepTipos`).
- El **link del grupo** en el Portafolio es opcional y sirve para abrir cada pantalla desde la libreta (`anepUrl`).

Archivos: `marcador-anep.js` (fuente del marcador), `anep.plantilla.html` y `armar-anep.js` (`node armar-anep.js` regenera `anep.html`).

## Traer faltas y desarrollo desde ANEP

En **Resumen del grupo → ⬇ Traer de ANEP** (o en la pestaña **Desarrollo → Traer de ANEP**) se pega lo que copia el marcador en tres pantallas:

| Pantalla de ANEP | Qué lee el marcador | Qué hace la libreta |
|---|---|---|
| «Pasaje de Lista» (Registro de inasistencias de UTU) | Las faltas (horas injustificadas y justificadas) de cada fecha de un rango y días de la semana elegidos. Pide la misma pantalla con otra fecha, de a tres por vez; solo lee. | Muestra las fechas con faltas de este grupo, crea las clases que no existan, marca presentes al resto (respeta las T) y lista las diferencias; solo las pisa si se marca «Usar lo de ANEP…». |
| Calificaciones → Cerrar promedios | El total de faltas fictas (columna In.Fictas), con horas injustificadas, justificadas y fecha de obtención. | Lo guarda en `anepFictas` y lo muestra en la columna «Fictas ANEP» del Resumen. |
| Desarrollo (Desarrollo del curso) | Fecha, horas, dictado y texto (con formato) de cada clase entre dos fechas; muestra todas las filas de la tabla y junta los registros del mismo día. Solo lee. | En la pestaña **Desarrollo** muestra cada clase como «Clase nueva», «Completa el tema», «Tema distinto» o «Ya está igual». Completa los temas vacíos y crea las clases que falten (con las horas de ANEP, sin asistencia); los temas distintos solo se reemplazan si se marca. Las no dictadas vienen sin tildar. |

Los nombres se emparejan aunque ANEP los abrevie («ACOSTA SABRINA» → «ACOSTA IRUTE, SABRINA MIKAELA»); los estudiantes de ANEP que no están en el grupo (por ejemplo, el grupo del otro semestre) se ignoran.

El **límite de faltas fictas** se edita en el Resumen o en «Estudiantes y columnas»: porcentaje (`limiteFictas`) y, opcionalmente, las horas del curso (`horasBase`); si no se ponen, el límite se calcula sobre las horas de las clases registradas.

## Ayuda y video tutorial

El botón **Ayuda** de la libreta abre [`anep.html`](https://adelvalle2010.github.io/carpeta-clase/anep.html): el manual de toda la libreta (cada pestaña y el pase de datos con ANEP).

En la carpeta [`tutoriales/`](tutoriales/) hay un video corto con voz para cada sección, con su portada y su guion con tiempos. Usan un grupo de ejemplo con nombres inventados; la voz se generó con un modelo libre de voz en español rioplatense.

| Video | Duración |
|---|---|
| [1. Clase del día](tutoriales/1-clase.mp4) | 1:19 |
| [2. Resumen del grupo](tutoriales/2-resumen.mp4) | 1:01 |
| [3. Calificaciones](tutoriales/3-calificaciones.mp4) | 0:56 |
| [4. Desarrollo](tutoriales/4-desarrollo.mp4) | 0:52 |
| [5. Bibliografía](tutoriales/5-bibliografia.mp4) | 0:43 |
| [6. Estudiantes y columnas](tutoriales/6-configuracion.mp4) | 0:49 |
| [7. Pasar datos con ANEP](tutoriales/7-anep.mp4) | 0:57 |

El recorrido general de noviembre sigue en [`tutorial-libreta.mp4`](tutorial-libreta.mp4).
