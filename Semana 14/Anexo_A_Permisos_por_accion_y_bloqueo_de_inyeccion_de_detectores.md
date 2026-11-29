Anexo A - Reporte de cierre: permisos por acción y controlador (A4) y bloqueo de la inyección de detectores por el proxy general (A13)

Origen: documentos internos de cierre de A4 (con verificación posterior al despliegue y del video) y de A13, entregados al responsable del proyecto.

> Versión con datos omitidos. Se omiten direcciones de red, nombres de servidores, de servicios y de equipos, rutas, identificadores de nodo, de controlador y de cámara, nombres de archivos y de pruebas, códigos internos de error, credenciales, comandos y cualquier detalle de cómo evadir los controles descritos, conforme al acuerdo de confidencialidad. Las pruebas en vivo se hicieron sin extraer ni compartir tokens y sin alcanzar ningún controlador de campo.

---

## Resumen

**A4 cerrado y desplegado en producción.** **A13 cerrada con una excepción** (validaciones de laboratorio del firmware). Se corrigieron dos accesos indebidos, queda un cambio de comportamiento por confirmar con el responsable y tres brechas abiertas.

## A4. Lo que ya cubría el trabajo anterior

| Acción | Permiso | Roles mínimos |
| --- | --- | --- |
| Ver estado y datos | Ver datos | Operador |
| Ver imágenes, snapshot y video | Ver imágenes de detección | Operador |
| Editar borrador de detección y hacer pull manual | Editar detección | Operador de sincronía |
| Enviar o aplicar configuración al controlador | Enviar configuración | Operador de sincronía |
| Asignar o confirmar DVR | Configurar DVR | Técnico |
| Aprobar credencial de cámara | Aprobar credencial de cámara | Técnico |

El controlador se resuelve y autoriza en el servidor antes de tocar el equipo.

## A4. Hallazgo nuevo y cambio aplicado

**Hallazgo.** Las rutas que consultan la detección de un nodo y su catálogo eran de lectura, pero con un refresco contactaban al controlador y escribían el estado observado, incluida la adopción de la primera lectura. Un operador podía disparar tráfico hacia el controlador y modificar lo observado.

| Capa | Cambio |
| --- | --- |
| Servidor | El refresco contra el controlador exige el permiso de editar detección, el mismo del pull manual. Sin él, responde con la última lectura guardada, marcada como proveniente de la base de datos, sin refresco y con un código que explica el motivo. No es un 403: el usuario sigue viendo datos, solo no dispara contacto |
| Interfaz | Botones y panel de edición deshabilitados según el rol, con el motivo visible. El panel queda en solo lectura con fuente real si no se puede editar |
| Pruebas | Las funciones de prueba que leen la configuración y el catálogo aceptan un rol (por defecto, operador de sincronía), porque antes no declaraban rol y la regla nueva las dejaba en caché. Es un cambio de pruebas, no de producto |

## A4. Evidencia

| Prueba | Resultado |
| --- | --- |
| Suite completa del servidor | 5,747 pasan, 0 fallan, 311 omitidas (las que requieren base de datos, iguales a la línea base y corren en integración continua) |
| Pruebas nuevas con funciones espía | 62. Vigilan lectura de configuración, aplicación, snapshot, descarga del DVR, borradores, escritura en base de datos y llamadas de red. Sin sesión, sin permiso, con controlador ajeno o inexistente, ninguna salida se invoca. Cada grupo trae un control positivo: con permiso, la función espiada sí se invoca |
| Fallas inyectadas a propósito | 3 (quitar la protección en la lectura de configuración, en el catálogo y en la verificación del controlador). Las pruebas detectaron las 3 |
| Pruebas del panel | 5 de 5 |

## A4. Verificación posterior al despliegue

| Revisión | Resultado |
| --- | --- |
| Despliegue automático | Exitoso |
| Servidor | Servicio activo, código nuevo presente, sin errores ni trazas en la bitácora de los 10 minutos siguientes |
| Pruebas de las rutas de detección y del contrato de visión | 285 pasan, 0 fallan. Panel: 5 de 5 |
| Interfaz por rol | Revisada a mano: operador con acciones deshabilitadas y motivo visible, roles con permiso con funcionamiento normal |

**Verificación en vivo del video (rol operador).** Desde la consola del navegador, con y sin cookies, y borrando cookies a mano. Sin extraer ni compartir tokens.

| Prueba | Resultado | Esperado |
| --- | --- | --- |
| Lista de reproducción con sesión | Redirección del servidor de video para fijar su cookie | Sí |
| Lista de reproducción sin cookies | 401 | Sí |
| Segmento con todas las cookies | 200 | Sí |
| Segmento sin cookies | 401 | Sí |
| Segmento solo con la sesión del sistema central | 401 | Sí |

La lista exige la sesión del sistema central y los segmentos exigen además la cookie de sesión del servidor de video. Tener solo la sesión del sistema central no basta para bajar video.

## A4. Registro de accesos indebidos y acciones bloqueadas

| # | Tipo | Descripción | Resolución |
| --- | --- | --- | --- |
| 1 | Acceso indebido | El operador refrescaba el controlador y escribía lo observado desde una ruta de lectura | Corregido |
| 2 | Acceso indebido (interfaz) | Botones de enviar, aplicar y pull visibles y activos para roles sin permiso, aunque el servidor los rechazaba | Corregido |
| 3 | Cambio de comportamiento | El operador ya no ve el estado observado actualizado al abrir la ventana, ve la última lectura guardada | Decisión de diseño por confirmar con el responsable |
| 4 | Brecha abierta | Confirmar la asignación requiere configurar DVR, pero el panel tiene un solo modo de solo lectura | Pendiente, menor |
| 5 | Brecha abierta | El panel no maneja explícitamente el cierre 4403 de los canales en vivo (hoy no puede ocurrir con roles reales) | Pendiente, menor |
| 6 | Brecha abierta | No existe alcance usuario-controlador, cualquier usuario autorizado ve todos los controladores | Documentado, espera decisión |

No se encontraron acciones legítimas bloqueadas por error en las matrices probadas.

## A13. Problema y cambio

**Problema.** Sincronía enviaba una escritura de detectores, con la visión apagada por defecto, por el proxy general. El proxy solo exigía el permiso de enviar configuración, el mismo de las escrituras operativas, y no tenía regla propia para detectores. Cualquier cuenta con ese permiso podía inyectar demanda sintética en controladores de campo.

| Capa | Cambio |
| --- | --- |
| Servidor | Toda escritura (POST, PUT, DELETE) hacia una ruta de detectores responde 403 antes de reenviar nada al controlador y registra el intento en la bitácora (método y host, sin cuerpo). La ruta se normaliza antes de compararse |
| Interfaz | Se retiró el botón de detectores y la función de envío falla de forma explícita |
| Preservado | Lecturas, recarga de configuración, configuración y demás comandos autorizados. El puente de visión hacia el control de luces corre dentro del controlador y no pasa por el proxy |
| Vía legítima | Sesiones de prueba de detectores, con doble llave (controlador en la lista de laboratorio y el propio controlador reportando el modo de laboratorio) y toda entrada marcada como simulada |

## A13. Evidencia

| Prueba | Resultado |
| --- | --- |
| Pruebas automáticas | 176 pasan. Cubren los tres métodos, las variantes de ruta, los roles de operador de sincronía, técnico y administrador, la auditoría del intento, operador sin escritura, sin sesión 401 y que lo legítimo sigue pasando |
| En vivo en producción, cuenta con permiso de enviar configuración, hacia una dirección privada inexistente | Cuatro escrituras bloqueadas con 403 (una normal y tres con la ruta disfrazada). Lectura de control: error de conexión, es decir, la petición sí se reenvía |

El error de conexión del control confirma que las lecturas siguen pasando y que el 403 de las escrituras no es una falla general del proxy. La dirección inexistente garantiza que, aunque el bloqueo fallara, no se habría alcanzado ningún controlador.

## Excepción documentada

Las validaciones de laboratorio del firmware no se ejecutaron contra un controlador de laboratorio identificado. El camino legítimo de inyección está cubierto por pruebas automáticas y por el diseño de doble llave, no por una corrida real.

## Lo que no está verificado

- Recorrido manual de la interfaz caso por caso para todos los roles.
- Video con la sesión de otro rol, y expiración y renovación de la cookie del servidor de video.
- Camino positivo de la aprobación de credenciales (A1) y validaciones contra un controlador real.

**Observación abierta (no es de permisos).** En otra captura se vio una redirección seguida de un 404 que se repite en la reproducción. La causa no está confirmada, y falta revisar la dirección y la respuesta del 404.

## Continuidad

**Pendientes del responsable:** alcance usuario-controlador, la opción para la interfaz local del controlador, y la fecha de rotación de las contraseñas de los DVR junto con el borrado del respaldo de credenciales.

**Nota menor:** quedó código sin uso en el editor de Sincronía. No afecta la seguridad y se retira en un commit aparte.
