# VisionAI Studio — prototype initial

Interface web progressive (PWA) en français, conçue pour être testée sur Android et ordinateur.

## Contenu
- `index.html` : structure de l'application
- `styles.css` : interface responsive
- `app.js` : interactions de démonstration
- `manifest.webmanifest` et `sw.js` : base PWA

## Lancer localement
Ouvrir `index.html` dans un navigateur. Pour tester le service worker/PWA, servir le dossier via HTTPS ou localhost.

## Important
Cette version est un prototype d'interface. Elle ne génère pas encore de vidéo et ne contient aucune API ni modèle entraîné. Le prochain développement consiste à créer un backend sécurisé, puis à intégrer un pipeline de modèle vidéo propriétaire. Ne placez jamais de clé API secrète dans le code du navigateur.

## Déploiement
Le dépôt peut être importé dans GitHub puis déployé sur un hébergeur web compatible avec les sites statiques.
