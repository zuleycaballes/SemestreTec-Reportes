Anexo B - Reporte de fase 1: sistema operativo propio para los controladores con Yocto

Origen: documento interno de cierre de la fase 1 y glosario de arranque, imágenes y Yocto, entregados al responsable del proyecto.

> Versión con datos omitidos. Se omiten direcciones de red, nombres de servidores y de equipos, rutas, versiones, huellas (hash), nombres de archivos y de capas, y la configuración de acceso, conforme al acuerdo de confidencialidad. La placa donde se probó se identifica como placa de prueba.

---

## Resumen

Se compiló con Yocto una imagen mínima propia que arrancó en hardware real. Ocupa **79 MB contra 3.9 GB** del sistema actual y corre **14 servicios**. Cumple **cinco de siete criterios**; quedan pendientes la validación en el módulo definitivo y confirmar que el build quedó congelado. La imagen es mínima y aún no incluye el software del controlador, que se agregará con una capa propia en la fase siguiente, así que su tamaño final será mayor.

La placa de prueba resultó ser de la misma familia de procesador que el módulo de los controladores, y comparte con él la configuración de Yocto, pero no es el módulo. Sirve para validar el sistema, y lo que depende del hardware se valida aparte en el módulo con memoria interna.

## Pasos

1. **Inspección** de una imagen del sistema actual montada como disco virtual, para entender sus dos particiones (arranque y sistema) y cómo el kernel encuentra el sistema.
2. **Línea base**: la imagen se grabó en la tarjeta de prueba y se midió espacio, tiempo de arranque y servicios.
3. **Entorno de compilación** aislado en el servidor y compilación de una imagen mínima.
4. **Arranque** de la imagen Yocto en la placa de prueba, con acceso por SSH.

## Comparación

| | Sistema actual (versión Lite) | Imagen Yocto |
| --- | --- | --- |
| Imagen comprimida | 525 MB | 48 MB |
| Imagen completa | 2.9 GB | 308 MB |
| Espacio usado en el sistema de archivos | 3.9 GB | 79.3 MB de 160.7 MB |
| Tiempo de arranque | 15.97 s (2.56 s de kernel y 13.41 s de usuario) | Sin medir, la imagen no incluye la herramienta |
| Servicios | Incluye administrador de red, bluetooth, Wi-Fi, configuración de primer arranque, descubrimiento de red y actualización de firmware de la placa | 14: bitácoras (3), red y nombres (2), hora (1), SSH (1), consolas (3) y 4 de sistema |
| Red | Administrador de red | Red por cable con DHCP, sin Wi-Fi |

Los servicios que más tardaban en el sistema actual fueron la espera de red (6.0 s), el administrador de red (3.6 s), bluetooth (1.5 s) y la activación de SSH (1.5 s). La tabla completa, con la propuesta de lo que lleva el controlador, se envió al responsable para confirmarla.

## Entorno de compilación

| Elemento | Configuración |
| --- | --- |
| Equipo | La máquina virtual del sistema central, de 12 procesadores virtuales y 32 GiB de memoria, que también corre la base de datos y el backend |
| Aislamiento | Volumen propio de 150 GB reservados con tope fijo, que no puede llenar el disco de la base de datos |
| Contenedor | Limitado a 6 procesadores y 20 GB de memoria, con prioridad baja de procesador y de disco, dentro de una sesión persistente |
| Respaldo previo | Respaldo completo de la base de producción (101 MB), verificado y copiado fuera del servidor, más un respaldo de roles y permisos |
| Compilación | Distribución de referencia de Yocto con capas de la comunidad y de la placa, sobre una rama estable. Gestor de construcción y contenedor con una advertencia de host no validado que no causó problemas |
| Resultado | 4,964 tareas sin fallas |

La imagen lleva un modo de laboratorio que permite entrar sin contraseña. No debe instalarse en un controlador de campo.

## Criterios de cierre

| Criterio | Evidencia | Estado |
| --- | --- | --- |
| Compilación aislada de producción | Volumen con tope fijo y contenedor limitado | Cumplido |
| Respaldo de producción antes de compilar | Respaldo verificado y copiado fuera del servidor | Cumplido |
| Línea base del sistema actual medida | 3.9 GB, arranque en 15.97 s y servicios medidos | Cumplido |
| La imagen compila | 4,964 tareas sin fallas | Cumplido |
| La imagen arranca en hardware | Placa de prueba con la imagen Yocto y acceso por SSH | Cumplido |
| Validación en el módulo con memoria interna | Sin probar, la placa disponible no es el módulo | Pendiente |
| Compilación reproducible (archivo que congela las versiones) | Se indicó generarlo, falta confirmar que existe | Pendiente |

## Incidencias

| Incidencia | Resolución |
| --- | --- |
| El primer intento falló en 2 de 4,645 tareas (el compilador y una biblioteca de paquetes), ambas en compilación | Se bajó el paralelismo de 6 a 4 y se subió la memoria del contenedor de 16 a 20 GB. No se vieron procesos terminados por falta de memoria, así que la causa no está confirmada. El siguiente intento pasó completo |
| La placa con el sistema actual respondía en la red pero rechazaba SSH, aunque estaba activado en el grabador | Se creó un archivo vacío en la partición de arranque, que activó el servicio en el siguiente arranque |
| La placa de prueba no era el módulo de los controladores | Se usa para el sistema y el hardware se valida en el módulo |

## Glosario

Se elaboró un glosario de arranque, almacenamiento, imágenes y Yocto, con un ejemplo del controlador por término. Cubre cómo arranca la placa (el cargador vive en el módulo y todo lo demás sale de la tarjeta o la memoria interna, primero la partición de arranque y luego la del sistema), los formatos de imagen y cómo se graban, y las piezas de Yocto (capas, recetas, recetas de imagen y la compilación).

## Continuidad

**Decisión abierta:** definir el esquema de particiones, con arranque, sistema y una partición de datos para el firmware y la configuración de cada equipo.

**Pendientes técnicos:**

- Inventariar el paquete del instalador (scripts, dependencias de Python, interfaz, variables de entorno y servicios) para convertirlo en recetas de una capa propia.
- Validar la imagen en el módulo con memoria interna.
- Comparar la configuración de arranque con la anterior a la instalación del acelerador de inferencia y evaluar su capa.
- Agregar la herramienta de análisis de arranque para medir el tiempo.
- Confirmar que el archivo que congela las versiones existe y guardarlo junto a la configuración.
- Copiar a la computadora el respaldo de roles y permisos, igual que el de la base.
- Reemplazar el modo de laboratorio por usuarios con contraseña y llaves SSH antes de cualquier uso fuera del laboratorio.
- Migrar a la siguiente versión estable de Yocto cuando la capa de la placa la tenga.
