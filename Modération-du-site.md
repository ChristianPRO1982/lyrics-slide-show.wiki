La modération de Lyrics Slide Show regroupe les fonctions permettant de contrôler, valider et maintenir les contenus partagés du site.

Les droits de modération sont réservés aux **modérateurs et administrateurs**.

Cette page rassemble les différentes fonctions de modération par domaine.

## Modération des chants

La bibliothèque de chants est commune à l'ensemble des utilisateurs de Lyrics Slide Show.

La modération permet donc de protéger les chants considérés comme fiables tout en laissant aux utilisateurs la possibilité de proposer des corrections.

### Statuts de validation

Un chant peut avoir trois états de validation :

* aucun marqueur : chant **non validé** ;
* ✔️ : chant **validé** ;
* ✔️⁉️ : chant validé avec une ou plusieurs demandes de modification restant à traiter.

Les marqueurs comme 📄, 2️⃣ ou ⭐ ne correspondent pas à des statuts de validation.

### Chant non validé

Un chant non validé peut être modifié ou supprimé par n'importe quel utilisateur connecté.

Il s'agit du fonctionnement collaboratif normal de la bibliothèque.

Un modérateur peut vérifier le chant puis décider de le **valider**.

### Valider un chant

Lorsqu'un modérateur considère qu'un chant est suffisamment correct, il peut le valider.

Le chant obtient alors le marqueur :

**✔️**

Une fois validé, il est protégé contre les modifications ordinaires.

Seuls les modérateurs et administrateurs peuvent alors :

* modifier le chant ;
* modifier ses métadonnées ;
* supprimer le chant ;
* changer son statut de validation.

Les utilisateurs connectés peuvent cependant continuer à proposer des corrections.

### Demandes de modification

Un utilisateur connecté qui ne peut pas modifier directement un chant validé peut utiliser l'action :

**« Signaler une correction »**

La demande est enregistrée afin qu'un modérateur puisse l'examiner.

Lorsqu'une nouvelle demande non traitée existe sur un chant validé, son statut devient :

**✔️⁉️**

Le chant reste validé et utilisable.

Le marqueur indique simplement qu'au moins une demande de modification doit encore être examinée.

### Voir toutes les demandes de modification

Depuis la page de modification d'un chant, un modérateur peut utiliser le lien :

**« Voir toutes les demandes de modification »**

Une fenêtre affiche alors les demandes associées au chant.

Les demandes sont présentées avec :

1. les demandes **non lues** en premier ;
2. puis les demandes déjà **lues**.

Cette séparation permet de distinguer rapidement les demandes restant à examiner.

### Traiter une demande

Pour chaque demande, le modérateur peut utiliser :

* **« Marquer lu »** ;
* **« Marquer non lu »**.

Une demande marquée comme lue est considérée comme traitée.

Cela ne signifie pas obligatoirement que la modification proposée a été appliquée : le modérateur reste libre de décider de la correction à effectuer.

> Le système conserve donc la différence entre la demande elle-même et son état de traitement.

### Influence des demandes sur le statut du chant

Le statut du chant dépend automatiquement de la présence de demandes non lues.

Lorsqu'une nouvelle demande est envoyée :

`✔️ → ✔️⁉️`

Lorsque toutes les demandes ont été marquées comme lues :

`✔️⁉️ → ✔️`

Si une ancienne demande est de nouveau marquée comme non lue :

`✔️ → ✔️⁉️`

> Un chant ✔️⁉️ reste un chant validé.

### Dévalider un chant

Un modérateur peut également décider qu'un chant validé doit redevenir modifiable par les utilisateurs connectés.

Il peut alors utiliser l'action :

**« Dévalider »**

Le chant repasse à l'état non validé.

Cependant, un chant ✔️⁉️ ne peut pas être directement dévalidé tant qu'il reste des demandes de modification non lues.

Il faut d'abord traiter les demandes afin que le chant repasse en :

**✔️**

La dévalidation peut ensuite être effectuée séparément.

> Traiter toutes les demandes ne dévalide donc jamais automatiquement un chant.

### Trouver rapidement les chants à modérer

Les modérateurs disposent depuis la liste des chants de l'action :

**⚖️ Afficher les chants à modérer**

Cette vue affiche temporairement les chants :

* ayant le statut ✔️⁉️ ;
* et possédant au moins une demande de modification non lue.

Cette vue est indépendante de la recherche personnelle enregistrée du modérateur.

Il est ensuite possible de revenir à la recherche précédente.

### Modifier un chant validé

Un modérateur peut modifier directement un chant validé comme un chant non validé.

Il peut notamment modifier :

* le titre ;
* le sous-titre ;
* la description ;
* les paroles et leur structure ;
* le mode d'affichage des slides ;
* les métadonnées.

Voir : [Modifier un chant](https://github.com/ChristianPRO1982/lyrics-slide-show/wiki/Modifier-un-chant)

### Gérer les métadonnées d'un chant

Les modérateurs peuvent modifier les métadonnées associées aux chants :

* 🎼 genres ;
* 👥 groupes de musique ;
* 👤 artistes ;
* liens associés.

Ces informations sont notamment utilisées pour la recherche avancée.

### Gérer les référentiels

Les modérateurs disposent également de pages permettant de gérer les référentiels partagés utilisés par les chants.

Ils peuvent gérer :

* les genres ;
* les artistes ;
* les groupes de musique.

Ces référentiels sont communs à l'ensemble du catalogue.

Une modification peut donc avoir un impact sur plusieurs chants.

> La gestion des référentiels doit être utilisée avec davantage de précaution que la simple modification des métadonnées d'un chant.

## Autres fonctions de modération

La modération de Lyrics Slide Show ne concerne pas uniquement les chants.

D'autres fonctions de modération sont également présentes dans le site et seront documentées dans cette page.

Les différents domaines pourront ainsi être regroupés sous une structure commune :

* **Modération des chants**
* **Modération des images de fond**
* autres fonctions de modération selon les évolutions de Lyrics Slide Show