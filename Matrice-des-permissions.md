Légende : ✅ autorisé · ❌ interdit

| Fonctionnalité / Ressource            | Guest | Member | Moderator | Admin |
|---------------------------------------|:-----:|:------:|:---------:|:-----:|
| Voir les pages publiques              |  ✅   |   ✅   |    ✅     |  ✅   |
| Lire **toutes** les données           |  ❌   |   ✅   |    ✅     |  ✅   |
| Créer du contenu                      |  ❌   |   ✅   |    ✅     |  ✅   |
| Éditer son propre contenu             |  ❌   |   ✅   |    ✅     |  ✅   |
| Éditer n’importe quel contenu         |  ❌   |   ❌   |    ✅     |  ✅   |
| Supprimer son propre contenu          |  ❌   |   ✅   |    ✅     |  ✅   |
| Supprimer n’importe quel contenu      |  ❌   |   ❌   |    ✅     |  ✅   |
| Gérer les signalements / modérer      |  ❌   |   ❌   |    ✅     |  ✅   |
| Accéder au tableau de **modération**  |  ❌   |   ❌   |    ✅     |  ✅   |
| Accéder au tableau **admin**          |  ❌   |   ❌   |    ❌     |  ✅   |
| Gérer les utilisateurs                |  ❌   |   ❌   |    ❌     |  ✅   |
| Changer rôles / permissions           |  ❌   |   ❌   |    ❌     |  ✅   |
| Gérer paramètres / secrets            |  ❌   |   ❌   |    ❌     |  ✅   |
| Export de données (bulk/PII)          |  ❌   |   ❌   |    ✅     |  ✅   |

> Astuce : si besoin de nuances, ajoute une colonne **Notes** (ou des sous-lignes “own / any”).

## 6) Cas d’usage (exemples)
- Un **Member** peut supprimer **son** article mais pas celui d’un autre.  
- Un **Moderator** peut masquer un contenu signalé et restaurer un contenu.  
- Un **Admin** peut rétrograder/promouvoir un utilisateur et modifier les paramètres de sécurité.

## 7) Gouvernance & changements
- **Owner** : `<équipe ou personne>` (valide les évolutions de rôles/permissions).  
- **Process** : modification via PR ; revue par sécurité/produit ; changelog dans cette page.  
- **Versionning** : `RBAC vX.Y` ; déprécier proprement les permissions (période de grâce, rollback).  
- **Revues périodiques** : trimestrielle (#accès, #exports, comptes inactifs à privilèges).

## 8) Liens utiles
- Spécifications produit : `<lien>`  
- Tests/QA des permissions : `<lien>`  
- Tableau de bord d’audit (logs) : `<lien>`

---

*Dernière mise à jour : 31 août 2025*