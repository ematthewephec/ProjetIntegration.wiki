## Stockage des utilisations PC

En ce qui concerne le stockages des informations sur l'utilisation de l'ordinateur (ram, cpu, speed test) nous avons deux choix qui s'offre à nous.

D'un côté `Graphite`, qui permet de stocker nos données dans une base de données dite "Time series database" (Base de données de séries chronologiques) et d'ensuite pouvoir les afficher sur des graphiques personnalisés.

Cependant, aucun d'entre nous ne connais ou n'a déjà utilisé cette outil donc cela risque d'être complexe et fastidieux à comprendre et mettre en place.

C'est pour cela que nous avons trouvé une alternative qui est `InfluxDB`, qui est également un système de gestion de base de données orientée séries temporelles. Il est très souvent utilisé car il est extrêmement rapide en écriture.

* https://graphiteapp.org/

* https://www.influxdata.com/