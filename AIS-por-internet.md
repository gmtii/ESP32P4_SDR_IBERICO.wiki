# 1. Conseguir la clave en aisstream.io
Entra en https://aisstream.io/ y pulsa Sign In. Se entra con una cuenta de GitHub; si no tienes, créate una gratis en github.com.
Una vez dentro, ve a API Keys, en el menú superior o en tu panel.
Pulsa Create New API Key y copia la clave. Es una cadena larga de unos 40 caracteres, con letras y números.
No hay que pagar nada. Cada clave admite como mucho 3 conexiones a la vez.

# 2. Enviarla a la placa por el puerto serie
Conecta la placa por USB y abre un terminal serie, por ejemplo:

idf.py -p /dev/ttyACM0 monitor
También vale cualquier otro terminal serie (minicom, PuTTY…) que envíe Enter al final de la línea.
Escribe aiskey, un espacio, pega la clave y pulsa Enter:

aiskey 0123456789abcdef0123456789abcdef01234567
Debería responder:

aisstream.io key saved (40 chars): NET in the AIS panel uses it on its next connection
La clave queda guardada en la memoria de la placa, así que se conserva al reiniciar.
Otros comandos:

aiskey sin nada más muestra la clave guardada recortada (0123...4567 (40 chars)), para comprobar que está.
aiskey - borra la clave.
Si sale aiskey: 16 to 71 letters, digits, - or _, la clave se ha pegado mal: puede que falte un trozo o que se haya colado un carácter raro.

# 3. Usarla
La placa tiene que tener internet, por Ethernet o Wi-Fi.
Entra en DIG → AIS y pulsa el botón NET.
Los barcos que llegan por internet salen marcados con * y en color más apagado. Los que oye la radio tienen preferencia; de internet solo se completan los nombres que la radio aún no tenga.
La zona que se pide a aisstream.io es el alcance del radar ×1,2, o 25 millas náuticas si el radar está en AUTO. Conviene no ponerla muy grande, porque aisstream.io limita la cantidad de datos que manda a cada usuario.