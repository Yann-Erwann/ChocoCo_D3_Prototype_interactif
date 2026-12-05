# Choco&Co — Prototype de boutique en ligne

Choco&Co simule la vente de chocolats artisanaux, du choix d’un coffret au suivi de sa livraison. Les produits, les prix et les commandes sont fictifs. [Ouvrir la démonstration](https://yann-erwann.github.io/ChocoCo_D3_Prototype_interactif/).

## Essayer le prototype en local

Téléchargez `index.html` et ouvrez-le dans votre navigateur. Le fichier contient les styles, le JavaScript et les illustrations. Il fonctionne hors ligne et conserve le panier et la commande en mémoire jusqu’au rechargement de la page.

1. Dans **Boutique**, ouvrez une fiche produit en stock et ajoutez un article au panier.
2. Passez à la commande et choisissez un scénario de paiement. Un refus conserve le panier. Un paiement accepté permet d’ouvrir la confirmation puis le suivi.
3. En bas de page, ouvrez **Démo gestion interne** pour consulter les commandes, les stocks et les incidents de paiement.

Pour présenter directement l’étape de paiement avec deux coffrets dans le panier, ouvrez [la commande préremplie](https://yann-erwann.github.io/ChocoCo_D3_Prototype_interactif/?demo=1#commande).

## Publier sur GitHub Pages

La source de publication du dépôt est **GitHub Actions** dans **Settings → Pages**. À chaque pull request vers `main`, la CI ouvre le prototype dans Chrome et vérifie que le titre principal de l’accueil s’affiche. À chaque push sur `main`, elle répète ce contrôle puis publie uniquement `index.html`. Vous pouvez suivre ou relancer le déploiement dans [GitHub Actions](https://github.com/Yann-Erwann/ChocoCo_D3_Prototype_interactif/actions/workflows/pages.yml).

Les conventions de contribution figurent dans [CONTRIBUTING.md](CONTRIBUTING.md).
