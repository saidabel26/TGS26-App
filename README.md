# Tesela

**Español** | [English](README.en.md)

Organiza los mods, paquetes de recursos y shaders de Minecraft Java por servidor. Cada comunidad tiene su propia carpeta, catálogo e historial. Puedes administrar un grupo y jugar en otro.

**[Descargar Tesela para Windows](https://github.com/saidabel26/TGS26-App/releases/latest/download/Tesela-Setup.exe)** · Windows 10 y 11 de 64 bits · [Novedades de 1.0.3](https://github.com/saidabel26/TGS26-App/releases/tag/v1.0.3)

En una instalación nueva, Tesela empieza en **Mis servidores**. Si actualizas desde TGS26, conservas tu perfil, ajustes e historial.

![Primer inicio de Tesela con las opciones de crear un servidor o unirse con invitación](img/inicio.png)

## Unirte a una comunidad

1. Pide al administrador la invitación JSON y las versiones de Minecraft, Fabric y Java. Prepara una instancia independiente en tu launcher, abre el juego una vez y ciérralo.
2. En **Mis servidores → Unirme con invitación**, abre el JSON y elige la carpeta de la instancia. Compara la huella de la clave con el administrador por otro canal antes de guardar el perfil.
3. En **Inicio → Verificar archivos**, revisa las descargas y los archivos que se sustituirán. Confirma los cambios y abre esa misma instancia en tu launcher.

En **Preferencias** puedes elegir contenido opcional, ordenar recursos y revisar las recomendaciones de Iris. **Recuperación** permite deshacer cambios. Pulsa **F1** para abrir el manual en español o inglés.

## Administrar tu servidor

En **Mis servidores → Crear servidor**, indica el nombre, las versiones y la instancia. El perfil organiza el contenido del grupo. El alojamiento, el acceso al servidor y el launcher se gestionan aparte.

![Borrador de ejemplo en Tesela Manager con proyectos del cliente y del servidor](img/manager.png)

En **Manager**, añade proyectos de Modrinth y elige **CLIENT** para los jugadores, **HOST** para el servidor o **Ambos**. Revisa las dependencias antes de pulsar **Firmar revisión**. Los archivos de HOST se exportan por separado.

Desde **Administrar servidor**, guarda la invitación y una copia cifrada de la clave. **Comparte solo el JSON.** Conserva el archivo PEM y su contraseña por separado.

| Cómo compartir | Qué haces en cada revisión |
| --- | --- |
| Archivo JSON | Envía la invitación actualizada al grupo. Cada jugador usa **Importar catálogo**. |
| Enlace HTTPS | Publica el JSON firmado en la misma dirección. El jugador puede consultar novedades al abrir el perfil y confirma los cambios antes de instalarlos. |

GitHub es opcional. El asistente explica cómo alojar el JSON en un repositorio público. También puedes preparar un ZIP para tu propio sitio. Tesela guarda los archivos en tu equipo y tú decides cuándo publicarlos.

## Si ya usas TGS26

En **Ajustes → Buscar versión de la app**, descarga el instalador. Cierra TGS26 y ejecútalo en la misma carpeta, sin desinstalar primero. Conservarás tu perfil de TGS26 y su canal. Con Minecraft cerrado, verifica los archivos desde Inicio para actualizar Tesela Link en clientes compatibles.

El actualizador de TGS26 descarga el mismo instalador con el nombre anterior. Solo necesitas ejecutar uno.
