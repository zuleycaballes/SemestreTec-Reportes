Anexo B - Avance semanal: sistema operativo propio para los controladores con Yocto, medición del arranque

Origen: documento interno de avance semanal del sistema operativo con Yocto, entregado al responsable del proyecto.

> Versión con datos omitidos. Se omiten direcciones de red, nombres de servidores, de usuarios y de equipos, rutas, versiones, huellas (hash), nombres de archivos y de capas, comandos y la configuración de acceso, conforme al acuerdo de confidencialidad. La placa donde se probó se identifica como placa de prueba.

---

## Resumen

La imagen propia arranca en **5.90 s contra 15.97 s** del sistema actual (versión Lite), casi tres veces más rápido. Con esto queda completa la comparación que el reporte anterior había dejado sin medir. La medición es del **primer arranque**, que incluye tareas de una sola vez, y falta medir un segundo arranque y repetir en el módulo con memoria interna.

## Pasos

1. Se agregó la herramienta de análisis de arranque a la imagen.
2. Se recompiló: de 5,016 tareas solo 14 se volvieron a ejecutar y el resto salió de la caché.
3. Antes del build hubo que recuperar el almacenamiento de contenedores, que estaba dañado (ver incidencia).
4. La imagen nueva se grabó en la tarjeta y se midió el arranque en la placa de prueba.

## Tiempo de arranque

Casi toda la ganancia está en los servicios, unas 5 veces menos. El kernel de la imagen propia tarda algo más por la configuración que trae la capa de la placa, que se puede ajustar después si hace falta.

| Etapa | Sistema actual (Lite) | Imagen propia | Diferencia |
| --- | --- | --- | --- |
| Kernel | 2.56 s | 3.25 s | +0.69 s |
| Servicios | 13.41 s | 2.66 s | -10.75 s |
| **Total** | **15.97 s** | **5.90 s** | **-10.07 s** |

**Lo que más tarda en la imagen propia:**

| Unidad | Tiempo | Qué es |
| --- | --- | --- |
| Espera de la partición del sistema | 1.44 s | Espera a que aparezca el sistema de archivos en la tarjeta, depende del hardware |
| Llave del servidor de acceso remoto | 466 ms | Solo en el primer arranque |
| Índice de bibliotecas | 264 ms | Solo en el primer arranque |
| Controlador de gráficos | 261 ms | Controlador de gráficos |
| Revisión del sistema de archivos | 251 ms | Revisa el sistema de archivos del sistema |
| Guardado de la identidad de la máquina | 226 ms | Solo en el primer arranque |

**Límites de la medición.** Es del primer arranque. Un segundo arranque debería ser algo más rápido, y no se midió. La espera de la tarjeta también puede cambiar en un módulo con memoria interna.

## Incidencia

El build no arrancaba porque el almacenamiento de contenedores del usuario de compilación estaba dañado. La caché de compilación no se tocó.

| Síntoma | Diagnóstico | Acción |
| --- | --- | --- |
| Error de permisos al crear una copia de una capa | La versión del gestor de contenedores no había cambiado y los rangos de usuarios eran correctos. La única imagen era la del gestor de construcción | Migración del almacenamiento, sin efecto |
| Error de rangos de usuario para el administrador | La terminal era de administrador y se cambió de usuario arrastrando su entorno. La sesión persistente venía de la semana anterior | Se cerró todo y se entró directamente como el usuario de compilación |
| Error al leer una capa y capa incompleta | Una capa de la imagen del gestor de construcción quedó a medio escribir. Ni los comandos de borrado ni el reinicio completo pudieron eliminarla, y no se encontraron archivos del administrador | Se borró el almacenamiento y los archivos temporales de ejecución, se migró y el gestor volvió a descargar la imagen |

Después de eso, el build terminó sin errores.

## Reglas de operación del build

- Entrar siempre directamente como el usuario de compilación, nunca desde una terminal de administrador ni cambiando de usuario, porque el gestor toma el entorno del administrador y se confunde.
- Abrir una sesión persistente nueva en cada jornada de trabajo, porque una sesión vieja guarda variables de entorno que pueden ya no ser válidas.
- Mantener activo al usuario de compilación para que los builds largos no pierdan su carpeta temporal al cerrar la conexión.
- Si el almacenamiento se daña, borrarlo junto con los archivos temporales de ejecución y migrar. Es seguro mientras la única imagen sea la del gestor de construcción.

**Detalle de la imagen:** los comandos básicos vienen de BusyBox, que tiene menos opciones que las versiones completas. Por ejemplo, una opción abreviada de mostrar las primeras líneas no funciona y hay que usar la forma completa.

## Continuidad

De los pendientes del reporte anterior se cerró la medición del arranque. La siguiente fase arranca con el inventario del instalador del controlador.

| Pendiente | Estado |
| --- | --- |
| Agregar la herramienta de análisis y medir el arranque | Cumplido |
| Medir un segundo arranque, sin las tareas de primer arranque | Pendiente |
| Confirmar con el responsable qué servicios lleva la imagen (Wi-Fi, Bluetooth, intercambio de memoria, EEPROM) | Pendiente |
| Definir el esquema de particiones (arranque, sistema y datos) | Pendiente |
| Inventariar el paquete del instalador para la capa propia | Pendiente |
| Validar la imagen en el módulo con memoria interna | Pendiente |
| Comparar la configuración de arranque contra la anterior al acelerador de inferencia y evaluar su capa | Pendiente |
| Confirmar que existe el archivo que congela las versiones | Pendiente |
| Copiar los respaldos de la base a la computadora | Pendiente |
| Revisar las 3 tareas fallidas del sistema central | Pendiente |
| Reemplazar el modo de laboratorio por usuarios con contraseña y llaves | Pendiente |
| Migrar a la siguiente versión estable de Yocto cuando la capa de la placa la tenga | Pendiente |
