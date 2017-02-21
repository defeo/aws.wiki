Sont collectées ici les notes des enseignants sur les TDs du cours: on y trouve les passages délicats, les points de blocage fréquents, etc.

## HTML, CSS et formulaires

Il faut insister pour que les élèves séparent bien le style du contenu : pas de
mise en page avec `<table>`, et pas d'attributs de mise en page dans les
balises (pas de `align="center"`, pas de `border="1"`, pas de `style="..."`,
etc.). Tout le style dans une feuille css séparée et liée par la
balise `<link>`, ou à la limite une balise `<style>` dans l'entête du
document, s'ils sont vraiment trop perdus.

En cas de doute sur l'utilisation d'une balise ou d'un attribut, toujours se référer à MDN :

- https://developer.mozilla.org/en-US/docs/Web/HTML/Reference
- https://developer.mozilla.org/en-US/docs/Web/CSS

ou w3schools pour un regard plus rapide (mais toujours vérifier sur MDN
en cas de doute). C'est aux élèves de chercher tous seuls les solutions
en lisant les docs fournies, les enseignants ne sont là que pour leur expliquer
lorsqu'ils n'ont pas compris ce qu'ils ont lu. On insistera pour qu'ils
passent leur code au validateur, et on s'entraînera à reconnaître les
messages d'erreur.

Ceci n'est pas un cours de développement front-end : la mise en page
doit rester simple, on se moque de l'esthétique ; si les élèves s'efforcent
d'imiter un modèle de CV préparé en
cours de communication, il faut leur expliquer que le CV est
juste une excuse, et que le but du TD est de réviser les concepts
plus subtils de HTML/CSS. S'ils veulent se lancer dans des mises en
page compliquées (menu à gauche, plusieurs colonnes, etc.) libre à eux
s'ils savent faire, mais s'ils sont en retard il faut les encourager à avancer
dans le TD plutôt qu'à essayer toutes les couleurs et polices du
navigateur.

Pour les élèves qui auraient besoin d'un refresher sur HTML/CSS, MDN est une bonne
référence, et le
[cours de Openclassrooms](https://openclassrooms.com/courses/apprenez-a-creer-votre-site-web-avec-html5-et-css3)
est un grand classique très bien fait.

Puisqu'il s'agit du premier TD, toujours penser à essayer la plateforme de développement spécifiques du TD. Je t'encourage à essayer de le faire dans
l'environnement de travail C9, comme les élèves, car il vont
l'utiliser pour la première fois, et ils auront certainement des
questions dessus. Ça te permettra de repérer les blocages classiques.
Notamment, pour ce TD ils n'ont pas à appuyer sur le bouton "Run", car
ils ne développent pas de serveur, c'est le bouton "Preview" qu'ils
cherchent.


## Un simple jeu en JavaScript

1. Plusieurs élèves bloquent devant les règles de priorité de CSS. Par
exemple, dans http://codepen.io/defeo/pen/bgargg, ils ne comprennent
pas pourquoi le deuxième <li> n'a pas le fond vert, alors que le
troisième a le fond rouge. Prépare-toi à expliquer.

2. Une erreur classique c'est de faire les
document.createElement('td') une seule fois hors de la double boucle,
et plein de .appendChild() du même nœud dans la boucle. J'ai expliqué
ça ce matin, mais je m'attends à des récidives.

3. Beaucoup font confusion entre "tableaux" HTML (<table>) et tableaux
JavaScript (arrays). J'ai utilisé aujourd'hui le mot "listes" à la
place de "tableaux" pour JS, et expliqué en quoi c'est différent d'un
tableaux C. Je t'encourage à utiliser le même vocabulaire. Et
prépare-toi à souligner à nouveau la différence lorsqu'ils seront à la
question 2.4.

4. Il seront surpris par le

  var $ = document.querySelector.bind(document)

Explique que c'est juste un alias pour querySelector, rien de bien
mystérieux. S'ils veulent en savoir plus, encourage-les à me poser la
question au prochain cours.

5. Décourage l'utilisation de innerHTML. Sa seule utilisation
raisonnable, c'est pour vider une balise.

La solution du TD est dans mes codepens, et déjà linkée dans le forum.
Je bumperai le post du forum après le TD. Invite-les à suivre le
forum.

## Le réflecteur

C'est un des TDs les plus délicats de la série : ils ne sont pas
habitués à réfléchir en termes de client et de serveur, et beaucoup
ont du mal à suivre le flux des données entre navigateur et serveur.
Il faut bien les prendre par la main et leur expliquer les concepts
avec des exemples en dirigeant leur regard sur les détails
significatifs (regarder comment une action change l'adresse dans la
barre de l'URL, observer avec les outils du développeur, faire des
affichages dans la console du serveur ...).

D'un autre côté, c'est un TD plutôt court : les meilleurs finissent en
moins de 2h. Pour occuper le temps restant, encourage-les à reprendre
le TD (au moins le début) dans l'autre langage. Si même cela ne suffit
pas, ils peuvent regarder les leçons/TDs suivants.

On a repéré trois points de blocage quasiment universels

1. Certains élèves regardent exemple.js/exemple.php et essayent de
reproduire le deuxième gestionnaire (celui qui utilise les templates
twig) plutôt que le premier. Remets-les sur le bon chemin, et
explique-leur qu'ils vont faire les templates au TD suivant.

2. En Node, il faut penser à redémarrer le serveur lorsqu'on fait des
modifications au source. Je leur montrerai comment faire cela
automatiquement dans 2 semaines (choisir le runner Node.js (nodemon)
dans la console en bas).

3. Il n'est pas possible d'avoir deux serveurs (Node et/ou Apache) qui
tournent en même temps (ce n'est pas tout à fait vrai
https://docs.c9.io/docs/multiple-ports).

4. L'analyse de l'url encoding dans le query string nécessite souvent
d'un commentaire.

5. Beaucoup de confusion au moment de créer formulaire.html. Erreurs classiques:
   - Faire Run plutôt que Preview,
   - Ne pas remarquer que les preview ne sont pas servis sur le même
domaine que les applications qui tournent,
   - Ne pas comprendre le rôle d'express.static,
   - Ne pas comprendre comment les routes sont associées aux URLs,
surtout en PHP.

Sur cette question, tu vas quasiment devoir aller les voir tous en
leur expliquant bien ce qui se passe. Le TD suivant mettra mieux en
place la façon de servir des fichiers statiques.

6. Selon les comptes, Cloud9 installe ou pas des cookies pour
.c9users.io. Dans la majorité des cas, il n'installe aucun cookie, du
coup ils n'en verront pas à l'affichage, c'est normal. J'aimerais bien
arriver à comprendre ce qui fait décider à C9 d'installer ou pas des
cookies. Pour les plus avancés, tu peux leur dire de regarder
l'exemple dans les transparents, et installer un cookie.


## Templates, données, état

- .html? .twig?
- ordre des directives de conf
- noms variables, semantique en général
- ne font pas un document complet
- passage de noms implicite


## Comptes utilisateurs, AJAX, Server Push