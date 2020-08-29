<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> Esto funciona, pero quizás sea para usuarios algo avanzados.<br>
<b>-</b> La idea de esto, es que puedas tener una única copia del juego para Steam, PlusIW6, etc. sin problemas.<br>
&nbsp;&nbsp;<b>*</b> Nada de tener una copia para Steam, otra para PlusIW6, etc.</p>
</blockquote>

## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Tener instalado [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html).
  - Obviamente, puedes utilizar otros programas que hagan lo mismo o realizar todo en el _Símbolo del sistema_ usando `MKLINK`.
- Una copia limpia del [Call of Duty: Ghosts](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plusiw6) en Steam.
  - Los [DLCs](../wiki/Preguntas-Frecuentes#necesito-los-dlcs) no son obligatorios, incluso podrías instalarlos en PlusIW6 (evitando problemas en Steam, en caso de que no los hayas comprado).
- Tener una idea de [Como instalar PlusIW6](../wiki/Cliente).
- Tener una idea de los archivos que se [editarán/reemplazarán](../wiki/Lista-de-Archivos).

## Proceso de Instalación / Configuración
1. Ve a donde tienes el juego base (`\steamapps\common\Call of Duty Ghosts`) y crea una carpeta llamada `PlusIW6`.
2. Dentro de la carpeta `PlusIW6`, tendrás que instalar PlusIW6.
3. En la carpeta del juego base, seleccionas todo excepto:
    - steam_api64.dll
    - main
    - players2
4. Haces click derecho y seleccionas **Seleccionar el origen del Vínculo**.
5. Dentro de la carpeta `PlusIW6`, haces click derecho, seleccionas **Soltar como...** y finalmente **Vínculo Simbólico**.
6. Ahora crea una carpeta `main`.
7. Dentro de la carpeta `main` del juego base, seleccionas solamente:
    - fileSysCheck.cfg
8. Haces click derecho y seleccionas **Seleccionar el origen del Vínculo**.
9. Dentro de la carpeta `main` de `PlusIW6`, haces click derecho, seleccionas **Soltar como...** y finalmente **Vínculo Simbólico**.
10. Si todo está bien, ahora puedes iniciar **PlusIW6** y que este funcione sin problemas.
    - Y luego de cerrar PlusIW6, puedes iniciar tu juego en **Steam** sin problemas. :P 