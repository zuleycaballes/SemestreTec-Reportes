# Reporte Semanal

| Campo | Dato |
| --- | --- |
| **Nombre** | Zuleyca Guadalupe Balles Soto |
| **Matrícula** | A01741687 |
| **Programa Académico** | ITC |
| **Empresa** | Dirección de Vialidad y Semaforización del Ayuntamiento de Hermosillo |
| **Tutor Académico** | Mario Durán Vega |
| **Fecha** | 15 de noviembre de 2026 |
| **Periodo reportado** | Semana 13 - 09 al 13 de noviembre de 2026 |

> **Nota sobre confidencialidad.** El proyecto está sujeto a un acuerdo de confidencialidad. Este reporte describe metodología, decisiones técnicas y aprendizajes obtenidos, omitiendo identificadores de infraestructura, rutas de despliegue, credenciales y cualquier dato que permita ubicar equipos o instalaciones específicas.

---

## 1. Descripción de la fase u objetivos desarrollados en la semana declarados en el cronograma

### 1.1 Contexto del proyecto

Los términos de reportes anteriores (**nodo**, **ventana de detección**, **escenario**, **Auditoría**, **comprobante**) se mantienen. Se agregan los siguientes. La **credencial de cámara** es el usuario y la contraseña con los que se abre una cámara; antes viajaba escrita dentro de su dirección y ahora se guarda aparte, en **versiones**. La **verificación** es la prueba que hace el propio controlador, desde su red, de que una credencial nueva abre la cámara antes de aprobarla. La **inyección de detectores** es mandar a un controlador lecturas de demanda que no vienen de una cámara.

La semana tuvo tres frentes, asegurar las credenciales de las cámaras, cerrar los permisos del panel y el aislamiento de la inyección de detectores (A4 y A13), y fabricar la primera imagen del sistema operativo propio de los controladores. Además, se dejaron listas dos propuestas para decisión del responsable del proyecto y un diagnóstico de cómo se relacionan la identidad del controlador y el nodo.

### 1.2 Actividades declaradas en el cronograma para la Semana 13

La Semana 13 inicia la Actividad 12, que se mantiene hasta la semana 14:

- **Actividad 12.** Asegurar mecanismos de seguridad y modos de fallo controlado, permitiendo que el sistema responda adecuadamente ante errores o condiciones anómalas.

### 1.3 Objetivos efectivamente perseguidos

**Actividad 12 - en curso, con tres hallazgos del diagnóstico atendidos.** Se atendieron A1 (crítica), A4 (alta) y A13 (media), de los 23 hallazgos del diagnóstico de la semana anterior.

**A1, credenciales de cámaras.** Se validó en el controlador de laboratorio el alta y la aprobación segura de credenciales. Una versión nueva se da de alta sin tocar el controlador, este la verifica contra la cámara en cada flujo, otra persona con permiso de aprobación la aprueba y solo se aplica si el controlador confirma, mientras la anterior sigue activa. La conexión entre el sistema central y el controlador ahora va cifrada, con la huella del certificado y un token propio, y el sistema se niega a enviar configuración con credenciales por un enlace sin cifrar. Quedaron probados el ciclo completo y los rechazos por credencial inválida, cámara apagada y controlador caído, sin confirmación falsa en ninguno. *Justificación de cobertura parcial:* dos criterios no se pueden provocar con un solo controlador de laboratorio (dos controladores con el mismo canal y la confirmación tardía en sentido estricto) y el responsable los aceptó con la evidencia de pruebas locales; el caso de huella registrada distinta tampoco se corrió en laboratorio. El controlador de calle sigue con el firmware anterior, así que sus envíos con credenciales se rechazan por diseño hasta actualizarlo.

**A4 y A13, permisos del panel e inyección de detectores.** Las rutas de detección y de monitoreo solo exigían sesión, sin revisar el rol, y el panel podía enviar detectores a un controlador por el proxy, cuyo bloqueo de modos de emergencia además se evadía variando cómo se escribía la dirección. Se crearon dos permisos nuevos (ver imágenes de detección y editar detección), se asignó a cada ruta el permiso de su acción por rol, el proxy ahora normaliza la dirección antes de revisarla y bloquea y registra cualquier escritura de detectores sin importar el rol, y el botón que los enviaba salió del panel. En el servidor pasaron 35 comprobaciones con tres roles y con un controlador ajeno, se bloquearon 72 intentos de inyección y quedaron 144 eventos de auditoría. *Justificación de cobertura parcial:* no se hizo el recorrido por pantalla con un usuario operador (las mismas rutas se probaron desde la consola del navegador), el camino positivo de credenciales con el build actual y la comparación en vivo del monitoreo y del puente de visión hacia el control de luces quedan para laboratorio, y la interfaz local del controlador sigue aceptando detectores desde la red local.

**Incidente: A1 perdido de la rama principal.** Al comparar las versiones entregadas, la suite pasó de 2 a 95 fallos, y la causa no eran los cambios de esta semana, sino que un cambio de otra tarea había eliminado el código de A1 en dos archivos. Estuvo en producción unas 22 horas. Se restauró conservando los demás cambios y la suite completa quedó sin fallas. Se fechó cada copia de credencial contra esa ventana, y ninguna nació dentro de ella ni después. Por decisión del responsable se limpiaron las 157 copias históricas, con respaldo previo, y un inventario independiente quedó sin coincidencias. *Justificación:* el respaldo previo y los anteriores conservan los valores viejos, y solo rotar las contraseñas de los DVR cierra el riesgo por completo.

**Propuestas y diagnóstico para el responsable.** Lo que cambia el diseño quedó como propuesta con recomendación, el alcance por usuario y controlador (hoy cualquier sesión con permiso de lectura ve cualquier controlador habilitado) y qué hacer con la interfaz local del controlador, que sigue permitiendo detectores desde la red local. El diagnóstico de identidad documentó cómo se relacionan el controlador, el nodo y sus cambios, y encontró cuatro huecos donde un cambio queda sin autor o sin fecha. La interfaz local ahora también registra desde qué equipo y navegador se hace cada cambio, marcado como no verificado.

**Fuera del cronograma, sistema operativo propio con Yocto (fase 1).** Se compiló una imagen mínima que arrancó en una placa de prueba. Usa 79 MB de espacio contra 3.9 GB del sistema actual y corre 14 servicios. Cumple el objetivo que dejé para esta semana y cinco de los siete criterios de la fase. 

### 1.4 Relación entre el cronograma y el trabajo de la semana

El trabajo coincidió con la Actividad 12 y atendió la primera de las tres críticas del diagnóstico, la que sostiene mi entregable principal. Sin programar, tocó la Actividad 9 (pruebas controladas en laboratorio), la 11 (una migración de base de datos y el despliegue de la versión nueva en el sistema central y en el firmware de laboratorio), la 10 (bitácora de bloqueos y registro del equipo que hace un cambio local), la 6 (la propuesta de alcance por controlador y el sistema operativo propio), la 7 (el incidente de A1 y las incidencias de la migración y la compilación) y la 13, con un glosario del arranque y de Yocto.

---

## 2. Descripción del desarrollo de las actividades semanales (metodología, recursos, procedimientos)

### 2.1 Metodología

El criterio fue el de las semanas anteriores, con tres reglas propias de seguridad. Todo se probó con credenciales sintéticas y sin tocar ninguna cámara ni controlador de campo. Cada garantía se demostró con una prueba capaz de romperla (las pruebas nuevas fallan sobre el código original). Y lo que falla debe fallar cerrado, el sistema rechaza el envío en lugar de mandar una credencial sin cifrar o dar una confirmación falsa. Para el sistema operativo se midió primero la línea base del sistema actual para comparar contra ella, y se aisló el proceso para no afectar producción.

### 2.2 Recursos y herramientas

- **Infraestructura:** controlador de laboratorio con el firmware nuevo, una cámara sintética con autenticación que simula una real (las cámaras de ese nodo son de campo), el servidor del sistema central, donde también se compiló la imagen en un volumen aislado, y una placa de prueba con tarjeta SD.
- **Aplicación:** firmware del CSI y sistema central, base de datos PostgreSQL y Git.
- **Verificación:** pruebas automáticas, un script de validación de laboratorio (instantánea, comparación, fugas y autenticación), captura de tráfico, y la bitácora de auditoría.
- **Sistema operativo:** Yocto con su herramienta de construcción, un contenedor con límites y una sesión persistente.

### 2.3 Procedimientos seguidos y actividades realizadas

**A1 en laboratorio.** Se aplicó la migración en el servidor (las 8 credenciales existentes quedaron como versión 1 aplicada), se desplegó el sistema central, se instaló el firmware en el controlador, se generó su certificado y se registraron token y huella. Se tomaron instantáneas antes y después para comparar.

**A4 y A13.** Se revisó cada ruta REST y cada canal en vivo y se definió una matriz por ruta, mensaje y rol. Se escribieron las pruebas y se comprobó que fallan sobre el original. En el servidor se corrió un script de llamadas directas con tres roles (el administrador hereda lo del técnico y no se probó por separado) y con un controlador de otro nodo, y se revisó la bitácora de auditoría. Al revisar el bloqueo del proxy encontré que comparaba el texto crudo de la dirección, y por eso se normaliza antes de revisarla.

**Restauración y limpieza.** Se recuperó A1 sobre la rama de desarrollo sin perder los demás cambios y se repitieron las pruebas. Con una base temporal, los 46 fallos restantes resultaron los mismos del código original. La limpieza de copias usa una herramienta que ensaya por defecto, exige confirmación explícita y un respaldo de menos de 24 horas, no borra filas y solo recalcula un hash cuando coincide exactamente con el del documento original. Se probó primero en una base temporal.

**Diagnóstico de identidad y propuestas.** Se revisó por lectura de código y migraciones cómo se relacionan el controlador, el nodo y la instancia instalada, y las dos propuestas comparan cada opción contra el comportamiento actual verificado en el servidor y en el código.

**Sistema operativo con Yocto.** Se abrió una imagen del sistema actual como disco virtual para entender sus dos particiones, se grabó en la tarjeta de prueba y se midió su línea base. Antes de compilar se respaldó la base de producción (respaldo verificado y copiado fuera del servidor) y se compiló en un volumen de 150 GB con tope fijo, con el contenedor limitado a 6 procesadores y 20 GB de memoria. El primer intento falló en 2 de 4,645 tareas, se bajó el paralelismo y se subió la memoria, y el siguiente terminó completo (4,964 tareas). La imagen se grabó en la tarjeta y arrancó con acceso por SSH.

### 2.4 Evidencia

El respaldo son seis documentos internos y sus paquetes de evidencia (cierre de laboratorio de A1, cierre de A4 y A13 con evidencia del servidor, diagnóstico de identidad y trazabilidad, propuesta de decisiones, reporte de la fase 1 del sistema operativo y un glosario). No se anexan completos por el acuerdo de confidencialidad. Se anexan dos en versión con datos omitidos:

- **Anexo A.** Credenciales de cámaras y autorización del panel: cierre de A1, A4 y A13.
- **Anexo B.** Sistema operativo propio con Yocto: fase 1.

---

## 3. Listado de las actividades siguientes o pendientes no resueltas, con justificación

### 3.1 Estado de las actividades declaradas para la semana

**Actividad 12.** En curso, primera de dos semanas. Cubiertos A1 en laboratorio y A4 y A13 en el servidor. *Plan de acción:* coordinar con el responsable el despliegue de A1 en los controladores de campo (firmware, certificado y huella) y la rotación de las contraseñas de los DVR; repetir la verificación final de A1 cuando se integren las configuraciones nuevas y la comunicación ISAPI, revisando los cuatro puntos donde pueden chocar; y completar A4 y A13 con el recorrido por pantalla con un operador, el camino positivo con el build actual y la comparación en vivo del monitoreo y del puente de visión. *Resultado esperado:* credenciales protegidas también en campo y una autorización del panel verificada de punta a punta.

**Pendientes de la semana anterior.**

- **Críticas A2 y A3 del diagnóstico** (presencia que nunca expira en el panel y falsos "libre"). No se iniciaron. *Justificación:* la semana se dedicó a A1, a A4 y A13 y a la restauración de A1, y se sumó la fase 1 del sistema operativo.
- **Decisión sobre los códigos de dirección (A6) y reconexión del panel (A5).** Sin avance, A6 espera al responsable. El panel solo trata el cierre por falta de sesión como "no reconectar", y habrá que tratar igual el cierre por falta de permiso.
- **Revisión de la retención en el equipo de calle, gracia por release, chequeo de salud, decisión de firmware sobre el rescate y respaldo del almacén.** Sin avance de mi parte esta semana.
- **Primera imagen mínima del sistema operativo en la tarjeta de prueba.** Cumplido.

### 3.2 Pendientes generados en la semana

1. **Despliegue de A1 en campo y rotación de contraseñas.** Depende del responsable. Hasta entonces el controlador de calle rechaza los envíos con credenciales.
2. **Decisión sobre el alcance por usuario y controlador.** Es una tarea completa (tabla, migración, un solo punto de autorización, listados filtrados, pantalla de administración y pruebas), no un parche.
3. **Decisión sobre la interfaz local del controlador.** Hay cuatro opciones y recomiendo apagar el envío de detectores por defecto y restringir el puerto por red, después de confirmar con el equipo de campo que nadie lo usa.
4. **Decisiones de trazabilidad.** Fecha y autor de la asociación de un controlador a un nodo, quién retira y quién da de alta, un evento al confirmar la identidad, y si se enciende en cada controlador la entrega de la bitácora local al sistema central.

### 3.3 Actividades cercanas

La Semana 14 es la segunda de la **Actividad 12**. El trabajo previsto es dar seguimiento a las decisiones del responsable de la lista anterior, junto con lo pendiente de A1, A4 y A13.

**Trabajo previsto fuera del cronograma: fase 2 del sistema operativo propio.** Definir el esquema de particiones (arranque, sistema y una partición de datos para el firmware y la configuración de cada equipo), inventariar el paquete del instalador para convertirlo en recetas de una capa propia, validar la imagen en el módulo con memoria interna, medir el arranque y reemplazar el modo de laboratorio, que deja entrar sin contraseña, antes de cualquier uso fuera del laboratorio. Se vigilará que no desplace la Actividad 12.

---

## 4. Autorreflexión personal: problemas enfrentados, aprendizajes y desempeño

### 4.1 El patrón que más se repitió esta semana

Lo que parecía estar bien no lo estaba. El código de A1, que había validado en laboratorio, desapareció de la rama principal por un cambio ajeno y solo se vio al comparar versiones. El ejecutor de migraciones registra como aplicada una migración fallida. El bloqueo del proxy parecía cerrado y se evadía. Y la placa de prueba no era el módulo previsto. En todos los casos resolvió medir lo real y no suponerlo.

### 4.2 Errores del procedimiento y lo que aprendí de cada uno

Mi script de validación solo hablaba sin cifrar y buscaba la contraseña en una columna equivocada de la bitácora, así que habría dado un "sin fugas" sin haber buscado bien. Un validador se prueba contra un caso donde sabe que debe encontrar algo. En la compilación, el primer intento falló y ajusté recursos sin poder confirmar la causa, y por eso lo dejé escrito como causa no confirmada. Y la placa de prueba resultó ser un modelo distinto al previsto, así que el modelo se confirma antes de planear una validación en él.

### 4.3 Aprendizajes profesionales y consideraciones éticas

- Las pruebas usaron credenciales sintéticas y no se tocó ninguna cámara ni controlador de campo.
- La limpieza se hizo con ensayo previo, respaldo y autorización del responsable, y no la di por cierre del riesgo, el respaldo conserva los valores viejos.
- Los dos criterios aceptados por el responsable se informan como aceptados con evidencia local, no como validados en laboratorio.
- Lo que cambia el diseño (alcance por usuario, interfaz local) lo dejé como propuesta para el responsable y no lo apliqué por mi cuenta.
- Antes de compilar en el servidor de producción lo aislé y respaldé la base, y la imagen, que deja entrar sin contraseña, no puede instalarse en campo.

### 4.4 Sobre el cronograma

La Actividad 12 inició en la semana 13 como se planeó. El sistema operativo propio, que está fuera del cronograma, cerró su fase 1 en la misma semana.

### 4.5 Desempeño, bienestar y acciones que voy a mantener

La semana tuvo varios frentes a la vez, y lo que más ayudó fue dejar cada uno con su propio reporte y fijar el criterio de aprobación antes de probar.

Acciones que se van a sostener:

- Probar primero el caso que debe fallar, y comprobar que el validador puede encontrar lo que busca.
- Después de cada integración, comparar lo desplegado contra el repositorio para detectar código perdido.
- Confirmar el modelo del hardware antes de planear una validación en él.
- No dar por cerrado un riesgo mientras queden copias o contraseñas por rotar.
