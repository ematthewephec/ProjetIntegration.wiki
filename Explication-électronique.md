## Premier Schéma électronique

![lcd](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/shema_elec1.png)

* Ce schéma permet de connecter l'écran LCD avec l'Arduino ce qui nous permet d'afficher les ressources de l'ordinateur les plus importantes.
* Voici les connectiques à effectuer :


| Arduino | Ecran |
| ------------- | ------------- |
| 5V | VCC |
| GND | GND |
| PIN 12 | RS |
| PIN 11 | E |
| PIN 5 | DB4 |
| PIN 4 | DB5 |
| PIN 3 | DB6 |
| PIN 2 | DB7 |
| 5V | LED |
| GND | LED |

* Le potentiomètre dans le circuit permet de régler la luminosité de l'écran et la résistance permet de protéger la led de ce dernier.

## Second Schéma électronique

![bouton poussoir](https://github.com/ematthewephec/ProjetIntegration/blob/main/photos/shema_elec2.png)

* Ce schéma permet d'ajouter un bouton poussoir au circuit électronique afin de pouvoir changer les informations affichées à l'écran.
* Lorsque l'on appuie sur le bouton cela envoie un courant dans la PIN 7.