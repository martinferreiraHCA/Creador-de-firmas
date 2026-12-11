# Creador de firmas

**Atentamente,** es un editor de firmas de correo que corre por completo en el navegador: un solo `index.html`, sin servidor ni dependencias. Publicado en GitHub Pages, además **aloja las imágenes de la firma en este mismo repositorio**: usted carga la foto o el logotipo, el editor lo sube a GitHub y pone la URL pública en la firma.

## Ponerlo en línea (una sola vez)

1. En el repositorio, abra **Settings → Pages**.
2. En **Build and deployment → Source** elija **Deploy from a branch**, seleccione la rama (por ejemplo `main`) y la carpeta `/ (root)`, y guarde.
3. En uno o dos minutos el editor queda en `https://martinferreirahca.github.io/Creador-de-firmas/`.

## Conectar el alojamiento de imágenes (una sola vez por navegador)

1. Abra el editor y pulse **Imágenes en GitHub → Conexión**. El usuario y el repositorio se completan solos.
2. Cree un token en [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new):
   - **Resource owner**: el dueño de este repositorio.
   - **Repository access**: *Only select repositories* → este repositorio.
   - **Permissions → Repository permissions → Contents**: *Read and write*.
3. Pegue el token y pulse **Probar conexión**.

Desde ese momento:

- Cada imagen que cargue o edite (recorte, filtros, quitar fondo) se sube sola a la carpeta `imagenes/` y queda con su URL HTTPS.
- **Publicar** sube una imagen puntual; **Publicar N** sube todas las pendientes de la firma.
- **Biblioteca** muestra lo alojado: subir archivos sueltos, reutilizarlos en una firma, copiar la URL o eliminarlos.
- El código QR también puede publicarse desde su panel.

## Privacidad

- Las firmas se guardan en el almacenamiento local del navegador.
- El token se guarda aparte, solo en ese navegador, y se envía únicamente a `api.github.com`. No viaja en los proyectos exportados. Puede revocarlo en GitHub cuando quiera.
- El repositorio tiene que ser público para que los destinatarios vean las imágenes: todo lo que publique allí es visible para cualquiera.
