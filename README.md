# VisionNet Attribution Hub

importe ce projet et fait ce qui reste  https://github.com/ingenieurn1-ctrl/VISION-NET.git        L'adresse de collecte des visites, avec la clé publique, la vérification de l'origine et le refus des événements de revenu.

L'envoi signé avec x-site-id et x-timestamp, en gardant l'ancien format x-api-key qu'utilisent les SaaS déjà connectés.

Brancher le Dashboard, l'Analytique et l'Évolution sur les visites, avec « Inconnu » affiché comme source avec son pourcentage.    Ce qui est fait :

Liens système : chaque SaaS, existant ou nouveau, a maintenant deux liens qu'on ne peut pas supprimer, « Inconnu (lien simple) » et « Lien invalide ». Ils ne s'affichent pas encore dans Affiliation.

Suivi de connexion : chaque SaaS peut garder la dernière erreur reçue (signature invalide, origine refusée…) et sa date. Rien ne l'enregistre ni ne l'affiche encore.

Débit : une limite par adresse IP est prête pour la collecte des visites.

Statistiques par lien : le calcul des visites, inscriptions, activations et abonnements est prêt, mais les pages ne l'utilisent pas encore.

Script de suivi : il est écrit et fait moins de 2 Ko. Il garde vn_ref 30 jours, crée l'identifiant anonyme du visiteur et envoie la visite. Il ne peut encore rien envoyer, car l'adresse de collecte n'existe pas.

Rattachement : la règle est écrite. Un vn_ref valide va à son lien, et un vn_ref inconnu va à « Lien invalide ». Sans vn_ref, l'événement garde la première source connue du visiteur sur 30 jours, sinon il va à « Inconnu ». Elle n'est pas encore utilisée.

QR code : l'outil pour les dessiner est ajouté

La page Affiliation : liens directs, QR code, badge « Ancien (redirection) » et bouton « Créer la version directe ».

La checklist de connexion dans la fiche SaaS, avec « Re-vérifier » et « Envoyer un événement test ».

La nouvelle Documentation et le bouton « Copier le prompt d'intégration ».                      et pour le lien dffichiliatoi doit etre le lien du saas pas de redirection corrige bien fait tout

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/234701b2-a6aa-4438-9c37-f07b57a2762c).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
