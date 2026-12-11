# Cómo metimos el proyecto de Wwise en Unity, y cómo están armados los sonidos

Guía para el oral. Guidi, Poles, Cha. El juego es el departamento de *Un Día Con Emociones*. El proyecto de Wwise es *MyS — Implementación sonora de una región de juego*, versión 2023.1.19.

Está escrito para decirlo. La primera parte cuenta de qué manera el juego dispara lo que ya existía en Wwise. La segunda describe los sonidos adentro de Wwise, sin hablar de Unity. Los nombres entre comillas son los del proyecto, tal como están.

---

# Primera parte. De Wwise a Unity

## La idea de la conexión

Wwise no está metido en Unity como un montón de AudioSources ni como el paquete oficial de integración. El juego no abre los archivos del proyecto de Wwise. Lo único que Unity conoce son nombres: el nombre de un evento, el nombre de un state, el nombre de un switch o el nombre de un RTPC. Esos nombres se mandan, en el momento que corresponde, a un motor de sonido que corre al lado de Unity. El motor es el de Wwise 2023.1.19, el mismo con el que se generó el banco.

Eso se armó así a propósito. En la entrega del trabajo práctico el departamento se probaba en el Soundcaster, y el informe decía que Unity no entraba todavía, pero que los nombres no se iban a cambiar. Cuando se conectó el juego, se respetó esa promesa: `Play_Footstep`, `Surface`, `Recinto`, `Impulsividad`, `Bloque`, `Precipitacion`, `IntensidadViento`, el celular, la puerta, el pulso. Lo que sí cambió al pasar al juego es que el ambiente dejó de ser un solo evento que prendía todo junto. Se partió en capas, para poder apoyar cada capa en un lugar distinto del departamento: el tone en la cabeza de quien juega, la calle en la ventana, el vecino en la puerta, la heladera en la heladera.

## El plugin, que es el puente de verdad

No usamos AkSoundEngine, ni el componente AkInitializer, ni el Wwise Global del integration de Audiokinetic. Lo que hay es una librería chica, `WwiseGame.dll`, escrita en C++ contra el SDK de Wwise 2023.1.19. El código está en `Native/WwiseGame/WwiseGame.cpp` y la dll que Unity carga está en `Assets/Plugins/x86_64`.

Esa dll hace pocas cosas, y son exactamente las que el juego necesita. Inicializa el sound engine y, en la misma llamada, el music engine, porque si no se inicializa el music engine la música interactiva no suena. Le dice a Wwise en qué carpeta están los bancos. Registra un game object con el id 1 y lo deja como listener por defecto. Después puede registrar más game objects, moverlos, postear un evento por nombre, cambiar un state, cambiar un switch en un game object, y escribir un RTPC. También puede suspender y despertar el motor, y puede poner un mismo emisor en dos posiciones a la vez. De eso último el juego todavía no se cuelga: la función está, y la calle y el vecino se resolvieron con dos emisores distintos.

Del lado de C#, todo eso lo envuelve la clase `WwiseAudio`. Cada función pública es un P/Invoke a la dll. Si la dll no está, o si el banco no carga, el juego sigue y deja un warning: no hay un segundo sistema de sonido de respaldo. El audio procedural viejo, el que fabricaba beeps y un corazón con un seno, quedó en el código y ya nadie lo llama.

## El banco, que es lo único que viaja

En Wwise el soundbank se llama `Departamento`. Adentro se incluyó el work unit entero de Events. Al generar, Wwise no copia los eventos vacíos: mete en el banco cada objeto del que esos eventos dependen. Por eso en el mismo `.bnk` viajan los pasos, el ambiente, el cuerpo, el celular, la puerta del vecino y la música, junto con los states, los switches y los RTPCs que esas estructuras usan.

La generación deja, para Windows, `Init.bnk` y `Departamento.bnk`. Esos archivos se copian a `Assets/StreamingAssets/Audio/GeneratedSoundBanks/Windows`. Unity los lee de ahí en runtime, con `Application.streamingAssetsPath`. El `Init.bnk` es el banco de arranque de Wwise. El `Departamento.bnk` es el nuestro. Si se cambia algo en Wwise y no se vuelve a generar y a copiar, el juego sigue oyendo la versión anterior. Esto importa para el RTPC `Menu`, y lo retomo cuando hablo de la pausa.

## Un motor que no se muere con la escena

La música tiene que sonar en el menú, seguir en el departamento y seguir en el cierre del día. Si el motor naciera con la casa y muriera al salir, el tema se cortaría en cada cambio de escena.

Por eso, la primera vez que alguien pide audio, `WwiseAudio` arranca el motor, carga los dos bancos y crea un GameObject que se llama `Wwise`, marcado para que no se destruya al cargar otra escena. Ese objeto, en cada `LateUpdate`, llama a `Tick`. Ese tick es el que hace avanzar el sound engine y el music engine. Sin él, Wwise inicializa y se queda mudo. Al cerrar la aplicación, el mismo objeto apaga el motor.

Hay un flag interno que recuerda si la música ya fue posteada. El play de la música se manda una sola vez en toda la sesión. De ahí en adelante no se vuelve a disparar el evento: se cambia el state `Bloque`, y es el switch de música de Wwise el que hace la transición.

## El listener y los emisores

El listener es el game object 1. No es un objeto de la escena: es un id que la dll registró al arrancar. Cada frame, mientras la casa existe, se le copia la posición, la mirada y el up de la cámara del personaje, el transform que el juego llama el ojo. Wwise escucha desde ahí. Si das vuelta la cabeza, la calle que está en la ventana pasa de un lado al otro porque la atenuación es posicional y el listener se movió.

Los objetos que suenan en un lugar del departamento llevan un componente `WwiseEmitter`. Al activarse pide un id (arrancan en 100 y suben) y se registra en Wwise con el nombre del GameObject. En cada `LateUpdate` manda su transform. Al desactivarse se desregistra, y Wwise corta lo que ese id estaba sonando. El personaje también es un emisor, porque los pasos salen de los pies, no de la cámara.

Cuando el código hace `Post` de un evento pasándole un componente, `WwiseAudio` busca el emisor de ese objeto y postea el evento sobre ese id. Si el objeto no tiene emisor, el evento cae en el listener. El pulso y la respiración se postean a propósito sobre el listener: son el cuerpo de quien juega, y tienen que quedar pegados a la oreja, sin atenuarse al caminar.

Los RTPCs se escriben en global. La llamada de la dll usa el game object inválido de Wwise, que significa "este valor es del juego entero, no de un emisor". La impulsividad, el viento, el silencio entre puertas del vecino y el menú afectan a todos los sonidos que miran ese parámetro. Los states también son globales. El switch `Surface`, en cambio, se escribe sobre el emisor del personaje, porque el suelo es de esa persona y no del departamento.

## El momento en que el departamento prende

La casa se construye en `HouseBootstrap`. Cuando el HUD ya está, llama a `WwiseHouse.Install`. Ahí empieza el mundo sonoro, y el orden es este.

Primero se arranca el motor si todavía no estaba, que en una partida normal ya estaba, porque el menú de inicio lo prendió para la música. Se pone el listener en el ojo. Se le agrega un emisor al celular, a la puerta, a la notebook, a la canilla, a la cama, a la ventana, a la heladera, al sillón, al café y al espejo. Aunque varios de esos objetos no tienen un evento propio, el emisor queda listo por si un evento se postea sobre ellos.

Después se le pone al personaje el componente de los pasos. Se fija el state `Gender` en `Girls`, así la respiración de las herramientas usa la toma de la voz más aguda y no la que Wwise trae por defecto. Se baja el RTPC `Menu` a 0, para que la música del menú vuelva a abrirse cuando ya se está adentro. Se suelta el bloque horario: mientras el menú o el cierre estaban en pantalla, el reloj no tenía derecho a pisar el state `Bloque`. Al entrar a la casa, ese derecho vuelve.

Se engancha el medidor de afecto. Cada vez que la impulsividad cambia, se escribe el RTPC `Impulsividad` con el mismo número que ve el HUD, de 0 a 100. Se engancha el reloj. El día va de 7:30 a 23:00, a 2,2 minutos de juego por cada segundo real. Antes de las 12 el state es `Manana`, antes de las 15 es `Mediodia`, antes de las 20 es `Tarde`, y desde las 20 es `Noche`. Esos cuatro nombres son exactamente los cuatro states del grupo `Bloque` que la música y el ambiente ya conocían. El reloj no inventa un nombre nuevo: llama a `block.ToString()` y manda esa palabra.

Recién entonces se resuelve la sala y el suelo de la posición actual, se prenden las capas del ambiente, se asegura la música y se postea `Play_Body_Heartbeat` sobre el listener. El pulso queda vivo toda la casa. Si la impulsividad está baja, Wwise lo tiene en un volumen que no se oye. No se prende y se apaga el evento cuando el medidor cruza un umbral: el evento está sonando y el RTPC decide si se escucha.

Al salir de la casa se hace el camino inverso. Se reanuda el motor por si hubiera quedado suspendido, se postean los stops del tone, del vecino, de la calle, de la ventana y de la heladera, se corta el pulso, y se olvida si la canilla estaba abierta. La música no se corta ahí. Sigue, porque la escena que viene, el menú o el cierre, la necesita.

## Las salas y el suelo, que salen de la posición

No hay volúmenes de trigger en la escena. `WwiseHouse` mira cada frame la posición del personaje en el espacio local del departamento y la traduce a dos palabras.

Si está en el rectángulo del baño, la sala es `Bath` y el suelo es `FS_Bath`. Si está en el dormitorio, la sala es `Dormitorio` y el suelo es `FS_Madera`. El resto es `Estar`. Adentro del estar hay dos islas: la alfombra del sillón, que pide `FS_Carpet`, y el rectángulo de la cocina, que pide `FS_Kitchen`. El estar que no es ninguna de esas dos islas sigue en madera, `FS_Madera`.

Cuando la sala o el suelo cambian, se manda el state `Recinto` y el switch `Surface` sobre el emisor de los pasos. El state es el que elige el reverb. El switch es el que elige el archivo del paso. Por eso se puede caminar en el mismo suelo y oír que cambia la sala, o quedarse en el estar y oír que cambia el piso al pisar la alfombra. Wwise ya tenía esas dos dimensiones separadas. Unity solo le dice en cuál está parada la persona.

Los pasos no van con un timer. `WwiseFootsteps` mide la distancia caminada en el plano, ignora el salto vertical, y no cuenta un frame en el que el personaje se teletransportó más de un metro y medio. Si está en el piso y se mueve a más de 0,45 metros por segundo, acumula distancia. El primer paso cae a los 0,65 metros. Los siguientes, cada 1,5 metros. En ese momento vuelve a preguntar el suelo, escribe el switch y postea `Play_Footstep` sobre el personaje. Si frena más de 0,18 segundos, la cuenta vuelve a cero, así el próximo arranque tiene otra vez ese primer paso más corto. El ritmo sale de la caminata. Si te quedás quieto, no hay un loop de pasos que seguir.

## El clima y el silencio, que el juego mueve solo

El departamento no tiene un sistema de clima. `WwiseHouse` inventa una variación lenta para que la ventana no quede clavada en un solo valor.

El viento es un seno de 140 segundos. El RTPC `IntensidadViento` oscila entre 8 y 36. En Wwise ese parámetro puede ir de 0 a 100, y en 100 el viento está fuerte. El juego se queda en la parte baja de la curva, un aire en el marco, no una tormenta. La fase inicial es al azar, así dos partidas no arrancan en el mismo punto del seno.

La lluvia es otro seno, de 220 segundos. Cuando la onda pasa de 0,72 se manda el state `Precipitacion` en `Lluvia`. El resto del tiempo se manda `Seco`. El cruce lo hace Wwise, que tiene una transición de 2,5 segundos en ese grupo. Unity no funde volúmenes: cambia el state y espera.

Hay un tercer número, el RTPC `silencegenerator`. Cada tanto se tira un valor al azar entre 0 y 100, y el juego espera entre 10 y 60 segundos, en proporción a ese valor, antes de tirar otro. Ese parámetro no es un silencio del jugador. En Wwise alarga o acorta el hueco del ciclo de la puerta del vecino. Lo cuento en la segunda parte, porque es una decisión de la estructura del sonido, no de una escena.

## Qué pide cada cosa del juego

El celular, cuando un evento del día lo hace vibrar, postea dos eventos sobre sí mismo: `Play_Phone_Notify`, el tintineo, y `Play_Phone_Buzz`, la vibración que sigue hasta que se atiende o se corta. Al dejar de vibrar manda `Stop_Phone_Buzz`. En el mensaje de la mañana, el chat muestra "escribiendo" durante un segundo y medio y en ese intervalo postea `Play_Phone_Typing`. Al terminar manda el stop. Ese silencio, el de después del typing, es parte de la escena: la otra persona se detuvo. Cuando quien juega elige una respuesta, hay un tecleo corto, de menos de medio segundo, con el mismo par de eventos.

La puerta, cuando un evento golpea, postea `Play_Door_Knock` sobre la puerta y lo deja hasta `Stop_Door_Knock`. Eso es el golpe que pide que atiendas. Es distinto de la puerta que se abre en la ficción. Si en el evento de la puerta se elige abrir, al resolver se postea `Play_open_door_evento`, y cuando se cierra el texto del desenlace se postea `Play_close_door_evento`. Los dos salen del emisor de la puerta. Uno es "golpean". El otro es "abrí y después cerré".

La notebook, cuando llega el mail, postea `Play_Laptop_Notify` sobre la notebook. Es un one-shot. No tiene stop.

La canilla es un caso compartido. El juego no quiere dos chorros, el de la interacción y el de la herramienta TIPP, sonando juntos. `SinkWater` recuerda si el agua ya está corriendo. Abrir postea `Play_Sink_Water` sobre la canilla. Cerrar postea `Stop_Sink_Water`. Tocar la canilla sin estar en la herramienta alterna. Si se abre TIPP con la canilla a mano, el agua arranca con la herramienta y se corta al salir. Adentro de Wwise, el play no es solo un play: el evento primero pone el switch `Tap` en `Open` y después dispara el container. El stop baja el chorro en un segundo, pone el switch en `Close` y vuelve a disparar, para que se oiga el cierre y no un corte. Unity no escribe ese switch. Lo escribe el evento.

La respiración se postea con `Play_Body_Breath` sobre el listener. Pasa en STOP, al empezar la herramienta, y en TIPP, en el paso de la respiración pausada. Es un gesto, una inhalación y una exhalación, no un loop que haya que detener.

El pulso, como dije, se postea una vez al entrar y se corta al salir. Lo que se mueve durante el día es `Impulsividad`. El medidor del juego y el RTPC son el mismo número. Cuando el juego considera el estado alto, cerca de 70, Wwise ya tiene el pulso a nivel y, un poco más arriba, lo acelera. Bajar el medidor, que es lo que hacen parar o bajar el cuerpo, baja el RTPC, y la calle recupera agudos porque el mismo número está leyendo los buses de afuera.

## La música, que se postea una vez

El menú de inicio, apenas aparece, llama a `PlayInBloque` con el state `StartMenu`. Esa función hace tres cosas. Marca que el menú es el dueño del state `Bloque`, para que un reloj que todavía exista no lo pise. Escribe el state. Y, si la música no fue posteada en esta sesión, postea `Play_SWITCH_MUSIC_interactive` sobre el listener.

Al entrar a la casa se suelta esa marca y el reloj escribe `Manana`, o el bloque que corresponda si se cargó más tarde. Wwise ve que el state pasó de `StartMenu` a `Manana` y hace la transición que tiene armada, con el tic-tac en el medio y un fundido de unos cinco segundos. Unity no corta el tema del menú ni arranca el de la mañana. Cambia una palabra.

Durante el día, cada vez que el reloj cruza 12:00, 15:00 o 20:00, vuelve a escribir `Bloque`. La música pasa de mañana a mediodía, de mediodía a tarde y de tarde a noche por esas transiciones, con el mismo tic-tac y fundidos de tres segundos. El ambiente oye el mismo state: los pájaros, los autos, la lluvia y la risa ya tenían volúmenes por bloque desde el trabajo práctico.

En la pausa no se suspende el motor. Se escribe el RTPC `Menu` en 1. En Wwise ese parámetro, sobre el bus de la música, baja 7 dB y mete un low-pass de 55. La casa sigue sonando. La música se oscurece y se va un poco atrás, como si el juego hubiera dado un paso afuera. Al cerrar la pausa, `Menu` vuelve a 0. Si desde la pausa se sale al inicio, se vuelve a pedir el state `StartMenu`, y la música transiciona hacia el tema del menú mientras la casa se descarga y apaga sus capas.

El cierre del día es la otra pantalla que se adueña del state. Pide `Briefing`. Pone `Impulsividad` en 0, así el pulso se va y la calle, si todavía sonara, recuperaría el ancho. Y postea `Stop_All_Except_Music`. Ese evento para, con un fade de medio segundo, los buses de UI, pasos, foley, narrativa, ambiente y cuerpo. El bus de la música no está en la lista. Por eso, al llegar al cierre, el departamento se apaga y queda la música, que en esa transición pasa por el sonido de las sábanas y entra en la pieza de meditación.

Hay una salvedad que conviene tener clara antes de afirmarla. El evento de la cama, en el juego, postea `Play_Bed_Sheets` sobre la cama. Ese evento no existe en Wwise. Las sábanas están, pero como segmento de transición de la música, el que suena al entrar al briefing, no como un foley que la cama dispare. Si en el oral preguntan por las sábanas, el lugar verdadero es la transición musical del cierre.

La otra salvedad es el RTPC `Menu`. En el proyecto está, el bus de la música lo lee, y la pausa lo escribe. En el texto del banco generado que hoy está en StreamingAssets, entre los game parameters figuran `silencegenerator`, `IntensidadViento` e `Impulsividad`, y no figura `Menu`. Si al pausar la música no se oscurece, es porque el banco se generó antes de cablear ese RTPC. La corrección es volver a generar `Departamento` y copiarlo a StreamingAssets. El código del juego ya manda el valor.

La dll también sabe suspender el motor entero y sabe poner un sonido en dos aberturas. Ninguna de las dos se usa en la partida. La pausa es el RTPC. La ventana y la puerta del vecino son dos emisores.

---

# Segunda parte. Cómo están los sonidos en Wwise

Esta parte se puede contar con el proyecto abierto y sin mencionar una línea de C#. El criterio de armado es el del departamento: una casa chica, de día, oída desde adentro. La calle existe detrás del vidrio. El vecino existe detrás de la puerta. El cuerpo no lleva la cola de la sala. La música no le dice al jugador qué sentir en medio de una escena: acompaña el bloque del día y se corre cuando hace falta oír la casa.

El actor-mixer está repartido en work units que son, de hecho, las partes del grupo. En `emi` están los pasos. En `cha` están el cuerpo, el celular, los golpes y la canilla. En `Poles`, el work unit anidado `Ambience`, está la casa: interior, heladera, exterior y vecino. En `FINAL` está el ciclo de la puerta del vecino, el que abre y cierra solo. La música vive en la Interactive Music Hierarchy, en `SWITCH_MUSIC`. El soundbank `Departamento` se lleva el work unit de Events, y con él todo esto.

## Los pasos

`Play_Footstep` dispara el switch container `FootSteps Switch`. El grupo es `Surface`. Hay cuatro ramas, y cada una es un random container en modo step: un disparo, una toma.

`FS_Madera` entra a `Footsteps - Wood - Random`. `FS_Carpet` a la alfombra. `FS_Bath` al cerámico, aunque el container se llame Bath. `FS_Kitchen` a la cocina. Si nadie escribió el switch, el default del container es `FS_Bath`. Cada rama tiene seis sonidos, y cada sonido es un recorte de un único wav largo de esa superficie. No hay un paso solo, desafinado con pitch para simular variación. Hay seis apoyos distintos, con un fade de entrada y de salida de una décima para que el corte del recorte no haga click.

Encima de eso, el container de cada suelo deja un poco de azar en el filtro, un high-pass y un low-pass que pueden subir hasta 15, y un pitch de un cent arriba o abajo. El cerámico afloja más el pitch, hasta cinco cents para cada lado. La madera, además, en cada toma, mueve el volumen un par de decibeles, el pitch hacia abajo y los filtros un poco más. El container entero está a −5 dB, en 3D, con la atenuación `Att_Departamento`, y sale por `Bus_Footsteps`.

La sala no cambia el archivo. Cambia el envío. El switch tiene tres user aux sends, uno por reverb. En `Dormitorio` el envío al aux del dormitorio queda en −18 dB y los otros dos en −108, que es apagado. En `Estar` se oye el aux del estar a −8 dB. En `Bath` se oye el del baño a −8 dB. El grupo `Recinto` funde en 0,35 segundos, así cruzar la puerta no es un corte de cola. El RoomVerb del dormitorio decae en 0,3 segundos, con 10 milisegundos de pre-delay: cama, ropa, pieza seca. El del estar decae en 0,65 segundos, con 16 milisegundos de pre-delay. El del baño decae en 0,9 segundos, sin pre-delay escrito, y es el que tiene que leerse como azulejo. El mismo paso, con el mismo switch de suelo, cambia de sala solo por ese envío.

## El cuerpo

`Play_Body_Heartbeat` dispara el blend container `Blend Heartbeat`, por `Bus_Body`. Las dos capas son el mismo `Heartbeat.wav`, recortado entre 3,4 y 4,3 segundos y puesto en loop. `Heartbeat_Normal` está a −500 cents, una octava abajo. `Heartbeat_Fast` está a +500 cents, una octava arriba.

El blend track se llama Heartbeat Blend y lo controla `Impulsividad`, con crossfade prendido. La capa lenta ocupa de 50 a 80. La rápida entra en 80 y llega hasta 100. Por debajo de 50 no hay capa. El volumen del blend, contra el mismo RTPC, está en −200 dB en 0, en −10 dB cerca de 50, en 0 dB en 70 y en +7 dB en 100. El valor inicial del parámetro es 25, así que al abrir el proyecto el pulso está armado y no se oye. Cerca de 50 aparece. En 70, que es donde el medidor ya habla de desregulación, queda a nivel. Desde 80 la capa se acelera. `Stop_Body_Heartbeat` para ese blend.

La respiración es el switch container `Switch Breath`, también por `Bus_Body`, a +3 dB. El grupo es `Gender`. El default del container es `Boy`. `Girls` entra a una secuencia continua: un silencio de espera, la inhalación de `Brething Girl.wav` a −10 dB, y la exhalación a −20 dB. Toda la secuencia de la voz aguda tiene un low-pass de 20, para que no quede clínica ni seca. `Boy` es la otra secuencia, con `Breathing Boy.wav`: exhalación, inhalación, y el silencio al final. `Play_Body_Breath` dispara el switch una vez. No es un loop. El corazón y la respiración no van a los aux de sala. Un pulso con cola de azulejo deja de ser cuerpo.

## El celular, la notebook y el golpe

El aviso del celular y el de la notebook son one-shots en `Bus_Narrative`, en 3D, con `Att_Departamento`, a −10 dB y con un low-pass de 20. `Play_Phone_Notify` toca `Cellphone Notification`, recortada a un segundo y medio. `Play_Laptop_Notify` toca `Laptop Notifiaction`, con el nombre escrito así en el proyecto. Los dos están pensados como un objeto sobre una mesa, no como una alarma.

`Play_Phone_Buzz` no toca el wav de vibración en loop. Toca `Sequence Cellphone`, una secuencia continua que se repite. El primer eslabón es `Random Cellphone`: seis recortes de `Vibrating Phone.wav`, con avoid repeating en 3, así no vuelve enseguida a la misma ráfaga. El segundo eslabón es un Silence de Wwise. La vibración llega en golpes distintos, separados por un hueco, hasta que `Stop_Phone_Buzz` para la secuencia. El container está a −5 dB en el bus, en 3D, con la atenuación del departamento. En la carpeta de assets hay además un `Vibrating Phone` con puntos de loop. El evento no usa ese objeto. Usa la secuencia.

`Play_Phone_Typing` dispara `Random Typing`, tres recortes muy cortos de `Cellphone Typing.wav`. El container está en continuous, en loop, con transición de tipo trigger rate alrededor de 0,2 segundos, con un poco de azar. Mientras el evento vive, se oye tecleo. `Stop_Phone_Typing` lo corta. El silencio de después queda a cargo de quien lo haya disparado: en la estructura, el typing no tiene cola.

`Play_Door_Knock` dispara `Random Knocking`, tres recortes de `Door Knock.wav`, en continuous y en loop. La transición es un delay de unos 5 segundos, con azar de −2 a +3, así los golpes no quedan metronómicos. El tercer recorte está afinado a −500 cents y pesa 25, contra el peso por defecto de los otros: el golpe grave aparece menos. Sale por `Bus_Exterior_Puerta`, en 3D, con `Att_Departamento`. Está con el vecino, no con la narrativa de adentro. Por eso, cuando sube la impulsividad, este bus se apaga en agudos más fuerte que la ventana. `Stop_Door_Knock` para el random.

## La canilla

`Switch Tap Water` mira el switch group `Tap`, con `Open` y `Close`. El default es `Close`. Sale por `Bus_Foley`, en 3D, con la atenuación del departamento.

`Play_Sink_Water` tiene dos acciones. La primera pone el switch en `Open`. La segunda hace play del switch. En `Open` hay una secuencia: primero `Opening Tap`, un recorte corto, a −5 dB, con low-pass 40 y el pitch un semitono abajo, y después `Tap Water` en loop, con el loop tomado de adentro del archivo para que no se oiga el principio ni el final del chorro.

`Stop_Sink_Water` hace tres cosas. Para el switch con un fade de un segundo. Pone el switch en `Close`. Vuelve a dispararlo. En `Close` solo está el recorte corto de la canilla, el gesto de cerrar, sin el loop. El chorro no se corta en seco y el cierre no es el mismo archivo del agua corriendo.

El bus de foley tiene asociado el grupo `Recinto`, pero esos states no escriben un volumen distinto. El reverb de sala está en los pasos. La canilla cambia de lugar en el departamento porque es 3D y está atenuada, no porque el baño le cambie la cola.

## El interior

`Play_Amb_RoomTone` prende dos cosas por `Bus_Interior`. La primera es `AMB_RoomTone_Loop`, el aire de la pieza, en loop, a −5 dB, con un low-pass de 30. No está en 3D y no tiene atenuación. Se oye igual en el baño y en la cocina, porque es el aire de la casa y no un objeto. La segunda es `Sequence_Ambience`, una secuencia continua a −5 dB cuyo único hijo es un Tone Generator de Wwise, en loop, a +10 dB y con un low-pass de 80. Queda como un zumbido debajo del tone, casi sin agudos.

`Stop_Amb_RoomTone` para el loop del archivo. La secuencia del tone generator no está en ese stop. Se va cuando se para el bus de ambiente, que es lo que hace el cierre del día, o cuando se descarga el objeto sobre el que estaba sonando.

`Play_Amb_Fridge` prende `AMB_FridgeHum_Loop` por el mismo bus de interior, pero este sí es 3D, con `Att_Departamento`, a −11 dB. El loop no usa el archivo entero: entra cerca de los 2 segundos y sale cerca de los 18, para quedarse con el motor y no con el arranque. Se oye más al lado de la heladera y se pierde hacia el fondo del departamento. `Stop_Amb_Fridge` lo corta. La heladera no mira el reloj. De noche, cuando los pájaros y la risa se apagan, el motor queda más adelante solo porque los otros se fueron.

## La ventana

`Play_Amb_Exterior` prende, juntas, cinco capas. `Play_Amb_Window` prende una sexta, el castañeo, aparte, porque conviene poder pararlo solo.

`AMB_City_Glass_Loop` es la calle oída desde adentro. Está en loop, en 3D, con la atenuación `Att_Apertura`, por `Bus_Exterior_Ventana`. Tiene high-pass en 38, low-pass en 26 y un make-up de −13 dB, más un volumen de −4. El filtro ya es el vidrio: le falta grave de afuera y le falta aire de agudos. En el state `Lluvia` baja otros 4 dB.

`AMB_Birds` es un random continuo, en loop, a −8 dB, por el mismo bus y la misma atenuación. Son cuatro tomas, cada una con un low-pass de 40, más un Silence para que el random tenga de dónde respirar. La transición es trigger rate, cerca de 8,5 segundos, con azar de −2 a +4. Un pájaro cada tanto, no una banda de pájaros en loop. El state los apaga casi del todo: en `Mediodia`, `Tarde` y `Noche` el volumen va a −96 dB, y en `Lluvia` a −92. Se oyen en la mañana, con el día seco.

`AMB_Car` es otro random continuo, a −15 dB, cuatro tomas, varias con low-pass para que el auto quede detrás del vidrio. La transición es un delay de 20 segundos más un azar de hasta 30, así el paso de un auto no tiene período fijo. En `Manana`, `Mediodia` y `Tarde` el state los baja 12 dB. De noche no, y por eso la calle de noche es más auto que pájaro.

`AMB_Rain_Glass_Loop` y `AMB_Wind_Window_Loop` salen por `Bus_Weather`, en 3D, con `Att_Apertura`. La lluvia está en loop, casi a nivel, a −1 dB. En `Seco` cae a −92 dB. En `Manana` está 6 dB más baja, en `Tarde` 3 dB, en `Noche` 12 dB. El grupo `Precipitacion` tarda 2,5 segundos en cruzar, así la lluvia entra y se va. El viento no tiene state. Lo maneja `IntensidadViento`: en 0 está a −96 dB, en 30 a −28, en 60 a −14 y en 100 a −6. Puede subir con sol o con lluvia, porque no está atado a `Precipitacion`.

`AMB_Window_Rattle` es un random continuo por el mismo bus del clima. Son cuatro recortes del mismo wav de castañeo, con un delay de unos 4 segundos más un azar de hasta 8, y un delay inicial de 2. Lee la misma curva de `IntensidadViento` que el aire. Cuando el viento está bajo, el marco casi no se mueve. Cuando el parámetro sube, el castañeo aparece junto con el aire. Este random usa `Att_Departamento`, más corta que la de la calle, porque el marco es de la ventana y no de la ciudad.

`Att_Apertura` llega a 22 metros. Se oye pleno hasta los 2,5 metros, baja 6 dB a los 10 y 18 dB a los 22. Por eso la calle se escucha en todo el departamento y aun así crece al acercarse a la ventana. `Att_Departamento` llega a 16 metros, pleno hasta los 3, −12 dB a los 8 y −48 dB a los 16. Es la de los objetos de la casa: pasos, heladera, celular, golpe, canilla, castañeo. Al cruzar al otro extremo, esos sonidos se van. La calle no.

El clima no entra a los aux de sala. Si la lluvia pasara por el RoomVerb del baño, el día cambiaría al cerrar la puerta. `Bus_Weather` se queda seco de sala. `Bus_Exterior_Ventana` también.

## El vecino

`Play_Amb_Vecino` prende `AMB_Dog`, `AMB_Laugh`, `AMB_TV` y, además, `Sequence_Door`. `Stop_Amb_Vecino` para el perro, la risa y la tele. La secuencia de la puerta queda sonando hasta que se para el bus o se va el objeto. Los cuatro están pensados como lo que se cuela por la puerta, y por eso el perro, la risa, la tele, el golpe y esta secuencia salen por `Bus_Exterior_Puerta`.

`AMB_Dog` es un random continuo de cuatro ladridos cortos, cada uno con low-pass de 50. La transición está en sample accurate, así que un ladrido encadena con el siguiente. En `Noche` baja 6 dB. `AMB_Laugh` son tres risas, también con low-pass de 50, a −3 dB, con un delay inicial de 40 segundos y la transición en sample accurate. En `Noche` va a −96 dB: de noche el departamento no se ríe del otro lado. `AMB_TV` son tres tomas de tele, con low-pass muy alto en las dos primeras, 85 y 80, y un high-pass en la tercera. Está a −8 dB, con un delay inicial de 22 segundos, y la transición también es sample accurate, así que el programa del vecino se sostiene en lugar de aparecer como un tic. Las tres usan `Att_Apertura`. Se oyen a través de la puerta y crecen al acercarse.

`Sequence_Door` es una secuencia continua, en loop, en 3D, a −5 dB, con un low-pass de 31 para que la puerta del otro lado no suene en la misma pieza. Espera entre 5 y 15 segundos antes de arrancar, porque el delay inicial es 5 con un azar de hasta 10. Después hace tres cosas en orden. Un random de apertura, un random de cierre, y un silencio.

Las aperturas son cuatro archivos distintos. `open4`, el recorte corto de abrir y cerrar, pesa 75 y está 5 dB arriba. `open1` pesa 25 y está 5 dB abajo. `open2` y `open3` quedan en el medio, más bajos de volumen. Los cierres también son cuatro, con `close1` y `close4` más pesados, a 75, y `close3` en 25. No es siempre la misma puerta. El silencio del final no dura un número fijo. Es un Silence de Wwise cuya longitud la maneja `silencegenerator`: 10 segundos cuando el RTPC vale 0, y 60 cuando vale 100. Por eso el vecino no abre la puerta cada vez al mismo tiempo. `Play_open_door_evento` y `Play_close_door_evento` no usan esta secuencia. Disparan directo `Random_Open` y `Random_Close`, una sola vez, para la puerta que quien juega decide abrir.

## Lo que hace la impulsividad sobre la casa

`Impulsividad` va de 0 a 100 y arranca en 25. Además del blend del pulso, lee tres buses.

En `Bus_Exterior_Ventana` sube el low-pass. En 0 y en 25 el filtro está en 20. En 100 está en 60. La calle pierde agudos cuando el medidor sube, y en el valor inicial del proyecto todavía no. En `Bus_Weather` pasa lo mismo con el low-pass, de 20 a 60, y el volumen se queda quieto hasta cerca de 70 y de ahí baja 3 dB hacia el 100. La lluvia sigue, un poco más atrás y más opaca. En `Bus_Exterior_Puerta` el low-pass es más cerrado desde el principio: 25 en impulsividad 0, y 75 en 100. El vecino se muffla más que la ventana. El pulso no pasa por ninguno de esos buses. El cuerpo queda seco y la calle se angosta.

## La música

`Play_SWITCH_MUSIC_interactive` dispara el music switch container `SWITCH_MUSIC`, a −9 dB, por `Bus_Musica`. El argumento del switch es el state group `Bloque`. Cada valor tiene un playlist.

`StartMenu` entra a `IM_MENU`, un segmento de *Music for Airports* de Brian Eno, tomado desde cerca del minuto 17, de unos ocho minutos, en loop, con el segmento 5 dB arriba. `Manana` entra a `IM_MAÑANA`: un intro de unos 15 segundos y después un tramo largo, también de ese disco, en loop. `Mediodia` es otra pieza, *An Ending (Ascent)*, un solo segmento de unos cuatro minutos que loopea, entrando un poco después del comienzo del archivo. `Tarde` vuelve a *Music for Airports*: un intro de 24 segundos desde el principio del archivo, y después el cuerpo del disco, casi 16 minutos, en loop. `Noche` es otro par de cortes del mismo disco, un intro corto y un tramo de unos nueve minutos en loop, con el playlist 4 dB más bajo. `Briefing` es *Meditation No. 1*, un segmento largo, de unos dieciocho minutos, en loop.

El switch no salta de un playlist al otro. Las transiciones del día, de mañana a mediodía, de mediodía a tarde y de tarde a noche, salen del origen en el momento y funden en tres segundos, y en el medio tocan el segmento `TRANSICION 1`. Ese segmento dura 7,5 segundos y es el reloj cinematográfico, `dragon-studio-slow-cinematic-clock-ticking`, con fades largos de entrada y de salida para que el tic aparezca y se vaya. Del menú hacia la mañana, y al volver al menú, el fundido es de cinco segundos y también puede pasar por ese reloj. La transición que tiene como destino el briefing usa otro segmento, `TRANSICION 2`. Dura unos seis segundos, está 10 dB arriba, y el archivo es `Sheets.wav`. El fade de salida de lo que estaba sonando es de cinco segundos. La meditación entra en un segundo. Las sábanas son el umbral del cierre, no un objeto de la cama.

`Bus_Musica` tiene su peak limiter, como el resto de los buses grandes, y además las dos curvas de `Menu`. El parámetro va de 0 a 1 y arranca en 0. En 1, el bus baja 7 dB y el low-pass sube a 55. En 0, las dos curvas están en cero y la música queda como está. `Stop_SWITCH_MUSIC_interactive` existe y para el switch. El evento que se usa para callar el mundo, `Stop_All_Except_Music`, para los otros buses y a este lo deja.

## Los buses, en una frase cada uno

El Master Audio Bus tiene el limiter general y, colgando, los tres aux de RoomVerb. `Bus_Footsteps` es de los pasos, y es el que tiene derecho a esos aux. `Bus_Body` es del pulso y de la respiración, sin sala. `Bus_Foley` es de la canilla. `Bus_Narrative` es de los avisos del celular y de la notebook. `Bus_Ambience` agrupa el interior, la ventana, el clima y la puerta del vecino, y es el que el cierre apaga de un saque. `Bus_UI` está reservado: entra en ese stop y no tiene un sonido propio cableado. `Bus_Musica` es el único que el cierre no toca.

Hay un switch group `Time_of_Day`, con morning, midday, afternoon y night, en el work unit `final` de Switches. No lo lee ningún container de los que suenan, ni la música. El día, en este proyecto, es el state `Bloque`. Conviene no mezclarlos si preguntan por el horario.

`Play_Test_Clap` está en la lista de eventos y no tiene acciones.
