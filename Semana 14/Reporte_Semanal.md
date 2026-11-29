# Reporte Semanal

| Campo | Dato |
| --- | --- |
| **Nombre** | Zuleyca Guadalupe Balles Soto |
| **Matrícula** | A01741687 |
| **Programa Académico** | ITC |
| **Empresa** | Dirección de Vialidad y Semaforización del Ayuntamiento de Hermosillo |
| **Tutor Académico** | Mario Durán Vega |
| **Fecha** | 22 de noviembre de 2026 |
| **Periodo reportado** | Semana 14 - 16 al 20 de noviembre de 2026 |

> **Nota sobre confidencialidad.** El proyecto está sujeto a un acuerdo de confidencialidad. Este reporte describe metodología, decisiones técnicas y aprendizajes obtenidos, omitiendo identificadores de infraestructura, rutas de despliegue, credenciales y cualquier dato que permita ubicar equipos o instalaciones específicas.

---

## 1. Descripción de la fase u objetivos desarrollados en la semana declarados en el cronograma

### 1.1 Contexto del proyecto

Los términos de reportes anteriores (**nodo**, **ventana de detección**, **proxy**, **inyección de detectores**, **credencial de cámara**, **Auditoría**) se mantienen. Se agregan tres. El **estado observado** es lo último que el sistema central leyó de un controlador y guardó en su base de datos. El **refresco** es pedirle al controlador su configuración actual para actualizar ese estado. El **primer arranque** de una imagen es el que incluye tareas que solo se hacen una vez, como generar las llaves de acceso remoto.

La semana tuvo tres frentes, cerrar los permisos por acción y controlador del panel (A4), cerrar el aislamiento de la inyección de detectores por el proxy general (A13) y continuar el sistema operativo propio de los controladores.

### 1.2 Actividades declaradas en el cronograma para la Semana 14

La Semana 14 es la segunda y última de la Actividad 12, que inició en la semana 13:

- **Actividad 12.** Asegurar mecanismos de seguridad y modos de fallo controlado, permitiendo que el sistema responda adecuadamente ante errores o condiciones anómalas.

### 1.3 Objetivos efectivamente perseguidos

**Actividad 12 - A4 cerrado y desplegado en producción.** Lo que ya cubría el trabajo de la semana anterior quedó sin cambios, cada acción del panel (ver datos, ver imágenes, editar borradores, enviar configuración, hacer pull manual, asignar DVR y aprobar credenciales) tiene su permiso y su rol mínimo, y el controlador se resuelve y autoriza en el servidor antes de tocar el equipo. Al revisar una vez más cada ruta apareció un hueco. Las rutas que consultan la detección de un nodo y su catálogo estaban clasificadas como de lectura, pero con un refresco contactaban al controlador y escribían el estado observado. Un operador, que solo debe ver, podía así disparar tráfico hacia el controlador y modificar lo observado. Ahora el refresco exige el permiso de editar detección, el mismo del pull manual. Sin ese permiso el servidor no responde con un error, devuelve la última lectura guardada marcada como tal y con el motivo, de modo que el usuario sigue viendo datos pero ya no dispara contacto con el equipo. En la interfaz, los botones de enviar, aplicar y pull aparecen deshabilitados según el rol, con el motivo visible, y el panel de edición queda en solo lectura cuando no se puede editar. Se agregaron 62 pruebas nuevas que vigilan todas las salidas hacia el controlador y comprueban que, sin sesión, sin permiso o con un controlador ajeno o inexistente, ninguna se invoca. Se inyectaron tres fallas a propósito y las tres se detectaron. Tras el despliegue se revisó el servidor y se verificó en vivo que el video exige la sesión del sistema central y, además, la cookie de sesión del servidor de video. *Justificación de cobertura parcial:* la interfaz se revisó a mano con el rol operador y con roles con permiso, pero no se documentó caso por caso para todos los roles; no se probó el video con la sesión de otro rol ni la expiración y renovación de la cookie; el camino positivo de las credenciales (A1) y las validaciones contra un controlador real siguen sin correrse.

**Actividad 12 - A13 cerrada con una excepción.** El proxy general solo exigía el permiso de enviar configuración y no tenía regla propia para los detectores, así que cualquier cuenta con ese permiso podía mandar demanda sintética a un controlador de campo. Ahora toda escritura hacia una ruta de detectores se rechaza con 403 antes de reenviar nada y queda registrada sin guardar el cuerpo. La ruta se normaliza antes de compararse para que variar su escritura no sirva. El botón de la interfaz salió, y se conservaron las lecturas, la recarga de configuración y los demás comandos autorizados. La única vía legítima de inyección son las sesiones de prueba de detectores, con doble llave y todo marcado como simulado. Pasaron 176 pruebas automáticas, y en producción se probó apuntando a una dirección privada inexistente, de modo que aunque el bloqueo fallara no habría llegado a ningún controlador, las cuatro escrituras, incluidas tres con la ruta disfrazada, dieron 403 y la lectura de control sí se reenvió. *Justificación de la excepción:* las validaciones de laboratorio del firmware no se ejecutaron contra un controlador de laboratorio identificado.

**Fuera del cronograma, sistema operativo propio con Yocto.** Con la herramienta de análisis de arranque agregada a la imagen, se midió el arranque en la placa de prueba: **5.90 s contra 15.97 s** del sistema actual, casi tres veces más rápido. Casi toda la ganancia está en los servicios (2.66 s contra 13.41 s). El kernel tarda algo más (3.25 s contra 2.56 s) por la configuración heredada de la capa de la placa. Con esto queda completa la comparación que la semana anterior había quedado sin medir.

### 1.4 Relación entre el cronograma y el trabajo de la semana

El trabajo coincidió con la Actividad 12 en su semana final. Sin programar, tocó la Actividad 11 (despliegue en producción de A4 y verificación posterior), la 9 (pruebas con control positivo e inyección de fallas, y pruebas en vivo sin riesgo para equipos), la 7 (una incidencia con el almacenamiento de contenedores que detuvo la compilación y una observación abierta en la reproducción de video), la 6 (decisión de diseño sobre qué ve el operador y el sistema operativo propio) y la 13 (reglas de operación de la compilación y reportes de cierre).

---

## 2. Descripción del desarrollo de las actividades semanales (metodología, recursos, procedimientos)

### 2.1 Metodología

El criterio fue el de las semanas anteriores. Una garantía solo cuenta si hay una prueba capaz de romperla, y por eso cada grupo de pruebas de A4 lleva un control positivo (con permiso la función vigilada sí se invoca) y se rompió el código a propósito para comprobar que las pruebas fallan. Lo que falla debe fallar cerrado, y lo que se prueba en producción se prueba de modo que no pueda alcanzar un equipo real. Las verificaciones del video se hicieron sin extraer ni compartir ningún token. En Yocto se separó lo medido de lo que todavía no, y se dejó escrito que la medición es del primer arranque.

### 2.2 Recursos y herramientas

- **Infraestructura:** servidor del sistema central en producción y placa de prueba con tarjeta SD.
- **Aplicación:** sistema central en Python, panel web en JavaScript, base de datos PostgreSQL y Git.
- **Verificación:** suite completa del servidor, pruebas del panel, pruebas con funciones espía, la consola del navegador y la bitácora del servicio.
- **Sistema operativo:** Yocto con su herramienta de construcción, un contenedor y la herramienta de análisis de arranque de systemd.

### 2.3 Procedimientos seguidos y actividades realizadas

**A4, hallazgo y corrección.** Revisé de nuevo qué hace cada ruta por dentro y no solo cómo se clasifica. Encontré que las rutas de lectura de la detección llamaban a la función que pregunta la configuración al controlador y a la que guarda el resultado. Agregué la exigencia del permiso de edición al refresco y la respuesta con la última lectura guardada cuando no se tiene. En la interfaz agregué una función que decide qué puede hacer cada rol y deshabilité botones y panel con el motivo. 

**A4, pruebas.** Escribí pruebas con funciones espía sobre la lectura de configuración del controlador, la aplicación de cambios, el snapshot, la descarga del DVR, los borradores, las escrituras en base de datos y las llamadas de red. Las corrí sin sesión, sin permiso, con un controlador ajeno y con uno inexistente, y en todos los casos ninguna salida se invoca. Para comprobar que las pruebas sirven, quité a mano tres protecciones (la lectura de configuración, el catálogo y la verificación de que el controlador pertenece al nodo) y verifiqué que las pruebas las detectaban.

**A4, despliegue y verificación.** Con el cambio en producción revisé que el servicio estuviera activo, que el código nuevo estuviera presente y que no hubiera errores en la bitácora de los diez minutos siguientes, y repetí las pruebas de las rutas de detección y del contrato de visión (285 pasan, sin fallas) y las del panel. Para el video, desde la consola del navegador con el rol operador, probé la lista de reproducción y un segmento con y sin cookies. La lista exige la sesión del sistema central, el segmento con todas las cookies responde 200, sin cookies 401 y con solo la sesión del sistema central también 401. Eso confirma que tener sesión no basta para bajar video.

**A13, cierre.** Verifiqué en producción las escrituras bloqueadas llamando directamente al proxy con una cuenta con permiso de enviar configuración y una dirección privada inexistente: cuatro variantes dieron 403 y la lectura de control dio un error de conexión, lo que confirma que el bloqueo ocurre antes del reenvío y no es una falla general del proxy.

**Sistema operativo con Yocto.** Agregué la herramienta de análisis de arranque a la imagen, recompilé (solo 14 tareas se volvieron a ejecutar, el resto salió de la caché), grabé la imagen en la tarjeta y medí el arranque. Al ordenar los servicios por duración, lo más lento fue la espera de la partición del sistema en la tarjeta (1.44 s, depende del hardware) y tareas del primer arranque, como la generación de la llave de acceso remoto (0.47 s), el índice de bibliotecas (0.26 s) y el guardado de la identidad de la máquina (0.23 s). Un segundo arranque debería ser más rápido y la espera de la tarjeta puede cambiar en un módulo con memoria interna, así que ambas cosas quedan por medir.

**Incidencia en la compilación.** Antes de compilar, el almacenamiento de contenedores del usuario de compilación estaba dañado. Descarté primero que hubiera cambiado la versión o los rangos de usuarios. Una de las causas fue que trabajaba desde una terminal de administrador y había cambiado de usuario arrastrando su entorno, con una sesión persistente que venía de la semana anterior. Después quedó una capa de la imagen del gestor de construcción a medio escribir que ni los comandos de limpieza lograron borrar. Se resolvió borrando ese almacenamiento y dejando que se recreara, sin tocar la caché de compilación. De ahí dejé cuatro reglas escritas: entrar siempre directamente como el usuario de compilación, abrir una sesión nueva cada jornada, mantener activo al usuario para que los builds largos no pierdan su carpeta temporal y seguir el procedimiento de recuperación si vuelve a pasar.

### 2.4 Evidencia

El respaldo son tres documentos internos (cierre de A4 con la verificación posterior al despliegue y de video, cierre de A13 y el avance semanal del sistema operativo con Yocto). No se anexan completos por el acuerdo de confidencialidad. Se anexan dos en versión con datos omitidos:

- **Anexo A.** Permisos por acción y controlador, y bloqueo de la inyección de detectores: cierre de A4 y A13.
- **Anexo B.** Sistema operativo propio con Yocto: medición del arranque e incidencia.

---

## 3. Listado de las actividades siguientes o pendientes no resueltas, con justificación

### 3.1 Estado de las actividades declaradas para la semana

**Actividad 12.** Cierra su ventana con A4 y A13 completos en producción, A13 con una excepción de laboratorio, y A1 validado en laboratorio pero sin despliegue en campo. *Plan de acción:* coordinar con el responsable el despliegue de A1 en los controladores de campo y la rotación de las contraseñas de los DVR, y correr las validaciones de laboratorio contra un controlador real cuando se identifique uno. *Resultado esperado:* credenciales protegidas también en campo y una autorización del panel verificada de punta a punta.

**Pendientes de la semana anterior.**

- **Despliegue de A1 en campo y rotación de contraseñas.** Sin cambio, depende del responsable. Falta además fijar la fecha de rotación de las contraseñas de los DVR y el borrado del respaldo de credenciales que quedó en el servidor.
- **Decisión sobre el alcance por usuario y controlador.** Documentada, espera decisión. Hoy cualquier usuario autorizado ve todos los controladores.
- **Decisión sobre la interfaz local del controlador.** Espera decisión del responsable entre las opciones documentadas.
- **Decisiones de trazabilidad, críticas A2 y A3 del diagnóstico, y decisiones sobre códigos de dirección y reconexión del panel.** Sin avance esta semana, que se dedicó a cerrar A4 y A13 y al sistema operativo.
- **Medición del arranque del sistema operativo.** Cumplido.

### 3.2 Pendientes generados en la semana

1. **Ciclo raro en la reproducción de video.** En otra captura se vio una redirección seguida de un 404 que se repite. No es de permisos y su causa no está confirmada (cámara sin publicar en el servidor de video o redirección a una ruta inexistente). Falta revisar la dirección y la respuesta del 404.
2. **Código sin uso de A13.** Quedaron funciones y un componente que ya no se usan en el editor de Sincronía. No afecta la seguridad y se retira en un commit aparte.
3. **Sistema operativo.** Medir un segundo arranque, confirmar con el responsable qué servicios lleva la imagen, definir las particiones, inventariar el instalador para la capa propia, validar en el módulo con memoria interna, comparar la configuración de arranque contra la anterior al acelerador de inferencia, confirmar el archivo que congela las versiones, reemplazar el modo de laboratorio por usuarios con contraseña y llaves, y migrar de versión de Yocto cuando la capa de la placa lo permita.

### 3.3 Actividades cercanas

La Semana 15 inicia las **Actividades 13 y 14**:

- **Actividad 13.** Documentar cambios, mejoras y arquitectura del sistema, generando registros claros que permitan la continuidad y escalabilidad del proyecto.
- **Actividad 14.** Apoyar en la planificación de la expansión del sistema, considerando la integración de nuevas intersecciones o zonas dentro de la red semafórica.

El trabajo previsto es consolidar la documentación de lo cerrado en las actividades 9 a 12, con el modelo de permisos, el bloqueo de detectores y las reglas de operación de la compilación, y preparar la expansión con lo que depende de ella, el alcance por usuario y controlador, que importa más cuanto más nodos haya. *Resultado esperado:* documentación suficiente para que otra persona opere y extienda lo construido.

**Trabajo previsto fuera del cronograma: fase 2 del sistema operativo propio.** Arrancar con el inventario del instalador del controlador, definir las particiones y validar la imagen en el módulo con memoria interna. Se vigilará que no desplace las actividades 13 y 14.

---

## 4. Autorreflexión personal: problemas enfrentados, aprendizajes y desempeño

### 4.1 El patrón que más se repitió esta semana

Lo que parecía de solo lectura no lo era. Una ruta clasificada como lectura contactaba al controlador y escribía en nuestros datos, y una pantalla invitaba a acciones que el servidor rechazaba. En el sistema operativo, el entorno que arrastré al cambiar de usuario y una sesión vieja bastaron para dañar un almacenamiento que parecía estable. En ambos casos el problema no estaba en el nombre de la cosa sino en lo que hacía por dentro, y lo que resolvió fue revisar y medir lo real.

### 4.2 Errores del procedimiento y lo que aprendí de cada uno

Mi arnés de pruebas no declaraba un rol y con la regla nueva habría dado resultados engañosos, así que ahora el arnés declara el rol de forma explícita. En la compilación, trabajé desde una terminal de administrador y una sesión que venía de la semana anterior, y de eso salieron las reglas de operación escritas: entrar siempre como el usuario correcto y abrir sesión nueva cada jornada. Y al medir el arranque lo hice en el primer arranque, así que lo informé como tal y dejé pendiente el segundo.

### 4.3 Aprendizajes profesionales y consideraciones éticas

- Las pruebas en vivo apuntaron a una dirección inexistente para que ninguna alcanzara un controlador real, y las del video se hicieron sin extraer ni compartir tokens.
- El cambio de que el operador vea la última lectura guardada es una decisión de diseño, la dejé para confirmación del responsable y no la di por definitiva.
- La excepción de A13 se informa como excepción, el camino legítimo está cubierto por pruebas y diseño, no por una corrida de laboratorio.

### 4.4 Sobre el cronograma

La Actividad 12 cierra su ventana con A4 y A13 completos, aunque con pendientes de decisión del responsable y de despliegue en campo que no dependen de mí. El sistema operativo propio, fuera del cronograma, avanzó con la medición del arranque y se vigilará que no desplace las actividades 13 y 14.

### 4.5 Desempeño, bienestar y acciones que voy a mantener

Fue una semana de cierre, con varios frentes terminando a la vez. Lo que más ayudó fue dejar cada frente con su propio reporte de cierre y escribir lo que no está verificado en una sección aparte, de modo que lo pendiente no se perdiera.

Acciones que se van a sostener:

- Revisar qué hace cada ruta por dentro y no solo cómo se clasifica.
- Probar primero el caso que debe fallar y comprobar que la prueba puede detectar lo que busca.
- Entrar siempre como el usuario correcto y abrir sesión nueva en cada jornada de compilación.
- Informar cada medición con su alcance, como primer arranque o laboratorio, en vez de generalizarla.
