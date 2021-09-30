# Description textuelle du projet 

Notre projet est constitué d'une part d'une application sur la machine du client et d’une autre part d’un site web

Notre application nous servira de relais entre le pc et le site web, il récupèrera toutes les resources lié au pc comme l’utilisation la ram, l’utilisation du CPU ou encore la bande passante. Notre site web nous permettra d’afficher toutes ses resources sous forme de graphiques. Lorsque l’application est lancée, elle enverra les informations de l'utilisation de la ram, cpu et gpu ainsi qu'un speed test vers la base de donnée distante. Il y a aussi la possibilité d’utiliser un petit moniteur externe pour afficher constamment les principales spéciales du pc (RAM, …). 



Relir ….

Ces informations sont alors récupérée par un PIC ([PIC18F458](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/pic.png)) qui VA S'occuper de les affiches sur un écran LCD ([écran](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/display.jpg)).

En parallèle de l'envois des données vers le PIC afin d'assurer un affichage externe à l'ordinateur, l'application doit également envoyer les données vers une base de donnée ou elles seront stockées.

Le stockage en base de donnée permet au client de revoir par le biais de graphique les informations récoltées pour un jour ou plage de temps qu'il aura sélectionné ([exemple](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/graphique.png)).



