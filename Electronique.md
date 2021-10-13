# Comment intégrer de l'électronique à notre projet ? 

Dans un premier temps nous voulions utiliser un pic 18f458. en vue des complications pour trouver la puce à un prix raisonnable. nous avons choisi une autre option ,un Arduino car pour le pic nous avions 30€ de pic +20€ de frais de transports +21% de T.V.A + frais de douanes et taxe d'importation. 

l'Arduino était quand à lui disponible pour 16€ pièce. De plus, l'Arduino est disponible en livraison 24h. Le pic aurait mis environ 30 jours au minimum. Pour le pic nous aurions du prévoir une board usb pour la connecter au pc qui rajoute un cout de 30€ piece par prototype. Board pas nécessaire sur l'Arduino car le port Usb type B est present. Nous aurions pu utiliser le dernier Raspberry pi pico, mais comme il est sorti très récemment la documentation est peu existante  et après des test nous avions détecté des soucis de ports série avec la liaison micro USB sur ce raspberry. 

Nous voulons placer un écran relier a l'Arduino qui afficherait les données reçu en temps réel. Nous avons aussi rajouter un bouton de type poussoir afin de pouvoir naviguer entre les différentes informations.