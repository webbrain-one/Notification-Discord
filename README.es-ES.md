

# Notificaciones Discord
Hay 2 scripts: el primero es para saber cuándo un streamer está en línea y el segundo es para saber el último video de cualquier YouTuber. Estos 2 scripts envían notificaciones a un canal específico de un servidor de Discord mediante Webhooks.

## Requisitos:
- Discord.py: encuentra la documentación [aquí](https://discordpy.readthedocs.io/en/latest/index.html). Comando de instalación: ```python3 -m pip install -U discord.py```
- phue: encuentra el [proyecto en GitHub](https://github.com/studioimaginaire/phue). Comando de instalación: ```sudo pip install phue```
- necesitas crear un webhook en un canal de tu servidor de Discord. Cuando vayas a generar un nuevo webhook, obtendrás una URL para llamar al webhook que se parecerá a https://discordapp.com/api/webhooks/999999999999999999/XXXXXXXXXXXXXXXXXXXX. La parte de 9 se refiere a la variable WEBHOOK_ID y la parte de X se refiere a la variable WEBHOOK_TOKEN.

## Twitch
Es un programa que te notifica cuando un streamer específico está en línea.  
Te enviará un mensaje en tu canal de Discord y encenderá tus luces Philips Hue en un color específico.  
Con la nueva API de Twitch, necesitamos encontrar el ID del canal.

### Funciones:
#### Check_user:
Esta función comprueba si el streamer específico está en línea o no. 
Esta función devuelve 4 números diferentes:  
* 0: en línea
* 1: desconectado
* 2: no encontrado
* 3: error

#### Recup_from_twitch:
Esta función te permite recuperar la diversa información que deseas mostrar más tarde.  
En este proyecto, recuperamos el título de la transmisión en vivo y también el juego.  

## Youtube
Este script envía una notificación cuando se ha publicado un nuevo video en YouTube.  
Necesitas una clave API de la [Google Console](https://console.developers.google.com/), añade a la biblioteca de la API la YouTube Data API v3.  
Y el ID del YouTuber, lo encuentras en la URL del canal. (por ejemplo, https://www.youtube.com/channel/UCgijyWr61vIBPN-9ILflszA, el id es UCgijyWr61vIBPN-9ILflszA)

## Contacto
contact[at]lapinfo[dot]fr
