## Qui peut modifier un chant ?

Il faut être **connecté** à Lyrics Slide Show pour modifier un chant.

Les droits dépendent ensuite de son statut :

* un chant **non validé** peut être modifié par n'importe quel utilisateur connecté ;
* un chant **validé ✔️** peut être modifié uniquement par les modérateurs et administrateurs ;
* un chant **validé avec des demandes de correction ✔️⁉️** reste également réservé aux modérateurs et administrateurs.

Un utilisateur non connecté reste toujours en lecture seule sur les chants non licenciés.

## Ouvrir la modification d'un chant

Va dans le menu **Liste des chants** :

https://lss.carthographie.fr/songs/

Recherche ensuite le chant souhaité.

Lorsque tu disposes des droits nécessaires, l'action **« Modifier »** est disponible :

* depuis la liste des chants ;
* depuis la page complète du chant.

## Enregistrer les modifications

Les changements effectués dans l'éditeur ne sont pas immédiatement enregistrés en base.

Deux actions sont proposées :

* **Enregistrer** : sauvegarde les modifications et reste sur la page ;
* **Enregistrer et quitter** : sauvegarde puis quitte l'éditeur.

> Tant que tu n'as pas enregistré, les modifications effectuées dans la page ne sont pas définitives.

## Modifier les informations générales

Le bouton :

**« Modifier le titre, sous-titre, la description et la validation »**

affiche les informations générales du chant.

Il permet notamment de modifier :

* le titre ;
* le sous-titre ;
* la description ;
* le mode d'affichage des slides.

### Titre et sous-titre

Le couple **Titre + Sous-titre** doit rester unique.

Il n'est donc pas possible de modifier un chant de manière à créer un doublon avec un chant existant.

### Description

La description permet d'ajouter des informations utiles sur le chant.

Elle est ensuite visible depuis la liste des chants et sur la page complète du chant.

## Mode d'affichage des slides

Un chant peut préciser la manière dont il doit être affiché par défaut lorsqu'il est ajouté à une animation.

Plusieurs modes sont disponibles.

### Affichage simple

C'est le fonctionnement classique.

Une slide affiche un seul bloc de paroles en pleine largeur.

### Refrain puis affichage parallèle

Le refrain peut être affiché seul, puis en parallèle avec les couplets.

Exemple :

`Refrain`

puis :

`Refrain | Couplet 1`

### Refrain toujours en parallèle

Le refrain et le couplet sont affichés simultanément.

Exemple :

`Refrain | Couplet 1`

puis :

`Refrain | Couplet 2`

### Couplets deux par deux

Les couplets sont associés deux par deux.

Exemple :

`Couplet 1 | Couplet 2`

puis :

`Couplet 3 | Couplet 4`

Si un dernier couplet reste seul, il est affiché normalement en pleine largeur.

> Ce choix sert de configuration par défaut lorsqu'un chant est utilisé dans une animation. L'animation pourra ensuite adapter ce comportement si nécessaire.

## Modifier les paroles

Les paroles sont organisées sous forme de **blocs**.

Un bloc peut représenter par exemple :

* un couplet ;
* un refrain ;
* un pont ;
* un pré-refrain ;
* un refrain final ;
* ou toute autre partie particulière du chant.

La structure reste volontairement souple afin de pouvoir représenter des chants très différents.

## Modifier un bloc

Cliquer sur le texte ou le préfixe d'un bloc ouvre son éditeur.

Il est alors possible de modifier :

* son texte ;
* son type ;
* son préfixe lorsqu'il en possède un ;
* plusieurs options influençant son enchaînement et sa numérotation.

Un seul bloc est édité à la fois.

Le bouton **OK** ferme l'éditeur du bloc.

> Le bouton OK ne sauvegarde pas le chant. Il faut ensuite utiliser **Enregistrer** ou **Enregistrer et quitter** pour enregistrer réellement les modifications.

## Ajouter un couplet ou un refrain

Le bouton :

**« Ajouter un couplet/refrain »**

permet de créer un nouveau bloc.

Lors de l'ajout, tu choisis si le nouveau bloc commence comme :

* un couplet ;
* un refrain.

Les options du bloc peuvent ensuite être adaptées.

## Supprimer un bloc

Chaque bloc possède une action **« Supprimer »**.

Après confirmation, le bloc disparaît de l'éditeur.

> La suppression n'est réellement enregistrée qu'après avoir cliqué sur **Enregistrer** ou **Enregistrer et quitter**.

## Réorganiser les blocs

Le bouton **« Réorganiser les blocs »** permet de modifier l'ordre du chant.

Les blocs peuvent être déplacés par glisser-déposer.

Cette fonction permet par exemple de déplacer un couplet, un refrain ou un pont sans avoir à supprimer puis recréer les blocs.

Lyrics Slide Show recalcule ensuite automatiquement l'ordre et la numérotation du chant lors de l'enregistrement.

## Options d'un bloc

Certaines structures de chants nécessitent des comportements plus précis.

Lyrics Slide Show propose plusieurs options pour cela.

### Refrain

Indique que le bloc fait partie du refrain principal du chant.

Les blocs de refrain sont automatiquement réutilisés par le moteur de rendu aux emplacements prévus dans la structure du chant.

### Suivi

L'option **« Suivi »** indique que ce bloc doit être suivi directement par le bloc suivant.

Le refrain principal n'est alors pas automatiquement réinséré entre les deux.

Cette option est notamment utile lorsqu'un même couplet est découpé en plusieurs blocs pour rester lisible lors de la projection.

### Not C. num

Cette option indique que le bloc ne doit pas faire progresser la numérotation des couplets.

Elle permet notamment de découper un couplet long en plusieurs blocs tout en conservant le même numéro de couplet.

### Comme un refrain

Cette option permet à un bloc de conserver une logique de couplet dans la structure du chant tout en étant présenté comme un refrain.

Elle est utile pour certains blocs particuliers comme des pré-refrains, ponts ou refrains intermédiaires selon la structure du chant.

Un bloc **Comme un refrain** peut également avoir son propre préfixe.

## Préfixes

Certains blocs particuliers peuvent recevoir un préfixe personnalisé.

Cela permet par exemple d'afficher :

* Pont
* Pré-refrain
* Final
* Solo
* ou tout autre libellé utile.

## Métadonnées du chant

Les genres, groupes de musique, artistes et liens associés sont gérés dans une page spécifique :

**Métadonnées**

Cette page permet notamment de gérer :

* 🎼 les genres ;
* 👥 les groupes de musique ;
* 👤 les artistes ;
* les partitions ;
* les liens audio ;
* les vidéos YouTube ;
* les pages Web ;
* les liens internes à Lyrics Slide Show.

## Modération

Les modérateurs et administrateurs disposent de droits supplémentaires.

Ils peuvent notamment :

* valider un chant ;
* dévalider un chant validé ;
* modifier un chant déjà validé ;
* consulter et traiter les demandes de correction ;
* gérer les référentiels de genres, artistes et groupes de musique.

### Valider un chant

La validation signifie que le chant est considéré comme suffisamment fiable pour être protégé contre les modifications ordinaires.

Une fois validé, seuls les modérateurs et administrateurs peuvent encore le modifier directement.

### Dévalider un chant

Un modérateur peut dévalider un chant validé afin qu'il redevienne modifiable par les utilisateurs connectés.

Un chant en statut ✔️⁉️ ne peut cependant pas être directement dévalidé tant qu'il reste des demandes de correction non traitées.

Il doit d'abord revenir au statut normal ✔️.