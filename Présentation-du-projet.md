# Description textuelle du projet 

Notre projet est constitué d'une part d'une application sur la machine du client qui lorsqu'elle est lancée envois les informations de l'utilisation de la ram, cpu et gpu ainsi qu'un speed test vers le port COM.

Ces informations sont alors récupérée par un PIC ([PIC18F458](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/pic.png)) qui VA S'occuper de les affiches sur un écran LCD ([écran](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/display.jpg)).

En parallèle de l'envois des données vers le PIC afin d'assurer un affichage externe à l'ordinateur, l'application doit également envoyer les données vers une base de donnée ou elles seront stockées.

Le stockage en base de donnée permet au client de revoir par le biais de graphique les informations récoltées pour un jour ou plage de temps qu'il aura sélectionné ([exemple](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/graphique.png)).



