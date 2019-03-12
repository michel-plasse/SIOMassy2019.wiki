# Utiliser github au sein du projet #

__Ce qui suit introduit les manipulations en lignes de commande__

## Préparez-vous ##

Dans vos répertoires de travail créer un répertoire "par branche", si vous souhaitez conserver un clone du dépôt distant général représentant le projet dans son ensemble à un instant T, ici représenté par "master", cela est possible. Mais **attention** tout travail sur une branche doit se faire **dans** le répertoire concerné et vous ne devez jamais travailler sur la branche **master**.

Voici un exemple : 
 * ProjetE4_master
 * ProjetE4_branche1

Petit rappel, la commande permettant de permuter de branche : ```git checkout NOM_DE_LA_BRANCHE```

## Initialiser votre projet en local ##

Sur Github vous pouvez retrouver le lien https : [SIOMassy2019](https://github.com/michel-plasse/SIOMassy2019.git)

Celui-ci vous permet de vous connecter et retrouver ce dépôt-ci ou que vous soyez.
Sur votre invite de commande une fois situé dans le répertoire de travail de votre choix vous allez télécharger le dépôt distant dans un nouveau répertoire : 

``` git clone https://github.com/michel-plasse/SIOMassy2019.git le_nom_du_repertoire ```

Le nom du répertoire est optionnel, si non indiqué, ce sera celui du dépôt.

## Les services Github ##

Vous trouverez [dans l'onglet projet](https://github.com/michel-plasse/SIOMassy2019/projects/1) un espace de gestion des tâches ou vous êtes tous invités à participer pour avoir un aperçu global du projet en tout instant.

## Le Wiki ##

De nombreuses pages d'informations sont disponibles [ici](https://github.com/michel-plasse/SIOMassy2019/wiki). N’hésitez pas à en ajouter et à les consulter régulièrement.
Sont notamment disponible : 
 * La convention de nommage,
 * le détails des tâches, fonctionnalités et équipe,
 * des aides à l'utilisation de Github et à Git,
 * d'autres sont à venir !


-----

## Utilisation Git avec Eclipse ##

En fonction de votre version de Eclipse (A propos - *Eclipse* - dans *help* sur Window et dans 'Eclipse' sur Mac), recherchez la version de 'EGIT' vous correspondant pour cela rendez-vous [-ici-][1] et rechercher la correspondance dans les tableaux comparatifs présents **2 tableau de comparatif**. 

 * Récupérez y le lien Egit,
 * Ouvrez votre Eclipse, 
 * Help -> install new software

![asdadsa](https://imagizer.imageshack.com/img921/2289/Sj7ovD.png)

-----
**Sélectionner "Eclipse Git Team Provider" et installer le. *Ne pas installer la version 'experimental'***

![asdadsa](https://imagizer.imageshack.com/img923/8380/yPsPWb.png)

-----
Afin d’accéder à votre interface Git :
 Après avoir procédé à l'installation, dans Eclipse ouvrez "Window -> Show view -> Other

![asdadsa](https://imagizer.imageshack.com/img924/7074/NOUgDi.png)

-----
Cela ouvrira la fenêtre suivante :
 Vous avez à présent un nouvel onglet Git, ouvrez le et sélectionnez tous les onglet qui s'y trouve.

![asdadsa](https://imagizer.imageshack.com/img923/2941/ymxZy9.png)

-----
Vous vous retrouverez donc avec les différente fenêtres ouvertes sur l'IDE.

![asdadsa](https://imagizer.imageshack.com/img923/9490/T6N0IL.png)

-----
### Cloner le dépôt (repository) ###

Vous allez sur la fenêtre qui se présente sous 'Source Git Repository', entrez des informations :
 
 * **URI** : [Lien du dépôt sur branche Master pour le clonage](https://github.com/michel-plasse/SIOMassy2019.git)
 * **Host** : github.com
 * Pour l’**authentification**, entrez les identifiants de votre compte Github.

![asdadsa](https://imagizer.imageshack.com/img922/1333/BTGPlb.png)
-----
**Faites "Next" et sélectionnez les branches que vous souhaitez récupérez et/ou sur lesquelles vous allez travaillez .(branch), puis vous avez la possibilité de renommer les répertoire correspondant ou non.**

![asdadsa](https://imagizer.imageshack.com/img924/5264/MMNxPn.png)

![asdadsa](https://imagizer.imageshack.com/img922/1333/BTGPlb.png)

-----
A partir de maintenant, vous devriez normalement avoir le fichier SIOMassy2019 (ou le nom que vous lui avez donnée) dans l’onglet "Git repositories".

Un clic droit dessus vous permet d’obtenir différentes options : 
 * Envoyer vos motif
 * Récupérer les motif des autres
 * Importer le projet

 **A l’heure actuel c’est ce qui nous intéresse, cliquez sur 'Importer le projet'**

![asdadsa](https://imagizer.imageshack.com/img923/8961/jXD2yJ.png)



Cliquer sur import projet



-----
*Rédacteur du présent document, responsable Github pour ProjetE4: Miguel.M*

[1]: https://wiki.eclipse.org/EGit/FAQ