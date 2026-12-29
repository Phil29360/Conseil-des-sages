# Suivi environnement – Clohars-Carnoët

Application simple de suivi des actions de la **Commission Environnement du Conseil des Sages** de Clohars-Carnoët, à partir du document « État des lieux environnemental de Clohars-Carnoët ».

## Utilisation

Ouvrir simplement `index.html` dans un navigateur (double-clic). Aucun serveur ni installation nécessaires : l'application est un fichier HTML autonome, utilisable hors ligne.

## Fonctionnalités

- **33 actions** réparties sur les 6 thèmes du document :
  1. Préservation de la ressource en eau
  2. Protection des plages et des sentiers côtiers
  3. Traitement des déchets
  4. Accélération de la transition énergétique
  5. Sécurité routière et environnement
  6. Projet de jardin solidaire
- Tableau de bord : avancement global et par thème, compteurs par statut.
- Pour chaque action : état actuel, perspectives, statut (Réalisé / En cours / À étudier / Mis en attente), échéance et notes.
  En mode admin, les champs **État actuel** et **Perspectives** sont modifiables directement dans la fiche (surlignés en vert, soulignés en pointillés) ; les modifications sont enregistrées comme les autres et incluses dans l'export JSON.
- Recherche et filtres (thème, statut).
- **Panneau « 💡 Idées pour Élisabeth »** sur la rubrique 6 (jardin solidaire) : un bouton dans l'en-tête du thème ouvre une liste d'idées datées, alimentée en mode admin (ajout, suppression), consultable par tous. Les idées sont enregistrées dans le navigateur, incluses dans l'export/import JSON et dans le rapport HTML « Enregistrer le suivi ».
- **Critère d'importance** : un petit rectangle coloré à gauche du titre de chaque action (Rouge = Très important, Orange = Important, Vert = Appréciable). En mode admin, un clic sur le rectangle fait défiler les niveaux (y compris « non définie ») ; en mode visiteur, il est purement indicatif. Une légende figure sous les filtres et le critère apparaît dans le rapport HTML.
- **Enregistrement du suivi en fichier HTML** : le bouton « 💾 Enregistrer le suivi (fichier HTML) » génère un rapport en lecture seule (statuts, échéances, notes du moment), téléchargeable et envoyable en pièce jointe d'un e-mail ; il s'ouvre dans n'importe quel navigateur, sans l'application.
- **Mode visiteur / mode admin** (voir ci-dessous).
- **Sauvegarde automatique** dans le navigateur (localStorage).
- **Export / import JSON** pour partager ou archiver l'état du suivi (par exemple entre membres de la commission).
- Impression avec une mise en page adaptée.

## Mode visiteur / mode admin

À l'ouverture, l'application est en **mode visiteur** : consultation, recherche, filtres, export JSON et impression sont possibles, mais aucune modification (statuts, échéances, notes, import, réinitialisation).

Le bouton **🔒 Mode visiteur / 🔓 Mode admin** en haut à droite permet de basculer :

- cliquer en mode visiteur et saisir le **code admin** pour débloquer la modification ;
- cliquer en mode admin pour revenir en consultation.

Le mode admin reste actif jusqu'à la fermeture de l'onglet : à la réouverture de la page, l'application repasse en mode visiteur.

**Changer le code admin** : modifier la constante `CODE_ADMIN` en tête du script dans `index.html`.

## Note importante

Les données sont enregistrées **localement dans le navigateur** de chaque utilisateur : elles ne sont pas partagées automatiquement entre plusieurs personnes. Pour synchroniser le suivi entre membres de la commission, exporter le fichier JSON et se le transmettre (mail, clé USB…), puis l'importer de son côté.

**Limite du code admin** : l'application étant un fichier HTML exécuté entièrement dans le navigateur, le code y figure en clair dans la source. Ce verrou empêche une modification accidentelle, mais ne constitue pas une protection contre une personne qui ouvrirait le code source.

## Mise à jour du contenu

Les actions pré-remplies se trouvent dans la constante `DATA` en tête du script dans `index.html`. Modifier cette liste pour ajouter, retirer ou adapter les points suivis ; les statuts déjà saisis sont conservés pour les actions dont l'identifiant (`id`) ne change pas.
