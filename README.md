# Application de gestion budgétaire mensuelle

Un site de budget en une seule page (`index.html`) : on choisit un mois, on saisit ses revenus et ses dépenses, et le site calcule ce qu'il reste.

## Fonctionnalités

- **Mois** : revenus et dépenses par catégorie, modification et suppression des lignes, recherche, lignes récurrentes, répartition des dépenses en anneau et en barres, plafonds par catégorie.
- **Année** : revenus, dépenses et solde mois par mois, dépenses de l'année par catégorie.
- **Tiime** : import des exports Tiime (factures, devis, dépenses) en CSV ou Excel ; encaissé, dépenses pro, résultat, à encaisser, devis en attente, meilleurs clients. Choix de compter ou non ces montants dans le budget perso.
- **Réglages** : objectif d'épargne, plafonds, lignes récurrentes, copie de l'année en CSV, et icône personnalisable pour l'écran d'accueil du téléphone (couleurs, symbole, lettres, nom).
- **Fiches récap PDF** à imprimer, par mois ou par an, pour tout le budget ou pour Tiime seulement.

## Utilisation

La page est publiée comme artifact Claude ; elle y enregistre les données dans le compte de la personne (capacités `db`, `user` et `downloads`).
Ouverte directement dans un navigateur, elle fonctionne aussi, avec les données gardées dans le navigateur (`localStorage`) ; le téléchargement des fiches PDF n'y est pas disponible.

Tiime n'a pas d'API publique : le lien se fait en important les fichiers exportés depuis Tiime.
