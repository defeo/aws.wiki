## Node.js et PHPMyAdmin en même temps sur Cloud9

La configuration des espace de travail Cloud9 ne permet pas d'avoir un
serveur Apache qui tourne en même temps qu'un serveur Node sur le
port 80. Ceci rend pénible l'utilisation de PHPMyAdmin en parallèle de
Node (il faut arrêter l'un pour lancer l'autre).

Il est possible de configurer l'espace de travail pour faire tourner
PHPMyAdmin (ou toute autre application) sur un port alternatif,
permettant ainsi d'utiliser les deux en parallèle. Suivre
[ces instructions](https://docs.c9.io/docs/multiple-ports#section-how-to-run-phpmyadmin-at-the-same-time-as-your-nodejs-ruby-on-rails-or-other-application).

## Contrôler l'état de Cloud9

Pour connaître l'état de fonctionnement des service de Cloud9 :
<https://status.c9.io/>.
