# Robot de mise en ligne de supranormal.co

Toutes les 5 minutes, regarde la branche `main` du dépôt du site et, si une nouvelle version y est, l'envoie en production sur Vercel.

- Lecture du dépôt du site : clé de déploiement en lecture seule (secret `SITE_DEPLOY_KEY`).
- Envoi : secrets `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`.
- Chaque envoi porte la version dans `meta.siteSha` : c'est ce qui évite de renvoyer deux fois la même.
- Relancer à la main : onglet Actions, « Mise en ligne du site », Run workflow.
