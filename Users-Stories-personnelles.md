# Charlier François

2. En tant qu'utilisateur je souhaite pourvoir voir les informations sur l'utilisations de mon processeur, ram ainsi qu'un speed test sur un écran annexe à mon moniteur principal.


***


Lorsque l'application est lancée sur l'ordinateur de l'utilisateur, cela envois les données de la ram, cpu et speed test via le port série vers le PIC. Lorsque celui-ci reçois des données, cela déclenche un flag et le PIC se mets alors à écouter les informations qu'il est en train de recevoir. Il va ensuite s'occuper de les stocker dans des variables pour finalement les afficher sur l'écran LCD.


### **Fonctionnalitée**

* **Récupération des données de la machine**

    Lorsque l'application est lancée, les données de l'ordinateur sont récupérées via les librairies python `psutil` ([lien](https://psutil.readthedocs.io/en/latest/)), `platform` ([lien](https://docs.python.org/3/library/platform.html)) mais également via la librairie 'speedtest-cli' ([lien](https://pypi.org/project/speedtest-cli/)).

* **Envois des données vers le PIC**

    Une fois récupérée, les données sont envoyées vers le micro-processeur PIC via le port série et cela grâce à la librairie 'pyserial' ([lien](https://pypi.org/project/pyserial/))

* **Réception des données par le PIC**

    Lors d'un flag, le PIC va lire les données qui lui sont transmise et les enregistrées dans des variables.

* **Affichage sur l'écran LCD**

    Une fois le flag levé et les données enregistrées dans des variables, cela va appelé une fonction qui va afficher les données sur l'écran LCD via la librairie 'LiquidCrystal' ([lien](https://www.arduino.cc/en/Reference/LiquidCrystal)).


# Everard Matthew

En tant qu'utilisateur je souhaite pouvoir modifier l'information affichée à l'écran à l'aide de bouton poussoir.


***

L'idée est d'avoir un bouton, éventuellement poussoir qui permettrait de changer facilement les informations à l'écran. Pour cela je compte intégrer cette fonction grâce au langage de programmation c.

Je compte également utiliser la librairie SimpleBoutton qui permet notamment lors d'une pression sur un bouton poussoir d'enclencher une fonction

Dans notre cas le bouton incrémente un chiffre qui sera au maximum le numéro de la dernière page. Ce numéro sera stocké dans une variable et pourra être réutilisé comme paramètres lors d'appel de la fonction afficher page 