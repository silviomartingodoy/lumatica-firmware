# Ayuda de Lumatica

Qué hace cada función de la página de tus dispositivos y cómo se configura. Es la versión larga de
la ayuda de **Ajustes › Ayuda** y de los botones **ⓘ** (esa versión corta está guardada en el
dispositivo y anda sin Internet).

**Casa:** [Manual y Detección](#modos) · [Escenas](#escenas) · [Apagar todo](#apagartodo) ·
[Me voy y Llegué](#mevoy) · [Sumar un dispositivo](#sumar) · [Tipo de dispositivo](#tipo)
**Grupos:** [Grupos](#grupos) · [Minutos de Detección](#deteccion) · [Cuando vuelve la luz](#arranque)
**Programar:** [Usar horarios](#usarhorarios) · [Horarios](#horarios) ·
[Aplicar ahora o desde la próxima vez](#aplicar) · [Simulación de presencia](#simulacion) ·
[Renglones de la Simulación](#renglones) · [Hora del dispositivo](#hora)
**Consumo:** [Consumo](#consumo) · [Precio del kWh](#precio) · [Medición de este equipo](#medicion) ·
[Calibrar](#calibrar)
**Este dispositivo:** [Modo noche](#luces) · [Desvincular de la casa](#desvincular) ·
[Restaurar a fábrica](#fabrica)
**Red Wi-Fi:** [Conexión Wi-Fi](#wifi) · [Cambiar de red](#cambiarred) · [IP fija](#ipfija) ·
[Punto de acceso propio](#ap)
**Controles remotos:** [Controles remotos](#controles) · [Acción del botón](#controlaccion)
**La casa:** [Actualizaciones](#actualizaciones) · [Instalar desde un archivo](#archivo) ·
[Usuario y contraseña](#acceso) · [Clave de la casa](#clavecasa)
**Este navegador:** [Tema](#tema) · [Modo técnico](#tecnico)
**Placas:** [C6 con pantalla](#c6pantalla)

---

<a id="modos"></a>
## Manual y Detección

**Qué hace.** Cada dispositivo o grupo tiene un modo para las horas sin horario:

- **Manual:** la luz cambia solo cuando la prendés o la apagás vos (el interruptor de la página, el
  botón del dispositivo, un control remoto, una escena).
- **Detección:** el movimiento la prende y se apaga sola cuando pasan unos minutos sin movimiento
  (ver [Minutos de Detección](#deteccion)). En Detección el interruptor no hace nada: en su lugar
  aparece el botón **Auto**. Una orden de prender o apagar se ignora y el dispositivo lo indica con
  dos destellos del LED de estado.

Bombas y portones no tienen Detección: siempre están en Manual.

**Cómo se configura.** En Casa, elegí **Manual** o **Detección** en la tarjeta del grupo o en la
fila del dispositivo. También se cambia sosteniendo 3 segundos el botón del dispositivo o con un
botón del control remoto. Cambiar el modo nunca prende ni apaga la luz. Tocá **Auto** para pasar a
Manual.

<a id="escenas"></a>
## Escenas

**Qué hace.** Una escena es una lista de grupos y dispositivos, cada uno con **Prender** o
**Apagar**. Tocarla es como apretar el botón de cada uno, con las mismas reglas: en Manual se
cumple; en Detección se ignora (la página lo avisa); dentro de un horario o de una simulación se
cumple y la cancela hasta que termine. No cambian modos ni horarios.

**Cómo se configura.** Las escenas se tocan en Casa, en la fila de arriba. Se arman en **Escenas**:
**Nueva escena**, una plantilla (Noche, Cine) o en blanco, el nombre, el ícono y los destinos. Si un
destino deja de valer (por ejemplo, una lámpara suelta entra a un grupo), al tocarla se saltea y la
página pide editarla. Hasta 8 escenas, contando Apagar todo, de hasta 12 destinos. Se guardan en
todos los dispositivos de la casa.

<a id="apagartodo"></a>
## Apagar todo

**Qué hace.** Es una escena que ya viene armada: apaga todas las lámparas de la casa, también las
que agregues después. Sigue la misma regla que el interruptor: lo que está en Detección no se toca.
Enchufes, ventiladores, calefactores y otros equipos no vienen incluidos; los portones, nunca.

**Cómo se configura.** En **Escenas**, tocá **Editar** en Apagar todo. Sacá lo que no quieras apagar
(por ejemplo, el pasillo) o sumá otros equipos (por ejemplo, el calefactor). No se puede borrar ni
renombrar.

<a id="mevoy"></a>
## Me voy y Llegué

**Qué hace.** **Me voy** apaga lo mismo que [Apagar todo](#apagartodo) y deja la casa **ausente**:
mientras tanto, los sensores no prenden luces en ningún dispositivo (así el gato no prende el
pasillo). Las luces en Detección se apagan y siguen en Detección, sin hacerle caso al sensor. Los
horarios siguen, la Simulación sigue si está activa y lo que está simulando no se toca. La casa
ausente sobrevive a un corte de luz.

**Cómo se configura.** Tocá **Me voy** en Casa al salir. Al volver, la casa deja de estar ausente con
cualquiera de estas: **Llegué** en la página, el botón de cualquier dispositivo o cualquier botón
aprendido del control remoto. Llegué no prende nada: solo vuelve a encender los sensores.

<a id="sumar"></a>
## Sumar un dispositivo

**Qué hace.** Los dispositivos de una casa se ven juntos en Casa, se mandan órdenes entre sí y
comparten grupos, escenas, horarios, el precio del kWh y la clave de la casa.

**Cómo se configura.**

1. Enchufá el dispositivo nuevo y conectalo a tu Wi-Fi: con el celular, entrá a su red «Lumatica-…».
2. En su página tocá **Dejar listo para agregar**. Queda listo durante 2 minutos.
3. En la página de uno que ya está en la casa aparece **Encontramos un dispositivo nuevo**: tocá
   **Agregar**.

<a id="tipo"></a>
## Tipo de dispositivo

**Qué hace.** Dice qué hay conectado: lámpara, ventilador, enchufe, bomba o riego, calefactor,
portón u otro. Cambia el ícono, el texto (encendida o encendido) y lo que se puede hacer: bombas y
portones no usan Detección, solo las lámparas pueden simular presencia y los portones no entran en
escenas.

**Cómo se configura.** En **Ajustes › Este dispositivo › General**, o en Casa con el botón de los tres
puntos de cada dispositivo. En un grupo todos los dispositivos son del mismo tipo: para cambiarle el
tipo a uno, primero sacalo del grupo. Si una lámpara deja de serlo, se borran sus renglones de la
Simulación (la página avisa antes).

<a id="grupos"></a>
## Grupos

**Qué hace.** Un grupo maneja varios dispositivos del mismo tipo como si fueran uno: se prenden, se
apagan y cambian de modo juntos, y comparten los horarios, los minutos de Detección y lo que hacen
cuando vuelve la luz. Si un integrante ve movimiento, se prende todo el grupo.

**Cómo se configura.** En **Grupos**, tocá **Crear grupo**, elegí el tipo, el nombre y los
dispositivos. Cada dispositivo puede estar en un solo grupo. Para armar uno hacen falta al menos dos
dispositivos en la casa.

<a id="deteccion"></a>
## Minutos de Detección

**Qué hace.** En Detección, la luz se apaga sola cuando pasan estos minutos sin movimiento. Cada
movimiento vuelve a empezar la cuenta.

**Cómo se configura.** En **Ajustes › Este dispositivo › Detección**, o en el editor del grupo. De 1 a
120 minutos.

<a id="arranque"></a>
## Cuando vuelve la luz

**Qué hace.** Decide qué hace el dispositivo en Manual después de un corte de electricidad: **queda
como estaba** o **arranca apagado**. Dentro de un horario de Encendido se prende; en Detección (de un
horario o del modo normal) arranca apagado y lo prende el sensor. Las cancelaciones de horarios se
pierden con el corte.

**Cómo se configura.** En **Ajustes › Este dispositivo › General**, o en el editor del grupo.

<a id="usarhorarios"></a>
## Usar horarios

**Qué hace.** Activa o pausa todos los horarios de este dispositivo, o de su grupo si está en uno.
Pausados no se borran. La Simulación de presencia corre igual.

**Cómo se configura.** Con el interruptor en **Programar › Horarios** (tarjeta del dispositivo) o en
el editor del grupo. Apagarlo no toca la luz; activarlo puede preguntar si aplicar ya un horario que
está corriendo (ver [Aplicar ahora](#aplicar)).

<a id="horarios"></a>
## Horarios

**Qué hace.** Cada horario dice cuándo un dispositivo o un grupo está **Encendido** (la luz prendida)
o en **Detección**. Fuera de los horarios sigue su modo normal (Manual o Detección). Cuando empieza o
termina un horario: si pasa a Encendido se prende, si pasa a Manual se apaga y si pasa a Detección
queda como está y desde ahí manda el sensor. Si lo prendés o apagás a mano durante un horario, el
horario se cancela: queda en Manual hasta que termine.

**Cómo se configura.** En **Programar › Horarios**, tocá **Agregar horario** y elegí para quién, los
días, desde, hasta y la acción; después tocá **Guardar**. Un horario puede cruzar la medianoche (los
días marcados son los días en que empieza). Los horarios de un mismo destino no se pueden superponer.
Hasta 16. Necesitan la [hora del dispositivo](#hora).

<a id="aplicar"></a>
## Aplicar ahora o desde la próxima vez

**Qué hace.** Si cambiás, pausás o borrás un horario (o un renglón de la Simulación) que está
corriendo y eso cambiaría la luz, la página pregunta qué hacer con el efecto a la vista. Si no
cambia la luz, no pregunta.

**Cómo se configura.**

- **Aplicar ahora:** hace el cambio ya, como si el horario empezara o terminara en ese momento.
- **Desde la próxima vez:** hasta el final del tramo de hoy sigue lo de antes; después manda lo
  nuevo. Esta elección no sobrevive a un corte de luz: tras un corte manda lo nuevo.

<a id="simulacion"></a>
## Simulación de presencia

**Qué hace.** Mientras viajás, las lámparas elegidas se prenden y se apagan al azar, para que parezca
que hay alguien. En las horas de su renglón ignoran sus horarios (que no se borran y vuelven al
apagar la Simulación); el resto del día siguen su modo. Prender o apagar a mano una luz que simula
la cancela hasta el final del renglón. «Me voy» no toca lo que está simulando.

**Cómo se configura.** En **Programar › Simulación**, activala con el interruptor. **Desde** y
**Hasta** son opcionales: sin Desde empieza al activarla; con Desde en el futuro queda programada;
Hasta incluye ese día; sin Hasta sigue hasta que la apagues. Activarla o apagarla a mano no toca la
luz. Necesita el reloj del dispositivo. En Casa se ve un aviso con un botón para apagarla.

<a id="renglones"></a>
## Renglones de la Simulación

**Qué hace.** Cada renglón dice qué lámpara o grupo de lámparas simula, qué días y en qué horario.
La luz empieza prendida y alterna: prendida de 20 a 60 minutos y apagada de 10 a 30. Cada destino
tiene su propio patrón, así no cambia toda la casa a la vez.

**Cómo se configura.** Tocá **Agregar renglón**, o **Usar la propuesta**: todas las lámparas, todos
los días, de 19:00 a 00:30. Después tocá **Guardar**. Dos renglones del mismo destino no se pueden
superponer. Hasta 8 renglones, aparte de los horarios.

<a id="hora"></a>
## Hora del dispositivo

**Qué hace.** Los horarios y la Simulación necesitan saber la hora, que guarda el reloj del
dispositivo. Un dispositivo sin reloj guarda los horarios, pero no los corre hasta que se le instale
uno. En un grupo, un integrante sin reloj sigue lo que hace el resto.

**Cómo se configura.** Elegí tu país en **Ajustes › Este dispositivo › Hora** (si no está, elegí la
diferencia con la hora universal; todavía no cambia solo al horario de verano). Si la hora está mal,
tocá **Poner en hora con este celular** en Programar.

<a id="consumo"></a>
## Consumo

**Qué hace.** Muestra los watts de ahora, lo gastado hoy, en el mes y en total, y gráficos de las
últimas 48 horas y los últimos 60 días. En una casa suma lo que miden todos. Hace falta el medidor
de consumo, que se puede instalar en cualquier dispositivo Lumatica. Sin hora cuenta el total, pero
no el historial.

**Cómo se configura.** No hay que configurar nada. Con el [precio del kWh](#precio) muestra también
el costo de hoy y del mes. Para ajustar la medida, ver [Medición](#medicion) y [Calibrar](#calibrar).

<a id="precio"></a>
## Precio del kWh

**Qué hace.** Sirve para mostrar cuánto cuesta lo que gastás. Es uno solo para toda la casa.

**Cómo se configura.** En **Consumo**, escribí los pesos por kWh con impuestos incluidos (salen de tu
factura) y tocá **Guardar**. Se copia a todos los dispositivos de la casa. Con 0 no se muestran
pesos.

<a id="medicion"></a>
## Medición de este equipo

**Qué hace.** El medidor mide corriente; la tensión de la red y el factor de potencia se usan para
pasarla a watts.

**Cómo se configura.** En **Consumo › Medición de este equipo**: la tensión de tu red (220 V en
Argentina) y el factor de potencia de lo que está conectado (cerca de 0,9 en lámparas LED; 1 en una
incandescente). Tocá **Guardar**.

<a id="calibrar"></a>
## Calibrar

**Qué hace.** Ajusta el medidor para que los watts coincidan con una carga conocida.

**Cómo se configura.** En **Consumo › Medición de este equipo**, dejá prendida una sola carga de watts
conocidos, escribí cuántos tiene y tocá **Calibrar**. Usá el factor de potencia de esa carga (1 para
una lámpara incandescente).

<a id="luces"></a>
## Modo noche

**Qué hace.** Apaga los LEDs de estado del dispositivo para que no molesten de noche. No cambia la luz.

**Cómo se configura.** En **Ajustes › Este dispositivo › Luces del equipo**, activá **Modo noche** y
tocá **Guardar**.

<a id="desvincular"></a>
## Desvincular de la casa

**Qué hace.** El dispositivo sale de la casa: deja de mandar y recibir órdenes de los demás y sale de
sus grupos. Sigue andando solo, con su Wi-Fi y su contraseña.

**Cómo se configura.** En **Ajustes › Este dispositivo › Reiniciar, restaurar o desvincular**, tocá
**Desvincular**. Para volver a sumarlo, ver [Sumar un dispositivo](#sumar).

<a id="fabrica"></a>
## Restaurar a fábrica

**Qué hace.** Borra el Wi-Fi, la contraseña, el nombre y los ajustes, y saca el dispositivo de tu casa,
de sus grupos y de sus escenas. No se puede deshacer.

**Cómo se configura.** En **Ajustes › Este dispositivo › Reiniciar, restaurar o desvincular**, tocá
**Restaurar**. Después conectate a su red «Lumatica-…» para configurarlo de nuevo.

<a id="wifi"></a>
## Conexión Wi-Fi

**Qué hace.** Muestra a qué red está conectado el dispositivo, su dirección IP, la señal y su nombre en
la red. Si no puede conectarse, dice por qué (clave incorrecta, red que no aparece, señal débil).
Solo usa redes de 2,4 GHz.

**Cómo se configura.** Para entrar desde el celular escribí la IP (http://…) y guardala como favorito.
En Android el nombre *.local* no funciona.

<a id="cambiarred"></a>
## Cambiar de red

**Qué hace.** Conecta el dispositivo a otro Wi-Fi, por ejemplo si cambiaste el router o su clave.

**Cómo se configura.** En **Ajustes › Red Wi-Fi**, tocá **Buscar redes**, elegí la tuya (o escribí el
nombre a mano) y la clave, y tocá **Conectar**. Al conectar, la página muestra la dirección nueva del
dispositivo: anotala.

<a id="ipfija"></a>
## IP fija

**Qué hace.** Normalmente el router le da al dispositivo una dirección (DHCP), que puede cambiar. Con
IP fija la dirección es siempre la misma.

**Cómo se configura.** En **Ajustes › Red Wi-Fi › Cambiar de red › Avanzado**, apagá **IP automática** y
completá la IP, la máscara, la puerta de enlace y el DNS de tu red.

<a id="ap"></a>
## Punto de acceso propio

**Qué hace.** Si el dispositivo no puede conectarse al Wi-Fi, a los 30 segundos abre su propia red para
que puedas entrar y arreglarlo. También se abre durante 10 minutos con tres toques en el botón SW2 de
la placa o, si la lámpara queda alta y no llegás al botón, si apagás y prendés la llave de luz 3 veces
seguidas (menos de 5 s prendida cada vez). Los reinicios por actualización o desde **Reiniciar** no
cuentan, y nunca se borra nada: solo se abre la red.

**Cómo se configura.** Conectá el celular a esa red con su clave y abrí 192.168.4.1. Para cambiar la
clave, escribila en **Ajustes › Red Wi-Fi › Punto de acceso propio** (8 caracteres o más) y tocá
**Guardar clave**.

<a id="controles"></a>
## Controles remotos

**Qué hace.** Un control remoto cualquiera (de la tele, del aire o un llavero) puede prender, apagar o
cambiar de modo un dispositivo o un grupo. Sirven controles infrarrojos y, en los dispositivos con
receptor, de 433 MHz. En una casa, el botón lo aprende cualquier dispositivo con receptor. Los
controles no tienen clave: no uses uno sin código variable para un portón.

**Cómo se configura.** En **Ajustes › Controles remotos**, tocá **Aprender** y apretá el botón del
control apuntando a un dispositivo. Después elegí el nombre, la [acción](#controlaccion) y para quién,
y tocá **Guardar**.

<a id="controlaccion"></a>
## Acción del botón

**Qué hace.** **Prender o apagar** (alternar) prende si está apagado y apaga si está prendido. También
puede solo **Prender**, solo **Apagar**, o **Pasar a Manual** o **Pasar a Detección**. Prender y apagar
siguen las mismas reglas que el interruptor.

**Cómo se configura.** Elegí la acción y, en **Para**, el dispositivo o el grupo. Cualquier botón
aprendido también termina «Me voy» (ver [Me voy y Llegué](#mevoy)).

<a id="actualizaciones"></a>
## Actualizaciones

**Qué hace.** Compara la versión de cada dispositivo con la última publicada por Lumatica para su
placa. Para consultarla, el celular o la PC necesita Internet; el dispositivo no.

**Cómo se configura.** En **Ajustes › Actualizaciones**, tocá **Actualizar** en cada uno o **Actualizar
todas**. Cada dispositivo se reinicia solo en un minuto con la luz como estaba (al reiniciar parpadea un
instante); se actualizan de a uno. Si la versión nueva no arranca, vuelve con la anterior.

<a id="archivo"></a>
## Instalar desde un archivo

**Qué hace.** Para el servicio técnico: instala en este dispositivo un firmware *.bin* firmado por
Lumatica, sin usar Internet. Un archivo sin firma se rechaza.
Tiene que ser el archivo de esta placa: el de otra placa se rechaza, y un *.bin.gz* tampoco se acepta.

**Cómo se configura.** Aparece con el [Modo técnico](#tecnico) activo. En **Ajustes ›
Actualizaciones**, elegí el archivo y tocá **Instalar archivo**.

<a id="acceso"></a>
## Usuario y contraseña

**Qué hace.** Protegen la página de este dispositivo. Cada dispositivo tiene la suya. La primera vez se
pide elegir una contraseña propia, porque la de fábrica la conoce cualquiera.

**Cómo se configura.** En **Ajustes › Seguridad › Acceso a esta web**, escribí la contraseña actual y la
nueva dos veces (8 caracteres o más) y tocá **Guardar**. El dispositivo se reinicia y hay que volver a
entrar.

<a id="clavecasa"></a>
## Clave de la casa

**Qué hace.** Tus dispositivos comparten una clave secreta y solo obedecen órdenes firmadas con ella,
así un equipo ajeno no puede manejarlos.

**Cómo se configura.** En **Ajustes › Seguridad**, tocá **Cambiar la clave**. Se reparte a todos los
conectados en unos segundos. Los apagados o sin conexión quedan afuera y hay que agregarlos de nuevo.

<a id="tema"></a>
## Tema

**Qué hace.** Elige colores claros u oscuros para la página. **Automático** sigue lo que tenga elegido
el celular o la PC.

**Cómo se configura.** En **Ajustes › Apariencia**. Se guarda en este navegador: no cambia el
dispositivo.

<a id="tecnico"></a>
## Modo técnico

**Qué hace.** Muestra datos para el servicio técnico: IP, placa, versión y señal en Casa, el diagnóstico
del dispositivo y la instalación desde un archivo.

**Cómo se configura.** En **Ajustes › Apariencia**. Se guarda en este navegador, no en el dispositivo.

<a id="c6pantalla"></a>
## C6 con pantalla

**Qué hace.** La ESP32-C6-LCD-1.47 muestra en su pantalla la casa, los datos de esta lámpara y un aviso
cuando un dispositivo queda sin conexión. No lleva los LEDs de estado del frente: lo que indicaban se
ve en la pantalla. No pongas una tarjeta microSD en la ranura: usa los mismos pines que el reloj y el
medidor.

**Cómo se usa.**

- **SW1:** un toque prende y apaga la luz; sostenido 3 segundos cambia entre Manual y Detección. Igual que
  en las otras placas.
- **SW2, un toque:** cambia de pantalla (la casa o esta lámpara). En el aviso, lo oculta.
- **SW2, tres toques:** abre la [red propia](#ap) durante 10 minutos.
- **SW2 sostenido:** a los 10 segundos la pantalla pide soltar y vuelve a fábrica.
- **Botón BOOT de la placa:** hace lo mismo que SW2. No lo mantengas apretado al enchufarla: entra en modo de carga por USB (soltalo y volvé a enchufar).
