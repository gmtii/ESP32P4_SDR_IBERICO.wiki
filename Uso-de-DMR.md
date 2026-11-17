|  |
| --- |
| **GUÍA DE OPERACIÓN Y PUESTA EN MARCHA**  **Manual de uso de DMR en MUYAYO**  Actualizado a 17 de noviembre de 2026 • Configuración de TX, calibración de Uplink Timing y prueba Parrot |

|  |
| --- |
| **REQUISITO PREVIO:** Si no tienes DMR ID, ve al final del documento (Nota 1). Si ya dispones de él, prosigue con los pasos.  **Nota de versión:** El offset de split de repetidor y/u otras configuraciones pueden cambiar en versiones posteriores. |

**1. Activar TX**

**Ruta de menú: MENÚ SETTINGS > TX**

**▸ Activar TX** (situar TX ENABLE en ON).
<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/17442296-3b76-4f57-a7d7-cbd542b3deb3" />


Figura 1. Activación de TX ENABLE en el menú SETTINGS > TX.

▸ Ajustar Potencia TX según necesidades mediante el deslizador TX POWER.

<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/22261614-8c79-4321-9bac-1fa2ff159c98" />


Figura 2. Ajuste del nivel de potencia de transmisión (TX POWER).

2. Calibrar el Timing del Uplink (Nota 2)

Ruta de menú: MENÚ SETTINGS > DMR

▸ Activar DMR pulsando sobre el botón superior DMR.

<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/b8fb45d7-e7be-41a8-9dd2-74a0f814715e" />


Figura 3. Activación del modo DMR y aviso de Uplink Timing sin calibrar.

Lo primero que notamos es que hace falta calibrar el Timing del Uplink (Nota 2). Para ello será preciso realizar una transmisión simplex DMR:

▸ Configurar llamada simplex: Introducir DMR ID (MY ID), definir un ID de destino (TO ID), y marcar SIMPLEX y PRIVATE.



Figura 4. Parámetros configurados para transmisión simplex privada de calibración.

▸ Realizar transmisión de prueba: Pasar a la pantalla principal y apretar PTT un momento.

<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/3d4db9f3-5930-4af6-a50b-08fa8368e6af" />

Figura 5. Pantalla principal en modo DMR simplex durante la pulsación de PTT.

▸ Verificar calibración: Al regresar a MENÚ SETTINGS > DMR veremos que ya hay un valor medido de Uplink Timing.

<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/fb0e1de7-72c0-4c29-85b7-b794f7f98d9a" />


Figura 6. Confirmación del valor calibrado de Uplink Timing.

3. Prueba de transmisión y modulación contra un PARROT

El servicio PARROT actúa como un loro repetidor (eco) que devuelve tu propia transmisión para verificar audio y enlace.

▸ Configurar parámetros de repetidor: Marcar REPEATER, GROUP (o PRIVATE según red; ver Nota 3) y TS2.

▸ Seleccionar destino PARROT: Introducir el TG 9990 (Nota 3) (o TG 208997, TG 234997).

<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/3a3bf63f-8f61-451f-9e0c-d0c280933fd8" />

Figura 7. Configuración de llamada al servicio Parrot (9990) en modo Repeater y TS2.

▸ Transmitir y esperar el eco: Pulsar en el TG lo fija (fixed). Si no funciona, revisar los pasos anteriores.

<img width="1024" height="600" alt="image" src="https://github.com/user-attachments/assets/c227248f-2915-4dab-998c-4d69a1c97085" />

Figura 8. Pantalla principal operando en repetidor con recepción de respuesta del Parrot.

ANEXO DE NOTAS TÉCNICAS Y REFERENCIA

Nota 1 — Cómo solicitar tu DMR ID

Para solicitar una identificación DMR ID (necesaria para operar en redes de radio digital como BrandMeister), debes registrarte y verificar tu licencia de radioaficionado en la plataforma oficial RadioID.net.

Pasos para solicitar tu DMR ID:

1. Crear una cuenta: Entra en el formulario de registro en RadioID, acepta los términos, completa la verificación anti-spam (reCAPTCHA) e introduce tu dirección de correo electrónico.

2. Confirmar el correo: Recibirás un enlace de verificación en tu bandeja de entrada; haz clic en él para validar tu cuenta.

3. Completar datos y licencia: Inicia sesión con tus datos, introduce tu indicativo (callsign) y los datos personales/regionales solicitados.

4. Adjuntar la licencia: Sube una copia digitalizada (foto o escaneo en formato JPG/PDF) de tu licencia u autorización oficial de radioaficionado vigente.

5. Esperar la validación: Los administradores verificarán tu documento y te lo confirmarán por correo electrónico. Después recibirás un correo electrónico confirmando la asignación de tu número DMR ID único asociado a tu indicativo que podrás consultar en su web.

Nota 2 — ¿Qué es el Uplink Timing (temporización de enlace ascendente)?

En DMR (que utiliza tecnología TDMA de 2 ranuras o Time Slots), la frecuencia se divide en ventanas de tiempo muy estrictas de 30 milisegundos cada una:

Slot 1 (TS1)	30 ms
Slot 2 (TS2)	30 ms
Cuando pulsas el PTT para transmitir hacia el repetidor (Uplink), tu equipo no transmite de forma continua, sino que envía ráfagas de datos encajadas exactamente dentro de los 30 ms que le corresponden.

El Uplink Timing es el ajuste de precisión temporal que asegura que tus ráfagas lleguen al repetidor justo en el centro de su ventana de recepción (dejando un margen de guarda de unos 1,5 ms entre ráfagas para compensar el retardo de propagación por distancia). Si esa sincronización falla, tu señal pisa la otra ranura y el repetidor descarta la transmisión.

Nota 3 — ¿Seguro que en España EA el PARROT para DMR es TG 9990?

Sí, en la red BrandMeister EA (España) el Parrot oficial es el 9990, tal como figura en el listado de TalkGroups atribuidos a BrandMeister EA. No obstante, existen detalles técnicos que suelen causar confusión al configurarlo:

• Llamada Privada vs. Llamada de Grupo: En BrandMeister, el 9990 no es técnicamente un Talk Group (llamada de grupo), sino un ID de servicio que requiere Llamada Privada (Private Call). Si lo programas como Group Call, muchos repetidores lo ignorarán y no te devolverán el audio.

• El Parrot específico por país (xxx997): La arquitectura global de BrandMeister también soporta el formato MCC + 997 (en el caso de España, el 214997 en llamada privada) para apuntar directamente al servidor maestro de ese país. Sin embargo, en EA se estandarizó el uso global del 9990.

• Excepción en la red DMR+ / IPSC2: Si el repetidor de tu zona no está conectado a BrandMeister sino a la red DMR+ (IPSC2-EA), el Parrot suele funcionar en el TG 9990 (llamada privada) o en el TG 9999 (llamada de grupo), dependiendo del reflector al que esté enlazado.

Nota 4 — Los Talkgroups (TG) de España en la red BrandMeister

Los Talkgroups (TG) de España en la red BrandMeister comienzan por el prefijo 214 y se estructuran según su alcance geográfico (nacional, regional y provincial). En repetidores con dos ranuras de tiempo (Time Slots), el TS 1 se reserva habitualmente para el tráfico nacional e internacional, mientras que el TS 2 se utiliza para el tráfico regional, provincial y local.

1. Talkgroups Principales y de Servicio

• TG 214 (Nacional España): Canal principal de llamada y encuentro para toda España. Se opera por norma en el Slot 1.

• TG 214112 (Emergencias EA): Canal dedicado a comunicaciones de emergencia a nivel nacional en el Slot 2.

• TG 214999 (APRS / Datos): Utilizado para el envío de tramas de posicionamiento GPS hacia la red APRS.

• TG 914 (Idioma Español): Grupo internacional de habla hispana que conecta estaciones de España e Hispanoamérica (Slot 1).

• TG 9990 (Parrot / Loro): Eco de prueba para verificar el audio propio (se configura siempre como llamada privada).

• TG 4000 (Desconexión): Comando estándar para desvincular un Talkgroup dinámico activo en un repetidor o hotspot.

2. Talkgroups Regionales (Distritos EA1 - EA9 — Slot 2)

• TG 2141 (EA1): Galicia, Asturias, Cantabria, Castilla y León, La Rioja.

• TG 2142 (EA2): País Vasco, Navarra, Aragón.

• TG 2143 (EA3): Cataluña.

• TG 2144 (EA4): Madrid, Castilla-La Mancha, Extremadura.

• TG 2145 (EA5): Comunidad Valenciana, Región de Murcia.

• TG 2146 (EA6): Islas Baleares.

• TG 2147 (EA7): Andalucía.

• TG 2148 (EA8): Islas Canarias.

• TG 2149 (EA9): Ceuta y Melilla.

3. Listado completo de TG's atribuidos a BrandMeister EA (Actualización 5/10/2025)

Cada provincia y ciudad autónoma cuenta con su propio grupo en el Slot 2, formado por el prefijo 214 seguido de los dos primeros dígitos de su código postal (del 01 al 52):


| **TG** | **NOMBRE** | **SLOT RECOMENDADO** |
| --- | --- | --- |
| **213** | Principado de Andorra | 1 |
| **214** | Nacional EA | 1 |
| **2140** | Open Bridge | 2 |
| **2141** | Regional EA1 | 2 |
| **2142** | Regional EA2 | 2 |
| **2143** | Regional EA3 | 2 |
| **2144** | Regional EA4 | 2 |
| **2145** | Regional EA5 | 2 |
| **2146** | Regional EA6 | 2 |
| **2147** | Regional EA7 | 2 |
| **2148** | Regional EA8 | 2 |
| **2149** | Regional EA9 | 2 |
| **21401** | Provincial Araba | 2 |
| **21402** | Provincial Albacete | 2 |
| **21403** | Provincial Alicante | 2 |
| **21404** | Provincial Almería | 2 |
| **21405** | Provincial Ávila | 2 |
| **21406** | Provincial Badajoz | 2 |
| **21407** | Provincial Illes Balears | 2 |
| **21408** | Provincial Barcelona | 2 |
| **21409** | Provincial Burgos | 2 |
| **21410** | Provincial Cáceres | 2 |
| **21411** | Provincial Cádiz | 2 |
| **21412** | Provincial Castellón | 2 |
| **21413** | Provincial Ciudad Real | 2 |
| **21414** | Provincial Córdoba | 2 |
| **21415** | Provincial Coruña | 2 |
| **21416** | Provincial Cuenca | 2 |
| **21417** | Provincial Girona | 2 |
| **21418** | Provincial Granada | 2 |
| **21419** | Provincial Guadalajara | 2 |
| **21420** | Provincial Gipuzkoa | 2 |
| **21421** | Provincial Huelva | 2 |
| **21422** | Provincial Huesca | 2 |
| **21423** | Provincial Jaén | 2 |
| **21424** | Provincial León | 2 |
| **21425** | Provincial Lleida | 2 |
| **21426** | Provincial La Rioja | 2 |
| **21427** | Provincial Lugo | 2 |
| **21428** | Provincial Madrid | 2 |
| **21429** | Provincial Málaga | 2 |
| **21430** | Provincial Murcia | 2 |
| **21431** | Provincial Navarra | 2 |
| **21432** | Provincial Ourense | 2 |
| **21433** | Provincial Asturias | 2 |
| **21434** | Provincial Palencia | 2 |
| **21435** | Provincial Las Palmas de G.C. | 2 |
| **21436** | Provincial Pontevedra | 2 |
| **21437** | Provincial Salamanca | 2 |
| **21438** | Provincial S.C. de Tenerife | 2 |
| **21439** | Provincial Cantabria | 2 |
| **21440** | Provincial Segovia | 2 |
| **21441** | Provincial Sevilla | 2 |
| **21442** | Provincial Soria | 2 |
| **21443** | Provincial Tarragona | 2 |
| **21444** | Provincial Teruel | 2 |
| **21445** | Provincial Toledo | 2 |
| **21446** | Provincial Valencia | 2 |
| **21447** | Provincial Valladolid | 2 |
| **21448** | Provincial Bizkaia | 2 |
| **21449** | Provincial Zamora | 2 |
| **21450** | Provincial Zaragoza | 2 |
| **21451** | Provincial Ceuta | 2 |
| **21452** | Provincial Melilla | 2 |
| **21460** | BM-CAT | 2 |
| **21461** | Multimodo | 2 |
| **21462** | Técnico | 2 |
| **21463** | TG de uso libre | 2 |
| **21464** | TG de uso libre | 2 |
| **21465** | TG de uso libre | 2 |
| **21466** | TG de uso libre | 2 |
| **21467** | TG de uso libre | 2 |
| **21468** | Multimodo | 2 |
| **21469** | Los Jóvenes | 2 |
| **21470** | TG de uso libre | 2 |
| **21471** | TG de uso libre | 2 |
| **21477** | Montaña | 2 |
| **21482** | Tetra Gateway | 2 |
| **214001** | Andalucía | 2 |
| **214002** | Aragón | 2 |
| **214003** | Principado de Asturias | 2 |
| **214004** | Illes Balears | 2 |
| **214005** | Islas Canarias | 2 |
| **214006** | Cantabria | 2 |
| **214007** | Castilla y León | 2 |
| **214008** | Castilla – La Mancha | 2 |
| **214009** | Catalunya | 2 |
| **214010** | Comunitat Valenciana | 2 |
| **214011** | Extremadura | 2 |
| **214012** | Galicia | 2 |
| **214013** | Comunidad de Madrid | 2 |
| **214014** | Región de Murcia | 2 |
| **214015** | Comunidad Foral de Navarra | 2 |
| **214016** | Euskadi | 2 |
| **214017** | La Rioja | 2 |
| **214018** | Ciudad Autónoma de Ceuta | 2 |
| **214019** | Ciudad Autónoma de Melilla | 2 |
| **214112** | Emergencias | 2 |

*\*Otros grupos como el 8 Cluster, 9 Local, 9990 Parrot son de uso Global también incluido en EA. El 214999 está atribuido solo para APRS. El TG 4000 no es un grupo de voz, se utiliza como comando para desconexión a grupo.*