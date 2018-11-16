<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> <b>PlusIW6</b> se encuentra en fase <b>Alfa</b>. Esto significa que puedes encontrar muchos fallos.<br>
<b>-</b> Eso también significa, que esta Wiki puede quedar obsoleta muy rápido.</p>
</blockquote>

## Requisitos
Tanto el Cliente como el Host necesitan cumplir los mismos requisitos para poder tener PlusIW6 y que este funcione sin problemas.


- Conexión a Internet
- Una copia del [Call of Duty: Ghosts](https://store.steampowered.com/app/209160/) (no es obligatorio los [DLCs](../wiki/Preguntas-Frecuentes#necesito-los-dlcs) para tener PlusIW6). Recuerda que puedes usar una [copia pirata](../wiki/Preguntas-Frecuentes#qué-versiones-del-juego-puedo-usar-para-jugar-por-plusiw6) en caso de no tener el juego comprado (tanto para el Cliente como para el Host)
  - Software de terceros requerido (en caso que no lo tengas o no venga con tu copia del juego)
  - [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-US/download/details.aspx?id=8109)
  - [.NET Framework 4.0](https://www.microsoft.com/en-US/download/details.aspx?id=17718)
  - [Visual C++ Redistributable 2012](https://www.microsoft.com/en-US/download/details.aspx?id=30679)
- Tener instalado [SoftEther VPN Client](http://dl.plusmaster.pro/Software/softether-vpnclient-v4.28-9669-beta-2018.09.11-windows-x86_x64-intel.exe)
- Permitir **PlusMaster.exe** y **PlusIW6.exe** en el Firewall de Windows (y en cualquier otro Firewall que tengas en uso)
- Leer todo para no cometer errores

### Aviso
- Puedes descargar CoD: G y sus DLCs desde el Launcher de PlusMaster.
- Revisa [¿Qué idiomas soporta PlusIW6?](../wiki/Preguntas-Frecuentes#qué-idiomas-soporta-plusiw6)


## Proceso de Instalación
Suponiendo que ya tienes el juego base, sus DLCs (opcional) y SoftEther VPN Client instalado...puedes continuar leyendo. :P 

- Tener **SoftEther VPN Client** iniciado.
- Descargar [PlusMasterInstaller.exe](http://dl.plusmaster.pro/Software/PlusMasterInstaller.exe) y moverlo a una carpeta vacia (por ejemplo **C:\PlusMaster**). 
  - El Lanzador es global, no es solo para PlusIW6. :P 
- Ejecutar **PlusMasterInstaller.exe** como administrador, y esperar a que termine de descargar todos los archivos necesarios.
  - Al finalizar, se abrirá **PlusMaster.exe**
- Notarás que **SoftEther VPN Client** se va a conectar (o se ha conectado) a una red llamada PlusMaster, eso está bien. Una vez que ya esté conectado, podrás iniciar sesión en el Launcher.
  - Debes crearte una cuenta en [PlusMaster](http://client.plusmaster.ir/register), te aviso que el idioma es **Persa**.
    - Si tienes fallos en conectarte a la Red de PlusMaster, lee esto: [No me puedo conectar a la Red de PlusMaster en SoftEther VPN Client](https://github.com/SoyRA/PlusIW6/wiki/Soluci%C3%B3n-de-problemas#no-me-puedo-conectar-a-la-red-de-plusmaster-en-softether-vpn-client)
- Aparecerás en la pestaña **Library**, y verás la portada de **PlusIW6**. Dale click derecho, luego click en **Select Game Location** y selecciona la carpeta donde tienes el **CoD: G** instalado (por ejemplo **C:\Juegos\CoD G**).
- Ve a la pestaña **Downloads**, selecciona **PIW6 - Alpha** en el cuadro desplegable y dale click a **Verify Game** para verificar el estado de tus archivos del juego; una vez finalizado, y suponiendo que dio error, dale click a **Download**
  - Si te pregunta sobre mover archivos no necesarios a una carpeta...depende de ti, quizás tienes una combinación de un crack para el SP y para el MP / Extinción usas PlusIW6.
  - Puedes repetir los pasos, pero seleccionando **PIW6 - DLC** para verificar y descargar los DLC.
- Nuevamente en la pestaña **Downloads**, selecciona **PIW6 - Alpha** en el cuadro desplegable y dale click a **Verify Client** para verificar el estado de tus archivos de PlusIW6; una vez finalizado, y suponiendo que dio error, dale click a **Download**
  - Puedes verificar y descargar los archivos del juego y PlusIW6, usando [PIW6-Full-Updater.exe](http://dl.plusmaster.pro/Updater/PIW6-Full-Updater.exe). El cual deberás mover a la carpeta donde tienes CoD: G instalado y ejecutarlo como administrador.
- Una vez que tengas todo bonito y correcto, vuelves a la pestaña **Library**, le das click derecho a **PlusIW6** y seleccionas **Play**
  - Te preguntará si quieres unirte a la red de PM en el VPN. Si usas "Si", serás capaz de unirte a una partida, al igual que los demás serán capaces de unirte a la tuya. Si usas "No", tendrás el juego para tí solo.
- Si todo va bien, se abrirá el juego y podrás elegir entre jugar al **Modo Multijugador** y al **Modo Extinción**


## Crear una partida
<blockquote>
<p><b>⚠️ Aviso</b><br>
<b>-</b> No hagas una partida (para jugar con los demás) si tienes bajones de FPS y esas cosas, dado que afectarás al resto.<br>
<b>-</b> Si tenes 1 Gbps simétrico, 1 ms con todo el mundo, blablabla, pero pocos FPS y problemas de rendimiento, afectarás a todos.</p>
</blockquote>

- **MODO MULTIJUGADOR**
  - Primero debes haber hecho todo el [Proceso de Instalación](../wiki/Cliente#proceso-de-instalación)
  - Haz click en **ONLINE PLAY** y espera a que se conecte a los servicios en línea (y que recupere los datos de tu perfil)
  - Haz click en **PRIVATE MATCH**
  - Listo, ahora puedes configurar todo a tu gusto. Los demás jugadores podrán unirse desde ahora (no necesariamente debes iniciar la partida primero). Cuando todo esté listo, le das click a **START MATCH**
    - Si no apareces en **IW6 Lobbies**, deberás de iniciar la partida primero.
    - Puede que debas leer esto: [¿Debo abrir los Puertos?](https://github.com/SoyRA/PlusIW6/wiki/Preguntas-Frecuentes#debo-abrir-los-puertos)
- **MODO EXTINCIÓN**
  - Primero debes haber hecho todo el [Proceso de Instalación](../wiki/Cliente#proceso-de-instalación)
  - Haz click en **EXTINCTION**
  - Haz click en **ONLINE PLAY** y espera a que se conecte a los servicios en línea (y que recupere los datos de tu perfil)
  - Haz click en **CUSTOM MATCH**
  - Listo, ahora puedes configurar todo a tu gusto. Los demás jugadores podrán unirse desde ahora (no necesariamente debes iniciar la partida primero). Cuando todo esté listo, le das click a **START MATCH**
    - Si no apareces en **IW6 Lobbies**, deberás de iniciar la partida primero.
    - Puede que debas leer esto: [¿Debo abrir los Puertos?](https://github.com/SoyRA/PlusIW6/wiki/Preguntas-Frecuentes#debo-abrir-los-puertos)


## Unirse a una partida
- **SIENDO AMIGOS**
  - En caso que no sepas como ser amigos, lee esto: [¿Cómo puedo agregar amigos?](https://github.com/SoyRA/PlusIW6/wiki/Preguntas-Frecuentes#c%C3%B3mo-puedo-agregar-amigos)
  - Primero debes haber hecho todo el [Proceso de Instalación](../wiki/Cliente#proceso-de-instalación)
  - Segundo debes haber conectado con los servicios en línea (y que recupere los datos de tu perfil)
  - Bueno...puedes ir a la pestaña **IW6 Lobbies** en el **Launcher** y hacer todo como digo en **NO SIENDO AMIGOS** :P 
  - O bien, mirando tu lista de amigos desde el juego (pulsando **F2** o bien haciendo click en **Friends** abajo a la derecha)
  - Seleccionas a tu amigo y haces click en **Join Game**
    - Si tienes problemas para unirte, lee esto: [Quiero unirme a una sala, pero me dice "Unable to join game session"](https://github.com/SoyRA/PlusIW6/wiki/Soluci%C3%B3n-de-problemas#quiero-unirme-a-una-sala-pero-me-dice-unable-to-join-game-session)
- **NO SIENDO AMIGOS**
  - Primero debes haber hecho todo el [Proceso de Instalación](../wiki/Cliente#proceso-de-instalación)
  - Segundo debes haber conectado con los servicios en línea (y que recupere los datos de tu perfil)
  - Ahora que tienes todo listo, deberás ir a la pestaña **IW6 Lobbies** en el **Launcher**
  - Haz click derecho sobre la tabla en blanco, y selecciona **Refresh**. Si hay gente jugando, deberás ver que la tabla ahora tiene una o más partidas para elegir.
  - Haz click derecho sobre alguno de los Lobbies que aparece, y selecciona **Join**
  - Listo, vuelve al juego que estará conectando.
    - Si tienes problemas para unirte, lee esto: [Quiero unirme a una sala, pero me dice "Unable to join game session"](https://github.com/SoyRA/PlusIW6/wiki/Soluci%C3%B3n-de-problemas#quiero-unirme-a-una-sala-pero-me-dice-unable-to-join-game-session)