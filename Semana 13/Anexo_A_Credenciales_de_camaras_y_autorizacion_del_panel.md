Anexo A - Reporte de cierre: credenciales de cámaras (A1) y autorización del panel con aislamiento de la inyección de detectores (A4 y A13)

Origen: documentos internos de cierre de A1 en laboratorio y de cierre de A4 y A13 con evidencia del servidor, entregados al responsable del proyecto.

> Versión con datos omitidos. Se omiten direcciones de red, puertos, nombres de servidores, de bases de datos, de tablas, de rutas, de servicios y de equipos, identificadores de nodo y de controlador, versiones, huellas (hash), nombres de archivos y de pruebas, credenciales, comandos y cualquier detalle de cómo evadir los controles descritos, conforme al acuerdo de confidencialidad. Las pruebas usaron solo credenciales sintéticas y ninguna cámara ni controlador de campo.

---

## Resumen

**A1 validado en laboratorio** con un solo controlador, con dos criterios aceptados por el responsable con evidencia local. **A4 y A13 verificados en el servidor**, con pendientes de laboratorio y de interfaz. Entre ambos ocurrió un incidente de código perdido y se limpiaron 157 copias históricas de credenciales.

## A1. Alta y aprobación segura de credenciales

Antes, la contraseña de cada cámara viajaba escrita dentro de su dirección y se copiaba a la configuración y a su historial. Ahora se guarda aparte, en versiones, y el flujo tiene cuatro pasos: el **alta** (queda por verificar sin tocar el controlador), la **verificación** desde el controlador (por canal y por flujo), la **aprobación** por una segunda persona y la **aplicación** con confirmación. La versión anterior sigue activa hasta que la nueva se confirma y entonces queda como reemplazada. El enlace entre el sistema central y el controlador usa TLS con la huella del certificado y un token propio, y sin enlace cifrado el sistema central se niega a enviar configuración con credenciales. La interfaz del controlador devuelve la dirección pública de cada cámara y la versión de su credencial, nunca la contraseña.

**Despliegue previo a las pruebas.** Migración aplicada (43 aplicadas, 0 pendientes, 0 fallidas) con las 8 credenciales existentes como versión 1, sistema central desplegado, firmware nuevo en el controlador, certificado propio legible por su servicio, token y huella registrados, y conexión TLS 1.3 con la huella esperada.

| Criterio | Evidencia en laboratorio | Estado |
| --- | --- | --- |
| Alta, verificación, aprobación y aplicación | Alta sin tocar el controlador, verificada con credencial válida en flujo principal y secundario, aprobada y aplicada. El controlador reporta la versión activa | Cumple |
| El aprobador ve cámara, canal, controlador y resultado | El modal muestra el controlador de verificación, la hora y el resultado por canal y flujo | Cumple |
| Credencial inválida | "Usuario o contraseña incorrectos" en ambos flujos, no aparece Aprobar y la versión anterior sigue activa | Cumple |
| Cámara inaccesible | "La cámara no responde en la red del controlador" | Cumple |
| Controlador inaccesible al verificar y al aplicar | Al verificar, "CSI inaccesible" sin que la cámara reciba petición. Al aplicar, queda "aprobada, sin aplicar" con aviso de envío sin confirmar y la anterior activa; al reaplicar con el controlador arriba se activa | Cumple |
| Enlace autenticado y cifrado | Configuración sin token rechazada, esquema cifrado y huella registrada | Cumple |
| Contraseña fuera del enlace, del controlador, de la base y de las bitácoras | 191 MB de tráfico capturado con 0 coincidencias, ninguna cámara con usuario y clave en la dirección y el secreto sintético ausente en filas nuevas y bitácoras | Cumple |
| Reinicio sin sistema central | Con el servidor bloqueado por red, el controlador levantó sus 4 cámaras y siguió con telemetría y control de luces | Cumple |
| Captura, inferencia, cámaras, zonas, flujo secundario y cadencia | Comparación antes y después sin diferencias dentro de la tolerancia | Cumple |
| Foto fija y reproducción en el panel | Foto fija y video con cajas de inferencia activas | Cumple |
| Copias con credencial no aumentan | Mismos conteos que antes; una configuración se reescribió en forma pública y bajó de 4 a 3 | Cumple |
| Visualización para cualquier usuario y flujo heredado solo para administrador | El operador ve los paneles y el flujo heredado responde 403 al operador y 200 al administrador | Cumple |
| Dos controladores con el mismo canal | No se puede provocar con un solo controlador | Aceptado con evidencia local |
| Confirmación tardía o perdida | Con retraso de red inyectado (30 s y 7 s) no hubo confirmación falsa y la reaplicación confirmó. El caso estricto (el controlador aplica y la confirmación llega tarde) no se pudo aislar, porque el firmware no registra cada envío | Sin confirmación falsa; el caso estricto se aceptó con evidencia local |
| Huella registrada distinta | No se corrió en laboratorio | Solo prueba local |

**Hallazgos de la corrida (9).** Tres se corrigieron: dos errores de mi script de validación (solo hablaba sin cifrar y buscaba una columna equivocada de la bitácora) y la interfaz, que prellenaba el usuario equivocado. Seis se documentaron: el paquete del controlador no incluye las herramientas de validación; el servicio corre con otro usuario y el certificado debe ser legible por él, o el canal arrancaría sin cifrar; los dueños de las tablas no coinciden con el usuario de migraciones, así que la migración falló por permisos y se aplicó con el dueño; el ejecutor de migraciones registra como aplicada una migración fallida y no la reintenta; hay registros duplicados del mismo equipo (uno retirado, sin efecto); y el laboratorio no tiene cámaras propias, por lo que se usó una cámara sintética.

**Campo.** El controlador de calle sigue con el firmware anterior, sin certificado ni huella. Su video y telemetría siguen funcionando, pero los envíos con cámaras con credencial se rechazan por diseño hasta actualizarlo. El despliegue en campo y la rotación de credenciales se coordinan por separado.

**Verificación final al integrar (indicación del responsable).** Al aplicar A1 junto con las configuraciones nuevas y la comunicación ISAPI hay que repetir la verificación en cuatro puntos: los campos nuevos de la configuración de visión (pueden perderse en el reemplazo o hacer que el controlador rechace todo), el ISAPI desde el sistema central (la credencial sale de la versión activa, con autenticación Digest y sin escribir direcciones con credencial), el ISAPI desde el controlador (sin copiar la credencial a archivos ni bitácoras nuevos) y las copias nuevas (el inventario no debe subir).

## A4 y A13. Autorización del panel e inyección de detectores

| # | Hallazgo |
| --- | --- |
| H1 | Las 8 rutas de detección solo exigían sesión, incluida la que aplica la configuración al controlador |
| H2 | Los 3 canales en vivo de monitoreo y reproducción, y los 2 del relé de visión, solo validaban la sesión |
| H3 | El panel enviaba detectores a un controlador por el proxy, con el estado de visión tomado de una casilla, y el proxy solo exigía el permiso de enviar configuración |
| H4 | El bloqueo de modos de emergencia del proxy comparaba el texto crudo de la dirección y se evadía variando su escritura. Un bloqueo de detectores copiado de ese patrón habría quedado igual de abierto |
| H5 | El modelo no tiene alcance por usuario y controlador, solo 4 roles. El control por controlador lo da el resolvedor (el identificador debe existir, pertenecer al nodo de la dirección y estar habilitado) |
| H6 | Un cambio de otra tarea eliminó el código de A1 de la rama principal: aplicar con credenciales respondía error y la guarda que impide guardar direcciones con credencial dejó de actuar |

**Cambios.** Dos permisos nuevos (ver imágenes de detección y editar detección), cada ruta y canal con el permiso de su acción (sin permiso, 403 en las rutas y cierre 4403 en los canales), un proxy que normaliza la dirección antes de revisarla y bloquea y audita toda escritura de detectores, el botón de envío fuera del panel, la restauración de A1 sobre la rama de desarrollo y, en la interfaz local del controlador, el registro del equipo y navegador de cada cambio (marcado como no verificado, sin tomar encabezados que cualquiera puede escribir).

| Acción | Operador | Operador de sincronía | Técnico | Administrador |
| --- | --- | --- | --- | --- |
| Consultar configuración, catálogo, borrador, monitoreo y reproducción | sí | sí | sí | sí |
| Ver imágenes de detección (foto fija y video) | sí | sí | sí | sí |
| Editar detección (traer del controlador, guardar y borrar borrador) | no | sí | sí | sí |
| Aplicar configuración al controlador | no | sí | sí | sí |
| Enviar detectores por el proxy | no | no | no | no |
| Alta, verificación y aplicación de credencial de cámara | no | no | sí | sí |
| Aprobar o rechazar una credencial | no | no | sí | sí |

| Prueba | Resultado |
| --- | --- |
| 172 pruebas nuevas sobre el código original | 111 fallan. Con los cambios pasan las 172 |
| Suite completa con A1 restaurado, sin base de datos | 5,676 pasan, 311 omitidas, 0 fallan |
| Suite completa con base temporal | 5,796 pasan y 46 fallan, los mismos 46 que fallan en el código original |
| Pruebas de A1 con base | 23 pasan (en el repositorio sin A1, 5 fallaban) |
| Parche de la interfaz local del controlador | 213 pasan |
| Llamadas directas en el servidor (tres roles y un controlador ajeno) | 35 de 35 correctas. Sin sesión 401, operador 403 en lo que no le corresponde, controlador ajeno 409 y los 4 canales en vivo sin sesión cierran 4401 |
| Inyección por el proxy | 72 de 72 bloqueadas (12 variantes, 3 métodos y 2 roles), operador 403 y sin sesión 401, más 84 casos unitarios |
| Auditoría del bloqueo | 144 eventos registrados |
| Aplicar y credenciales tras restaurar A1 | La consulta no trae credenciales y aplicar la misma configuración confirma sin cambiar su hash. Una credencial inventada queda pendiente, aprobar sin verificar se rechaza con 409 y rechazarla deja la versión 1 activa |

## Incidente de A1 y limpieza de copias históricas

**Ventana sin A1.** Unas 22 horas y una sola release de producción. Fechadas, ninguna copia de credencial nació en esa ventana ni después, todas son historial anterior. La pérdida de A1 no produjo credenciales nuevas en claro, pero las viejas seguían en la base.

Por decisión del responsable se limpiaron. La herramienta ensaya por defecto y, para escribir, exige confirmación explícita y un respaldo de menos de 24 horas, omite operaciones en curso, no borra filas ni toca otras claves y se probó antes en una base temporal (9 pruebas). Los hashes se recalcularon solo cuando coincidían exactamente con el del documento original.

| Origen | Filas limpiadas | Hashes recalculados |
| --- | --- | --- |
| Operaciones de envío de configuración (solicitada y confirmada) | 39 y 38 | 0 y 38 |
| Versiones de configuración (solicitada y confirmada) | 39 y 38 | 78 y 76 |
| Configuración vigente de detección | 3 | 3 |

El inventario independiente quedó sin copias en el esquema de la aplicación y el hash de las 4 configuraciones de detección coincide con el de su forma pública. **Lo que no resuelve:** el respaldo previo y los respaldos anteriores conservan los valores viejos, los hashes de formas derivadas no se pueden comprobar contra el documento, y las contraseñas de los DVR no se rotaron, que es la única medida que cierra el riesgo por completo.

## Limitaciones y decisiones pendientes

- No se hizo el recorrido por pantalla con un usuario operador, el camino positivo de credenciales con el build actual ni la comparación en vivo del monitoreo y del puente de visión hacia el control de luces. El parche de la interfaz local está entregado, sin aplicar.
- **Alcance por usuario y controlador.** Una tabla que liga usuarios con controladores y un solo punto de autorización antes de leer la base o contactar al equipo, con listados filtrados, reproducción autorizada al abrir la sesión y pantalla de administración con auditoría. La migración deja a cada usuario el acceso que ya tiene. Recomendaciones: sin filas de alcance significa ninguno para operadores y todos para administrador, por controlador y no por nodo, consulta a la base con caché corta, asignación explícita para controladores nuevos y administración solo por administrador.
- **Interfaz local del controlador.** Admite detectores desde la red local sin sesión del sistema central, con auditoría local y candado de edición. Opciones: dejarla, apagar el envío de detectores por defecto, autenticarla con tokens del sistema central, o cerrar su puerto por red. Se recomienda apagar el envío y restringir el puerto, activar el reenvío de la bitácora local y confirmar antes con el equipo de campo que nadie la use.
- **Trazabilidad de identidad.** Fecha y autor de la asociación de un controlador a un nodo, quién retira y quién da de alta, y un evento al confirmar la identidad no quedan registrados en la fila.
- **Fuera de alcance de este cierre:** rutas que siguen solo con sesión (iniciar y detener sesiones de monitoreo y algunas de diagnóstico de visión), el tratamiento del cierre 4403 en el panel y código muerto del editor.
