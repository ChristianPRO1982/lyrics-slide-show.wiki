Lyrics Slide Show permet de personnaliser l'apparence des slides d'une animation sans modifier les chants présents dans la bibliothèque.

La personnalisation peut être faite à trois niveaux :

* pour toute l'**animation** ;
* pour un **chant particulier** de l'animation ;
* pour un **couplet particulier** de ce chant.

Cela permet de partir d'un style général simple, puis de ne modifier que les éléments qui nécessitent une présentation particulière.

## Principe d'héritage

Les réglages fonctionnent par héritage :

`Animation → Chant → Couplet`

L'animation définit le style général.

Par défaut, les chants utilisent ce style.

Les couplets utilisent à leur tour le style de leur chant.

Il est ensuite possible de remplacer certains réglages à un niveau plus précis.

### Exemple

Imaginons une animation avec :

* texte blanc ;
* fond noir ;
* police Source Sans Pro ;
* taille 72 px.

Tous les chants utilisent automatiquement ces paramètres.

Tu peux ensuite décider que :

* le chant A utilise une autre police ;
* le chant B utilise une image de fond ;
* le couplet 3 du chant B utilise une taille de texte différente.

Les autres éléments continuent à utiliser les paramètres hérités.

> Il n'est donc pas nécessaire de configurer chaque slide individuellement.

## Personnaliser toute l'animation

Les réglages généraux de l'animation servent de base à toutes les slides.

Depuis la page **Modifier une animation**, plusieurs actions permettent notamment de choisir :

* la couleur du texte ;
* la couleur de fond ;
* la police ;
* la taille du texte ;
* la marge horizontale ;
* une image de fond.

Un aperçu permet de visualiser le rendu général.

Ces paramètres sont automatiquement utilisés par les chants qui ne possèdent pas de personnalisation particulière.

## Personnaliser un chant

Chaque occurrence d'un chant dans l'animation peut recevoir ses propres réglages.

Cela permet par exemple d'avoir :

* un chant avec une police différente ;
* un chant avec un texte plus petit ;
* un chant avec d'autres couleurs ;
* un chant avec une image de fond particulière.

Ces modifications concernent uniquement cette occurrence du chant dans cette animation.

> Le chant original présent dans la bibliothèque n'est jamais modifié.

Si le même chant apparaît deux fois dans la playlist, ses deux occurrences peuvent donc avoir des présentations différentes.

## Personnaliser un couplet

Il est également possible d'appliquer des réglages à un couplet particulier.

Le couplet hérite normalement du style du chant.

Une personnalisation peut cependant être utilisée, par exemple, pour :

* réduire la taille d'un couplet contenant beaucoup de texte ;
* changer sa police ;
* utiliser d'autres couleurs ;
* lui attribuer une image particulière.

Cela permet d'adapter ponctuellement la projection sans devoir modifier tout le chant.

## Police et couleurs

Les réglages de police et de couleurs peuvent être modifiés directement depuis la préparation de l'animation.

Selon le niveau choisi — animation, chant ou couplet — ils s'appliquent uniquement à l'élément concerné et à ce qui en hérite.

Pour un chant ou un couplet, Lyrics Slide Show permet également de revenir aux réglages hérités du niveau supérieur.

Par exemple :

`Couplet → reprend le Chant`

ou :

`Chant → reprend l'Animation`

## Taille du texte

La taille générale est définie au niveau de l'animation.

Un chant ou un couplet peut ensuite utiliser une taille différente afin d'adapter son affichage.

Cette possibilité est particulièrement utile lorsqu'un bloc contient davantage de texte que les autres.

L'objectif reste de conserver des paroles facilement lisibles sur le vidéoprojecteur.

## Marge horizontale

La marge horizontale détermine l'espace laissé entre le texte et les bords de la slide.

Elle fait partie du style général de projection.

Elle peut également être reprise lorsqu'un style existant est copié depuis une autre slide de l'animation.

## Utiliser une image de fond

Le bouton :

**« Image »**

ouvre le sélecteur d'images de fond.

Cette fonction est disponible pour :

* l'animation ;
* un chant ;
* un couplet.

La banque propose uniquement les images disponibles pour la projection.

Des filtres permettent de rechercher une image notamment à partir de ses genres et tags.

## Prévisualiser une image

Cliquer sur une image permet de la sélectionner et d'afficher un aperçu en plein écran.

L'aperçu combine l'image avec le style de texte déjà enregistré pour l'élément concerné :

* couleur du texte ;
* police ;
* taille.

Cela permet de vérifier la lisibilité avant de choisir définitivement l'image.

Fermer l'aperçu ne retire pas la sélection.

## Enregistrer une image de fond

Le choix n'est pas enregistré immédiatement.

Utilise :

**« Sauvegarder et revenir à l'animation »**

pour appliquer l'image.

Il est également possible de revenir à l'animation sans sauvegarder.

> Lorsqu'une image de fond est choisie pour un niveau donné, elle remplace la couleur de fond définie à ce même niveau.

Les niveaux qui n'ont pas leur propre image continuent à utiliser leur héritage normal.

## Copier un style existant

Le bouton :

**« Style »**

permet d'aller plus loin que le simple choix d'une image.

Il sert à **recopier le style d'une slide déjà présente dans l'animation**.

Lyrics Slide Show analyse les styles utilisés dans l'animation et propose ceux qui existent déjà.

Cela permet par exemple de donner au chant B exactement la même présentation que celle déjà utilisée pour le chant A.

## Ce qui est copié avec un style

La copie d'un style peut reprendre l'ensemble de sa présentation :

* couleur du texte ;
* couleur de fond ;
* police ;
* taille ;
* marge horizontale ;
* image de fond éventuelle.

Le bouton **Style** permet donc de reproduire rapidement une présentation cohérente sans devoir reporter manuellement chaque réglage.

## Choisir le style à copier

Les styles proposés proviennent uniquement des slides de **l'animation en cours**.

Chaque style possède un aperçu.

Lyrics Slide Show peut également indiquer les endroits de l'animation où ce style est déjà utilisé.

Après avoir choisi le style souhaité, utilise :

**« Sauvegarder et revenir à l'animation »**

pour l'appliquer.

> Cette fonction copie le style. Elle ne crée pas de lien permanent avec la slide d'origine : les deux éléments peuvent ensuite être modifiés indépendamment.

## Réinitialiser un chant ou un couplet

Lorsqu'un chant ou un couplet a été personnalisé, il est possible de supprimer ses réglages spécifiques pour revenir au fonctionnement par héritage.

### Réinitialiser un chant

**« Réinitialiser le chant »**

supprime ses personnalisations afin qu'il reprenne le style de l'animation.

### Réinitialiser un couplet

**« Réinitialiser le couplet »**

supprime ses personnalisations afin qu'il reprenne le style de son chant.

La réinitialisation concerne également l'image de fond éventuellement définie à ce niveau.

## Reprendre les couleurs parentes

Une action spécifique permet également de :

**« Reprendre les couleurs parentes »**

Cela permet de revenir aux couleurs du niveau supérieur.

Pour conserver un comportement graphique cohérent, cette réinitialisation retire également l'image définie localement à ce niveau.

## Un principe simple à retenir

Pour préparer rapidement une animation, le plus simple est généralement de procéder ainsi :

1. définir un style général pour toute l'animation ;
2. laisser la majorité des chants hériter de ce style ;
3. personnaliser uniquement les chants qui en ont besoin ;
4. personnaliser exceptionnellement certains couplets ;
5. utiliser **Style** pour recopier rapidement une présentation déjà réussie.

Le principe général reste donc :

`Animation → Chant → Couplet`

Plus une personnalisation est précise, plus elle prend le dessus sur les réglages généraux.

Voir également : [Modifier une animation](https://github.com/ChristianPRO1982/lyrics-slide-show/wiki/modifier-une-animation)