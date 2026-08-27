## Modifier un chant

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

Les changements effectués dans l'éditeur ne sont pas immédiatement enregistrés.

Deux actions sont proposées :

* **Enregistrer** : sauvegarde les modifications et reste sur la page ;
* **Enregistrer et quitter** : sauvegarde puis quitte l'éditeur.

> Tant que tu n'as pas enregistré, les modifications apportées au chant et à ses blocs ne sont pas définitives.

## Modifier les informations générales

Le bouton :

**« Modifier le titre, sous-titre, la description et la validation »**

affiche les informations générales du chant.

Il permet notamment de modifier :

* le titre ;
* le sous-titre ;
* la description ;
* le mode d'affichage des slides ;
* le statut de validation pour les modérateurs et administrateurs.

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

Le refrain est affiché seul, puis en parallèle avec le couplet.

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

> Ce choix sert de configuration par défaut lorsqu'un chant est utilisé dans une animation. L'animation peut ensuite disposer de sa propre configuration pour ce chant.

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

> Le bouton **OK** ne sauvegarde pas le chant. Il faut ensuite utiliser **Enregistrer** ou **Enregistrer et quitter**.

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

Lyrics Slide Show recalcule ensuite automatiquement l'ordre et la numérotation du chant lors de l'enregistrement.

## Options d'un bloc

Certaines structures de chants nécessitent des comportements plus précis.

Lyrics Slide Show propose plusieurs options pour cela.

### Refrain

Indique que le bloc fait partie du refrain principal du chant.

Les blocs constituant le refrain sont automatiquement réutilisés par le moteur de rendu aux emplacements prévus dans la structure du chant.

### Suivi

L'option **« Suivi »** indique que ce bloc doit être suivi directement par le bloc suivant, sans réinsérer le refrain entre les deux.

Cette option est notamment utile lorsqu'un même couplet est découpé en plusieurs blocs pour rester lisible lors de la projection.

### Not C. num

Cette option indique que le bloc ne doit pas faire progresser la numérotation des couplets.

Elle permet notamment de découper un couplet long en plusieurs blocs tout en conservant le même numéro de couplet.

### Comme un refrain

Cette option permet à un bloc de conserver sa place dans la structure des couplets tout en étant présenté comme un refrain.

Elle peut notamment servir pour certains pré-refrains, ponts ou autres parties particulières d'un chant.

Un bloc **Comme un refrain** peut également posséder son propre préfixe.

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

Les modérateurs et administrateurs disposent de droits supplémentaires sur les chants.

Ils peuvent notamment :

* valider un chant ;
* dévalider un chant lorsque son état le permet ;
* modifier ou supprimer un chant déjà validé ;
* consulter les demandes de modification ;
* indiquer si une demande a été traitée ou doit encore être traitée ;
* gérer les référentiels de genres, artistes et groupes de musique.

### Valider un chant

La validation signifie que le chant est considéré comme suffisamment fiable pour être protégé contre les modifications ordinaires.

Une fois validé, seuls les modérateurs et administrateurs peuvent encore le modifier directement.

Le chant porte alors le marqueur :

**✔️**

### Voir toutes les demandes de modification

Lorsqu'un chant possède des demandes de modification, les modérateurs et administrateurs peuvent disposer du lien :

**« Voir toutes les demandes de modification »**

Ce lien ouvre une fenêtre regroupant les demandes associées au chant.

Les demandes sont organisées avec :

1. les demandes **non lues** en premier ;
2. puis les demandes déjà **lues**.

Cela permet au modérateur de distinguer rapidement les corrections restant à examiner de celles qui ont déjà été traitées.

### Marquer une demande comme lue ou non lue

Pour chaque demande, le modérateur peut utiliser :

* **« Marquer lu »** lorsque la demande a été examinée ;
* **« Marquer non lu »** si elle doit de nouveau être considérée comme restant à traiter.

Ces actions ne modifient pas directement le texte de la demande. Elles modifient son état de traitement.

Cet état a une influence directe sur le statut du chant.

### Statut ✔️⁉️ et demandes de modification

Lorsqu'un chant validé possède au moins une demande de modification non lue, il porte le statut :

**✔️⁉️ Chant validé avec des demandes de correction**

Le chant reste validé, mais cela indique qu'une correction doit encore être examinée.

Lorsque toutes les demandes sont marquées comme lues, le chant revient automatiquement au statut :

**✔️ Chant validé**

Si une demande est ensuite de nouveau marquée comme non lue, le chant repasse en :

**✔️⁉️**

On peut donc résumer le fonctionnement ainsi :

`✔️ → nouvelle demande → ✔️⁉️`

`✔️⁉️ → toutes les demandes traitées → ✔️`

`✔️ → une ancienne demande repasse non lue → ✔️⁉️`

### Dévalider un chant

Un modérateur peut dévalider un chant en statut ✔️ afin qu'il redevienne modifiable par les utilisateurs connectés.

Un chant en statut ✔️⁉️ ne peut pas être directement dévalidé.

Il faut d'abord traiter les demandes de modification encore non lues afin que le chant revienne au statut :

**✔️**

Le chant peut ensuite être dévalidé séparément.

> Le traitement des demandes et la dévalidation sont donc deux actions distinctes.