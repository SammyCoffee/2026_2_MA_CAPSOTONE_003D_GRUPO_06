# Recomendación de protección de históricos

Estado: revisión documental local. No se modificó, sobrescribió ni eliminó ningún histórico; sin servidor escolar ni lectura de bases de datos.

## API_01_ESP32_Envio_Lectura_HTTP200.png

La inspección privada confirma que el UID visible (alias UID-H1, valor no reproducido en este informe) coincide con F03 de la práctica. La fuente presenta esa lectura como una tarjeta de prueba. F18 muestra visualmente el mismo identificador asociado a un alumno rotulado de prueba y una tarjeta «bloqueada». Ese estado es una captura histórica y no prueba el bloqueo efectivo actual ni el rechazo por API. No se certifica que el UID sea ficticio, que no se haya reutilizado, que siga bloqueado o que esté fuera del inventario operativo.

La búsqueda literal en texto Git rastreado de los dos checkouts no encontró una referencia que permita verificar su vigencia. No se consultaron archivos SQLite, cuentas del servidor ni registros de producción. La clasificación sustentada es: **UID reportado en prueba física parcial; estado actual desconocido**. La comparación F18 es visual; OCR de esa ficha no se usa como prueba concluyente.

**Riesgo condicional si la tarjeta está activa:** el identificador seguiría disponible en el archivo y su historia pública. Si alguien reproduce un identificador aceptado por el lector/sistema, podría originar lecturas asociadas a esa tarjeta, sujeto a los demás controles. No se ha probado ni afirmado una suplantación. Conocer el UID no acredita acceso a la clave API ni a una sesión: la ruta de lectura también valida clave del tótem y estados, según el código de consulta. La captura no permite certificar la seguridad de toda la cadena.

Recomendación específica:

1. El responsable autorizado debe cotejar privadamente UID-H1 con el inventario vigente y confirmar asignación, uso y bloqueo efectivo. Este documento no reproduce el valor; se consulta el original privado.
2. Si está activa o vinculada a una persona, priorizar su bloqueo/desvinculación y, si procede, emitir otra tarjeta con el procedimiento institucional autorizado. No se ejecutó ninguna acción de ese tipo en esta tarea.
3. En una futura carga autorizada, usar una variante sanitizada para la vista pública actual de API_01 y revisar sus reproducciones en documentos antiguos. Una copia sanitizada no borra la versión previamente publicada ni sus objetos Git. No declarar saneado el historial.
4. Mantener los originales como respaldo privado y acordar por separado cualquier tratamiento de visibilidad/historia que corresponda. No se propone un reset ni una reescritura automática.

## HARDWARE_01_ESP32_PN532_Montaje.jpeg

Es duplicado binario de F02. Se observa una anotación manuscrita y trazos tenues sobre la tarjeta, además de una etiqueta identificadora de un componente del fondo. El contexto es un montaje de prueba; no se pudo leer de forma fiable un UID completo de la anotación ni vincularlo con certeza a UID-H1. Tampoco se verificó el uso actual de esa tarjeta. No debe clasificarse como ficticia o inactiva por la sola fotografía.

Si la anotación corresponde a una tarjeta activa, existe el mismo riesgo condicional de exposición de su identificador. El responsable deberá identificar la tarjeta desde el original privado antes de decidir si procede bloquearla o sustituirla.

Se creó y verificó una copia sanitizada F02 en la revisión privada: oculta anotaciones/etiqueta y conserva los demás píxeles. Puede servir como candidata para proteger una vista pública futura de HARDWARE_01, previa autorización, sin sobrescribir ahora el histórico. No se añade a esta carga por duplicación: F01 ya ilustra el montaje sin esa anotación.

## Conclusión operativa

No se confirmó exposición de una clave API ni uso actual de las tarjetas; tampoco se puede certificar riesgo nulo. La nueva preparación evita añadir los identificadores, pero no elimina la exposición histórica. Se puede revisar y autorizar el siguiente commit estrictamente documental con copias sanitizadas; mantener abierta la comprobación privada de vigencia, prioritariamente antes de uso escolar de esas tarjetas. No se realizaron commit, push ni operaciones sobre tarjetas o bases.

## Cierre de defensa · originales públicos y copias de consulta

La rama pública conserva los archivos fuente de la tabla. Las copias se guardan como PNG plano, con máscaras opacas y sin metadatos, verificadas píxel a píxel fuera de las máscaras. Las rutas de los originales se indican para trazabilidad. Usar las copias protegidas al presentar o compartir evidencias.

| Original que continúa público, relativo a documentacion/capstone | Zona expuesta | Copia de consulta | SHA-256 de la copia |
|---|---|---|---|
| `Fase_2/Evidencias_Proyecto/Evidencias_Sistema_Aplicacion/API_01_ESP32_Envio_Lectura_HTTP200.png` | UID, identificadores y datos de solicitud/respuesta | [API_01_ESP32_Envio_Lectura_HTTP200_SANITIZADA.png](Fase_2/Evidencias_Proyecto/Evidencias_Sistema_Aplicacion/API_01_ESP32_Envio_Lectura_HTTP200_SANITIZADA.png) | `6d677aac41792b553d11f723dda798bade185b5d3ea7cc31c4e3d3b008affa08` |
| `Fase_2/Evidencias_Proyecto/Evidencias_Sistema_Aplicacion/HARDWARE_01_ESP32_PN532_Montaje.jpeg` | anotaciones de tarjeta y etiqueta de componente | [HARDWARE_01_ESP32_PN532_Montaje_SANITIZADA.png](Fase_2/Evidencias_Proyecto/Evidencias_Sistema_Aplicacion/HARDWARE_01_ESP32_PN532_Montaje_SANITIZADA.png) | `4e321dba841bf55510f980e4603098db71c3f4529a56511d05d6675dd200eebe` |
| `Fase_2/Evidencias_Proyecto/Base_de_Datos/BD_01_Estructura_Tablas_SQLite.png` | prompt y datos del entorno de terminal | [BD_01_Estructura_Tablas_SQLite_SANITIZADA.png](Fase_2/Evidencias_Proyecto/Base_de_Datos/BD_01_Estructura_Tablas_SQLite_SANITIZADA.png) | `ee8af40c75eee64baed222616b8771e5c2cb2c575f5e2553122ef955ce3b8561` |
| `Fase_2/Evidencias_Proyecto/Base_de_Datos/BD_02_Consulta_Asistencia_Demo_2026-10-13.png` | prompt y datos del entorno de terminal | [BD_02_Consulta_Asistencia_Demo_2026-10-13_SANITIZADA.png](Fase_2/Evidencias_Proyecto/Base_de_Datos/BD_02_Consulta_Asistencia_Demo_2026-10-13_SANITIZADA.png) | `e0e2b8b48299a61e7c2b988a65f33900c826ce061c8a0bb30200f690d8eb9d06` |
| `Fase_2/Evidencias_Proyecto/Evidencias_Sistema_Aplicacion/API_02_Evento_Repetido_Sin_Duplicados.png` | prompt y datos del entorno de terminal | [API_02_Evento_Repetido_Sin_Duplicados_SANITIZADA.png](Fase_2/Evidencias_Proyecto/Evidencias_Sistema_Aplicacion/API_02_Evento_Repetido_Sin_Duplicados_SANITIZADA.png) | `d93f63eb8a2b57e0534f847c14ddaecadffd8efa760bf26fecbecc5a9b9c7744` |

**Originales embebidos.** La guía histórica `Fase_2/Evidencias_Grupales/2.4_GuiaEstudiante_Fase_2_DesarrolloProyecto_APT_MPAZ_RFID_ANEXOS_VERIFICABLES_REVISION.docx` conserva esos cinco originales, confirmados por coincidencia SHA-256. Dentro del paquete Word corresponden a `word/media/image5.png` (BD_01), `image6.png` (BD_02), `image7.png` (API_01), `image8.png` (API_02) e `image9.jpeg` (HARDWARE_01). También se conservan los blobs en commits previos. Esta identificación cubre los originales verificados y las coincidencias binarias de la rama; otras reproducciones transformadas o distribuidas fuera de ella requieren revisión propia.

**Presentación de defensa.** Se cubrieron trazos tenues en la tarjeta de la fotografía de montaje embebida en la segunda diapositiva. Fuera de esa zona se preservaron los píxeles, y se mantuvieron intactos el texto, las notas, el diseño y los demás componentes del PPTX. Las dos capturas docentes muestran datos ficticios.

Siguen pendientes la comprobación privada de vigencia del UID y la decisión institucional sobre visibilidad, tratamiento del histórico y medidas sobre la tarjeta o credenciales si corresponde. No se confirmó exposición de credenciales activas en estos elementos. Cualquier cambio de visibilidad, rotación o tratamiento del historial requiere autorización separada.
