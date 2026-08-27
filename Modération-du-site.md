La modération de Lyrics Slide Show regroupe les fonctions permettant de contrôler, valider et maintenir les contenus partagés du site.

Les droits de modération sont réservés aux **modérateurs et administrateurs**.

Un administrateur possède également les droits d'un modérateur.

Les fonctions d'administration générale du site restent cependant distinctes de la modération.

## Modération des chants

La bibliothèque de chants est commune à l'ensemble des utilisateurs de Lyrics Slide Show.

La modération permet de protéger les chants considérés comme fiables tout en laissant aux utilisateurs connectés la possibilité de proposer des corrections.

### Statuts de validation

Un chant peut avoir trois états :

* aucun marqueur : chant **non validé** ;
* ✔️ : chant **validé** ;
* ✔️⁉️ : chant validé avec une ou plusieurs demandes de correction non lues.

Les marqueurs 📄, 2️⃣ ou ⭐ ne correspondent pas à des statuts de validation.

### Chant non validé

Un chant non validé peut être modifié ou supprimé par n'importe quel utilisateur connecté.

Un modérateur peut vérifier son contenu puis décider de le **valider**.

### Valider un chant

Lorsqu'un modérateur considère qu'un chant est suffisamment fiable, il peut le valider.

Le chant obtient alors le marqueur :

**✔️**

Une fois validé, il est protégé contre les modifications ordinaires.

Seuls les modérateurs et administrateurs peuvent alors notamment :

* modifier les paroles et leur structure ;
* modifier les informations générales ;
* modifier les métadonnées ;
* supprimer le chant ;
* modifier son statut de validation.

Les utilisateurs connectés peuvent cependant continuer à proposer des corrections.

### Demandes de correction

Sur un chant validé, un utilisateur connecté qui ne possède pas les droits de modification directe peut utiliser :

**« Signaler une correction »**

La demande est enregistrée avec l'état **non lu**.

Lorsqu'au moins une demande non lue existe, le chant passe en :

**✔️⁉️**

Le chant reste validé et utilisable.

### Consulter les demandes

Depuis la modification d'un chant, un modérateur peut utiliser :

**« Voir toutes les demandes de modification »**

Les demandes non lues sont présentées avant celles déjà lues.

Pour chaque demande, le modérateur peut utiliser :

* **« Marquer lu »** ;
* **« Marquer non lu »**.

Marquer une demande comme lue signifie qu'elle a été examinée.

Cela ne signifie pas nécessairement que la correction proposée a été appliquée.

### Influence sur le statut du chant

Le statut est recalculé automatiquement selon les demandes non lues :

`✔️ → ✔️⁉️` lorsqu'une demande non lue existe.

`✔️⁉️ → ✔️` lorsque toutes les demandes sont lues.

Une demande déjà lue peut également être remise en **non lu**, ce qui replace le chant en :

**✔️⁉️**

> Un chant ✔️⁉️ reste un chant validé.

### Dévalider un chant

Un modérateur peut décider qu'un chant validé doit redevenir librement modifiable par les utilisateurs connectés.

Il utilise alors :

**« Dévalider »**

Le chant repasse à l'état non validé.

Un chant ✔️⁉️ ne peut cependant pas être directement dévalidé.

Il faut d'abord traiter les demandes non lues afin de revenir à :

**✔️**

La dévalidation peut ensuite être effectuée séparément.

> Lire toutes les demandes ne dévalide jamais automatiquement le chant.

### Trouver rapidement les chants à modérer

Depuis la liste des chants, les modérateurs disposent de :

**⚖️ Afficher les chants à modérer**

Cette vue affiche les chants :

* en statut ✔️⁉️ ;
* possédant au moins une demande de correction non lue.

Cette vue temporaire n'écrase pas la recherche personnelle enregistrée du modérateur.

### Modifier un chant validé

Un modérateur peut modifier directement un chant validé.

Il peut notamment intervenir sur :

* le titre et le sous-titre ;
* la description ;
* les paroles et leur structure ;
* le mode d'affichage des slides ;
* les métadonnées ;
* les liens.

Voir : [Modifier un chant](https://github.com/ChristianPRO1982/lyrics-slide-show/wiki/Modifier-un-chant)

### Métadonnées et référentiels

Les modérateurs peuvent gérer les métadonnées associées aux chants :

* 🎼 genres ;
* 👥 groupes de musique ;
* 👤 artistes ;
* liens associés.

Ils disposent également de pages dédiées à la gestion des référentiels partagés :

* genres ;
* artistes ;
* groupes de musique.

Ces référentiels sont communs à l'ensemble du catalogue.

> Une modification d'un référentiel peut donc concerner plusieurs chants.

## Modération des images de fond

Les utilisateurs connectés peuvent proposer de nouvelles images de fond pour Lyrics Slide Show.

Une image proposée n'est jamais immédiatement disponible pour les projections.

Elle entre d'abord dans la banque avec le statut :

**En attente**

La **Banque d'images** permettant de gérer ces contenus est réservée aux modérateurs et administrateurs.

### Les trois statuts d'une image

Une image de fond peut être :

* **En attente** : nouvelle proposition devant être examinée ;
* **Inactive** : image validée mais non proposée aux utilisateurs ;
* **Active** : image disponible dans les sélecteurs de fond des animations.

Seules les images **actives** peuvent être choisies pour une projection.

### Trouver les images à modérer

La Banque d'images permet notamment :

* de rechercher une image par son titre ;
* de filtrer selon les genres ;
* d'afficher directement les **Images à modérer** ;
* d'afficher les **Images inactives**.

La vue **Images à modérer** correspond aux nouvelles propositions encore en attente.

### Valider une nouvelle image

Pour une image **En attente**, le modérateur dispose de deux choix :

* **Valider** ;
* **Invalider**.

**Valider** signifie que l'image est acceptée dans la banque.

Elle passe alors :

`En attente → Inactive`

Elle n'est donc pas encore proposée dans les animations.

Cette étape permet de distinguer la validation du contenu de sa mise à disposition effective.

### Invalider une image proposée

L'action :

**« Invalider »**

rejette une image encore en attente.

L'image et son fichier sont alors supprimés.

Une confirmation est demandée avant cette action.

### Activer une image

Une image **Inactive** peut être rendue disponible avec :

**« Réactiver »**

Elle passe alors :

`Inactive → Active`

Elle devient disponible dans les sélecteurs d'images de fond des animations.

### Désactiver une image

Une image **Active** peut être retirée de la sélection proposée aux utilisateurs avec :

**« Désactiver »**

Elle passe alors :

`Active → Inactive`

La désactivation ne supprime pas l'image de la banque.

### Modifier une image inactive

Une image inactive peut être modifiée avant d'être remise à disposition.

Le modérateur peut notamment revoir :

* son titre ;
* sa description ;
* sa cible ;
* les genres associés.

### Supprimer définitivement une image

Une image **Inactive** peut être supprimée définitivement de la banque.

Cette action demande confirmation.

Elle est différente d'une simple désactivation : l'image elle-même est supprimée.

## Cibles des images de fond

Les images possèdent une **cible** permettant de décrire leur contexte ou leur destination principale.

Les modérateurs peuvent gérer le catalogue des cibles proposé lors de l'ajout ou de la modification d'une image.

Une modification du catalogue des cibles ne réécrit pas automatiquement les cibles déjà enregistrées sur les anciennes images.

## Outils transverses de modération

Lyrics Slide Show propose également quelques outils généraux aux modérateurs.

### Signalement sur la page d'accueil

Lorsqu'il existe des chants nécessitant une intervention, la page d'accueil peut afficher une carte :

**« Chants à modérer »**

Elle présente les chants les plus récemment concernés par des demandes de correction non lues.

Une liste plus complète peut être ouverte depuis cette carte.

Cela permet au modérateur d'identifier rapidement les contenus nécessitant son attention sans devoir commencer par une recherche dans la bibliothèque.

### Message destiné aux modérateurs

Depuis son profil, un modérateur dispose également d'une section spécifique permettant de gérer le message public associé à la modération ainsi que son délai de réaffichage.

Ces paramètres font partie des outils transverses du site et ne sont pas liés à un chant ou une image en particulier.

## Modération et administration

La **modération** concerne principalement le contrôle des contenus partagés.

L'**administration** du site possède des fonctions supplémentaires, notamment :

* l'attribution ou le retrait des rôles de modérateur et d'administrateur ;
* la gestion complète des paramètres globaux du site ;
* certains paramètres techniques ou éditoriaux généraux.

Ces fonctions sont réservées aux **administrateurs**.

> Un administrateur possède les droits de modération, mais toutes les fonctions d'administration ne sont pas pour autant des fonctions de modération.