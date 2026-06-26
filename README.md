# Maoba — Carte Virtuelle

Page de commande pour les cartes Visa & PayCard virtuelles de Maoba Marketing Digital (paiement Orange Money, finalisation via WhatsApp).

Site en ligne : https://maoba-carte-visa.netlify.app/

## Fonctionnement

Wizard en une page (`index.html`, HTML/CSS/JS inline, sans dépendance ni build) :

1. Le client saisit son nom et son numéro WhatsApp.
2. Il choisit l'usage prévu et la carte (Visa ou PayCard).
3. Au récapitulatif, ses informations complètes (nom, téléphone, usage, carte, montant) sont envoyées à une feuille Google Sheet via un Web App Google Apps Script (`SHEET_URL` dans `index.html`).
4. Il clique sur « Je commande sur WhatsApp », ce qui ouvre une conversation WhatsApp pré-remplie pour finaliser la commande.

## Déploiement

Déployé sur Netlify (site `maoba-carte-visa`). Pour publier une modification :

```
netlify deploy --prod
```
