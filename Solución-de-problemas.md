## Abro PlusMaster.exe, y cuando esta iniciando sesión, este se cierra con un error
- Si tienes la opción de que **PlusMaster.exe** recuerde tus datos de inicio de sesión, te pasará esto. D:
- Debes iniciar **SoftEther VPN Client**, y conectarte a la Red de PlusMaster. Una vez hecho esto, podrás volver a abrir **PlusMaster.exe** sin problemas.


## No me puedo conectar a la Red de PlusMaster en SoftEther VPN Client
- Si tu problema es que directamente **NO TE APARECE NADA SOBRE PLUSMASTER** en el **SoftEther VPN Client**, puedes **Importar la Red** descargando el [PlusMaster.vpn](https://github.com/SoyRA/PlusIW6/blob/master/VPN/PlusMaster.vpn)
  - Debes darle a **RAW**, luego a **Ctrl + S** y guardarlo (donde quieras) con el nombre de **PlusMaster.vpn** (una vez que lo hayas importado, puedes borrarlo).
- Puede ser que la Red se encuentre con problemas, y por eso no puedas conectarte. Y por lo tanto, tampoco podrás abrir el Launcher de PlusMaster porque te dará [error](#abro-plusmasterexe-y-cuando-esta-iniciando-sesi%C3%B3n-este-se-cierra-con-un-error).
  - ⚠️ Debes cambiar el Puerto a **5555**. Por ahora es el problema principal (11/11/2018)
- La única opción que tienes (además de esperar, preguntar en [Discord](http://discord.gg/w48zeR2), etc.) es que **desactives el Servicio** de **SoftEther VPN Client** (**SEVPNCLIENT**).
  - **Opción A**: Abre un **cmd.exe** como administrador, y pon esto: `sc stop SEVPNCLIENT`
  - **Opción B**: Puedes usar mi [SoftEther-VPN-Client.bat](https://pastebin.com/raw/ZHD0mTjh), que iniciará el servicio cuando quieras abrir el programa y lo detendrá cuando lo cierres. :P 
    - Por el amor de dios, si usas la Opción B, no olvides de editar según corresponda. -.-"


## Abro PlusIW6.exe y obtengo un error diciendo "This Version is expired!"
- Si no es un problema de PlusMaster, puedes intentar esto:
- Limpiar las **Cookies** de PlusMaster en el Navegador que has usado para acceder a PlusMaster
- Limpiar la **Caché** de PlusMaster en el Navegador que has usado para acceder a PlusMaster
- Limpiar la **Caché DNS** en el Navegador que has usado para acceder a PlusMaster
- Abrir **%WINDIR%\System32\cleanmgr.exe** y limpiar todo en **C:\** (haciendo click en "Limpiar archivos de sistema")
- Limpiar la **Caché DNS** en Windows (**cmd.exe** - **ipconfig /flushdns**)
- Reiniciar la PC tras hacer todos los pasos


## Abro PlusIW6.exe y obtengo un error diciendo "Please make sure PlusMaster Client is updated and running."
- Debes abrir tu **PlusMaster.exe**, iniciar sesión y abrir el juego haciendo click derecho sobre **PlusIW6** y darle click a **Play**
- O bien, una vez abierto desde PlusMaster.exe y todo, puedes abrir directamente el **PlusIW6.exe**


## Abro PlusIW6.exe y se queda en el Splash Screen (no veo la consola, no se abre el juego)
- Puede ser que el servidor de PlusIW6 se encuentre con problemas, y debas volver a intentarlo más tarde.
- Puedes volver a intentarlo al instante, hay ocasiones donde sucede esto y al volverlo a intentar a los 5 segundos, funciona. :P 
- Limpia la **Caché DNS** en Windows (**cmd.exe** - **ipconfig /flushdns**) y luego reinicia la PC.


## Tengo 0 FPS en el menú principal y en todo el juego!
- Es un problema del juego, no de PlusMaster.
- Debes activar el **UAC** mediante [EnableLUA](https://www.tenforums.com/tutorials/112488-enable-disable-user-account-control-uac-windows.html)
- Debes tener activado el **UAC** en el [nivel por defecto](https://www.tenforums.com/tutorials/3577-change-user-account-control-uac-settings-windows-10-a.html)
- Reinicia la PC cuando hayas aplicado ambos cambios


## Minimizo el juego y este se cierra sin dar ningún error!
- ¿Tienes **ReShade**, **SweetFX**, etc? porque, por ahora, es lo único que podría causar un problema así.


## Quiero unirme a una sala, pero me dice "Unable to join game session"
- Por ahora, aunque la **NAT** esté **Abierta**, ambos estén en la **PMN**, etc; deberán [agregarse como amigos](../wiki/Preguntas-Frecuentes#cómo-puedo-agregar-amigos) (solo uno de los dos debe hacerlo...y es posible que ambos deban reiniciar el juego).


## Abro PlusIW6.exe y obtengo un error diciendo "Your CPU does not reach minimum requirements"
- Es un problema del juego, no de PlusMaster.
- La comprobación de la CPU falla en algunos modelos de CPU que son más altos que los requisitos mínimos del sistema...y no tiene solución, por ahora.


## Choque, congelación e inestabilidad general
- Es un problema del juego, no de PlusMaster.
- Todavía no hay una solución permanente, pero estos pasos están confirmados para que funcione para algunos usuarios.
- Descargar los últimos controladores gráficos.
- Instale las últimas actualizaciones de Windows, principalmente la actualización de DirectX [KB2670838](https://www.microsoft.com/es-ES/download/details.aspx?id=36805) en Windows 7.
- Desactiva la Comunidad de Steam, Fraps o cualquier otra aplicación de superposición en el juego.
- Ponga `Detalle del terreno` en `Desactivado` (`Terrain Detail = Off`).
- Salir y comenzar el juego después de 2 o 3 cambios de mapa. El juego tiende a no borrar los assets no utilizados de la RAM/VRAM/SWAP.


## Gráficos forzados al nivel más bajo incluso en los ajustes más altos
- **SOLUCIÓN 1**
  - Es un problema del juego, no de PlusMaster.
  - Aquí hay un archivo de configuración rápida para aquellos que experimentan el error "Low graphics" incluso cuando están en los ajustes más altos: [config.cfg](https://pastebin.com/raw/PSjtzxEc)
  - Recomendamos usar una herramienta de comparación ya que este juego utiliza ajustes específicos de hardware en el config.cfg
  - Recomendamos personalizar la configuración según sus preferencias (como por ejemplo `r_aaaMode "FXAA"`)
  - Haga que el archivo sea de sólo lectura. De lo contrario, el juego revertirá algunos cambios en el archivo.
    - **AVISO** - Una vista previa del fallo se puede encontrar aquí: [YouTube](https://www.youtube.com/watch?v=-Xu39X0KPYE)
    - **AVISO** - Para el modo multijugador, el archivo deberá ser llamado **config_mp.cfg**; dado que **config.cfg** es para el modo individual.
- **SOLUCIÓN 2**
  - Abre tu **config.cfg**
  - Busca **seta r_usePrebuiltSpotShadow**
  - Cambia su valor a **"Disabled"**


## Ausencia de luz de bengala y linterna en la Misión 4 (Struck Down / Derribado)
- Es un problema del juego, no de PlusMaster.
- Abre tu **config.cfg**
- Busca **seta r_dlightLimit**
- Cambia su valor a **"4"**


## Congelación en el menú
- Es un problema del juego, no de PlusMaster.
- Ponte en **Desconectado** en tu lista de amigos de Steam.


## Stuttering
- Es un problema del juego, no de PlusMaster.
- Desactiva el modo **Pantalla Completa**
- Desactiva el **Antialiasing**


## Aceleración/espasmos aleatorios del ratón
- Es un problema del juego, no de PlusMaster.
- Abre tu **config.cfg**
- Busca **seta r_elevatedPriority**
- Cambia su valor a **"0"**


## 0xc000007b Application Error
- Es un problema del juego, no de PlusMaster.
- Instala la última versión de [tiempos de ejecución de usuario final de DirectX](https://www.microsoft.com/es-ES/download/details.aspx?id=35)


## Error during intialization: configure_mp.csv: EXE_ERR_COULDNT_CONFIGURE "Intel(R) Graphics HD4000"
- Es un problema del juego, no de PlusMaster.
- Descarga [este archivo](https://community.pcgamingwiki.com/files/file/45-call-of-duty-ghosts-configuration-files-fo-intel-hd4000/)
- Extra su contenido en la carpeta **players2** del juego
- Reemplace los archivos que diga
- Inicie el juego y si pide que se inicie en modo seguro, seleccione NO.
- En el juego no haga clic en Configuración óptima, ya que esto restablecerá los nuevos archivos de configuración.


## Abro PlusIW6.exe y obtengo un error diciendo "Fatal Error: Your system memory (RAM) does not meet the minimum specification"
- Es un problema del juego, no de PlusMaster.
- El juego ha sido parcheado el 19 de noviembre de 2013 para cambiar la limitación de 6 GB; el juego ahora se ejecutará con 4 GB como mínimo de Memoria RAM.