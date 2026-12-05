# Choco&Co — Prototype de boutique en ligne

Choco&Co simule la vente de chocolats artisanaux, du choix d’un coffret au suivi de sa livraison. Les produits, les prix et les commandes sont fictifs. [Ouvrir la démonstration avec deux coffrets dans le panier](https://yann-erwann.github.io/ChocoCo_D3_Prototype_interactif/?demo=1).

## Essayer le prototype en local

Téléchargez `index.html` et ouvrez-le dans votre navigateur. Le fichier contient les styles, le JavaScript et les illustrations. Il fonctionne hors ligne et conserve le panier et la commande en mémoire jusqu’au rechargement de la page.

1. Dans **Boutique**, ouvrez une fiche produit en stock et ajoutez un article au panier.
2. Passez à la commande et choisissez un scénario de paiement. Un refus conserve le panier. Un paiement accepté permet d’ouvrir la confirmation puis le suivi.
3. En bas de page, ouvrez **Démo gestion interne** pour consulter les commandes, les stocks et les incidents de paiement.

## Présenter les écrans préremplis

Avec `?demo=1`, l’accueil affiche deux articles dans le panier. Vous pouvez ensuite modifier les quantités ou retirer les coffrets. Si vous ouvrez le site en mode normal, le lien **Ouvrir le panier de démonstration** dans le panier vide charge le même exemple.

- Deux coffrets Découverte sont déjà dans le [panier](https://yann-erwann.github.io/ChocoCo_D3_Prototype_interactif/?demo=1#panier).
- Les coordonnées fictives sont renseignées et le paiement de 54,70 € est prêt à être simulé sur l’écran [Livraison et paiement](https://yann-erwann.github.io/ChocoCo_D3_Prototype_interactif/?demo=1#commande).
- La commande fictive `CC-DEMO-1042` et son total de 54,70 € figurent sur l’écran de [confirmation](https://yann-erwann.github.io/ChocoCo_D3_Prototype_interactif/?demo=1#confirmation).

## Publier sur GitHub Pages

La source de publication du dépôt est **GitHub Actions** dans **Settings → Pages**. À chaque pull request vers `main`, la CI ouvre le prototype dans Chrome et vérifie le titre de l’accueil et le nombre d’articles dans le panier en mode normal et en mode démo. À chaque push sur `main`, elle répète ces contrôles puis publie uniquement `index.html`. Vous pouvez suivre ou relancer le déploiement dans [GitHub Actions](https://github.com/Yann-Erwann/ChocoCo_D3_Prototype_interactif/actions/workflows/pages.yml).

Les conventions de contribution figurent dans [CONTRIBUTING.md](CONTRIBUTING.md).
