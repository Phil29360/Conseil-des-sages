# Suivi environnement – Clohars-Carnoët

Application simple de suivi des actions de la **Commission Environnement du Conseil des Sages** de Clohars-Carnoët, à partir du document « État des lieux environnemental de Clohars-Carnoët ».

## Utilisation

Ouvrir simplement `index.html` dans un navigateur (double-clic). Aucun serveur ni installation nécessaires : l'application est un fichier HTML autonome, utilisable hors ligne.

## Fonctionnalités

- **34 actions** réparties sur les 6 thèmes du document :
  1. Préservation de la ressource en eau
  2. Protection des plages et des sentiers côtiers
  3. Renforcement du tri des déchets
  4. Accélération de la transition énergétique
  5. Sécurité routière et environnement
  6. Projet de jardin solidaire
- Tableau de bord : avancement global et par thème, compteurs par statut.
- Pour chaque action : état actuel, perspectives, statut (Réalisé / En cours / À étudier / Mis en attente), échéance et notes.
- Recherche et filtres (thème, statut).
- **Sauvegarde automatique** dans le navigateur (localStorage).
- **Export / import JSON** pour partager ou archiver l'état du suivi (par exemple entre membres de la commission).
- Impression avec une mise en page adaptée.

## Note importante

Les données sont enregistrées **localement dans le navigateur** de chaque utilisateur : elles ne sont pas partagées automatiquement entre plusieurs personnes. Pour synchroniser le suivi entre membres de la commission, exporter le fichier JSON et se le transmettre (mail, clé USB…), puis l'importer de son côté.

## Mise à jour du contenu

Les actions pré-remplies se trouvent dans la constante `DATA` en tête du script dans `index.html`. Modifier cette liste pour ajouter, retirer ou adapter les points suivis ; les statuts déjà saisis sont conservés pour les actions dont l'identifiant (`id`) ne change pas.
