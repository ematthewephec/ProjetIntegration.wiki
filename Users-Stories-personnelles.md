# Charlier François

US-2 : `Affichage sur un écran externe` : En tant qu'utilisateur je souhaite pouvoir voir les resources les plus important de mon pc (RAM, CPU, état du réseau).


***


Lorsque l'application est lancée sur l'ordinateur de l'utilisateur, cela envois les données de la ram, cpu et speed test via le port série vers le PIC. Lorsque celui-ci reçois des données, cela déclenche un flag et le PIC se mets alors à écouter les informations qu'il est en train de recevoir. Il va ensuite s'occuper de les afficher sur l'écran LCD.


### **Fonctionnalitée**

* **Récupération des données de la machine**

    Lorsque l'application est lancée, les données de l'ordinateur sont récupérées via les librairies python `psutil` ([lien](https://psutil.readthedocs.io/en/latest/)), `platform` ([lien](https://docs.python.org/3/library/platform.html)) mais également via la librairie 'speedtest-cli' ([lien](https://pypi.org/project/speedtest-cli/)).

* **Envois des données vers le PIC**

    Une fois récupérée, les données sont envoyées vers le micro-processeur PIC via le port série et cela grâce à la librairie 'pyserial' ([lien](https://pypi.org/project/pyserial/))

* **Réception des données par le PIC**

    Lors d'un flag, le PIC va lire les données qui lui sont transmise et les enregistrées dans des variables.

* **Affichage sur l'écran LCD**

    Une fois le flag levé et les données enregistrées dans des variables, cela va appelé une fonction qui va afficher les données sur l'écran LCD via la librairie 'LiquidCrystal' ([lien](https://www.arduino.cc/en/Reference/LiquidCrystal)).

### **Maquette**

![Shéma us2](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/us2_schema.png)

# Everard Matthew

En tant qu'utilisateur je souhaite pouvoir modifier l'information affichée à l'écran à l'aide de bouton poussoir.


***

L'idée est d'avoir un bouton, éventuellement poussoir qui permettrait de changer facilement les informations à l'écran. Pour cela je compte intégrer cette fonction grâce au langage de programmation c.

Je compte également utiliser la librairie SimpleBoutton qui permet notamment lors d'une pression sur un bouton poussoir d'enclencher une fonction

Dans notre cas le bouton incrémente un chiffre qui sera au maximum le numéro de la dernière page. Ce numéro sera stocké dans une variable et pourra être réutilisé comme paramètres lors d'appel de la fonction afficher page 

Vérification des données.
Un test unitaire vérifié que l’incrémentation ne dépasse pas le nombre de pages maximum 

Scenario 
L’user pousse sur un bouton et l’affichage change de page  
Exemple générique 
En tant que user je pousse sur le bouton afin de naviguer a Travers les pages 



# Bauchau Louis

- **US- 3** : `Rapport d’utilisation des ressources (Louis)`: En tant qu'utilisateur je souhaite obtenir des rapports d’utilisation de ressources de mes précédentes utilisations.

### description 

Cette User Storrie consiste en l'affichage d'un rapport global des ressources d'un pc sur une période données, ces ressources pouvant être choisis à partir d'un filtre. Ce rapport se trouvera dans l'onglet principale du site web et seras donc facilement accessible. le rapport peut s'atteler au maximum sur 10 jours. Il permet à l'utilisateur d'avoir un bon récapitulatif d'utilisation et peut aussi lui permettre de déceler certain problème.  

### **Fonctionnalitée**

* **affichage sur une période données**

    

* **utilisation de filtre**

   

* **(affichage multiple) **

### **Maquette**

 # Gabriel Cruz

**US- 5** : `Écran portable et connectivité USB (Gabrielle)`: En tant qu'utilisateur je souhaite que le produit soit transportable facilement et possède une connectivité USB.

## Description
Cette User Stories a deux objectifs. Premièrement, elle permettra à l'utilisateur de connecter le dispositif de contrôle de l'ordinateur à son propre ordinateur avec une connexion USB. Deuxièmement, il s'agit de permettre à l'utilisateur de transporter le dispositif n'importe où en toute sécurité et avec facilité.

### US5.1 - En tant qu'utilisateur, je voudrais connecter l'appareil de diagnostic à l'ordinateur à l'aide d'une connexion USB.

Il s'agit d'un élément majeur du projet car l'utilisateur ne pourra pas effectuer de tests de diagnostic sur son ordinateur si le dispositif n'est pas connecté. La capacité à détecter le périphérique USB dépend du système. Comme le projet est développé sous Windows, nous utiliserons soit Windows Management Instrumentation, soit une liaison python. [Link](https://stackoverflow.com/questions/47495206/how-to-detect-a-new-usb-device-is-connected-on-python)

### US 5.2 - En tant qu'utilisateur, j'aimerais pouvoir transporter l'appareil de diagnostic dans mon sac sans aucun problème.

Pouvoir transporter l'appareil sans câblage supplémentaire est une bonne chose mais nous devons également nous assurer qu'il ne se cassera pas ou ne fonctionnera pas mal après avoir été transporté à l'extérieur. Pour protéger l'appareil des éléments extérieurs, nous devons l'enfermer dans une coque de protection, fabriquée à partir de matériaux durables et respectueux de l'environnement. L'appareil doit également être suffisamment petit pour tenir dans un sac , afin de ne pas avoir de difficulté à le transporter.

## Validation

Afin de valider pleinement cette histoire d'utilisateur, certaines choses doivent se produire :


### Prérequis généraux
L'utilisateur doit disposer de :
* Un ordinateur de test avec le logiciel de diagnostic installé
* L'appareil de diagnostic

### US5.1 
* L'ordinateur doit être capable de détecter l'appareil.
* L'ordinateur doit s'assurer que l'appareil est connecté.
* L'appareil doit être capable de transmettre des données vers et depuis l'ordinateur.

### US5.2
* L'appareil de diagnostic doit être enfermé dans un boîtier de protection.
* L'appareil de diagnostic ne doit pas présenter de dysfonctionnement après une série de tests de résistance.
* L'appareil de diagnostic doit pouvoir se glisser dans n'importe quel sac ou poche.

