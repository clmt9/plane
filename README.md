# Planner 2027 — V6.1

Application web personnelle, responsive et installable en PWA. Le projet reste statique : aucune API, aucun compte, aucun abonnement et aucun service externe ne sont nécessaires.

## Déploiement GitHub Pages

1. Décompresser l’archive et déposer **tout le contenu** à la racine du dépôt (y compris `.nojekyll`, `styles.css`, `app.js`, `sw.js`, `manifest.webmanifest` et le dossier `icons/`).
2. Dans GitHub : **Settings → Pages → Deploy from a branch**, choisir la branche et le dossier `/ (root)`.
3. Attendre la publication GitHub Pages, puis ouvrir l’URL HTTPS dans Safari sur iPhone.
4. Dans Safari, utiliser **Partager → Sur l’écran d’accueil** pour installer le raccourci PWA.

Ne pas ouvrir `index.html` depuis l’application Fichiers : le service worker et l’installation PWA nécessitent une origine HTTPS (ou localhost pour les tests).

## Données et sauvegardes

Les données sont enregistrées localement dans le navigateur (`localStorage`). Il n’y a **pas de synchronisation cloud** : les données ne suivent pas automatiquement un changement d’appareil ou de navigateur. Utiliser **Mon quotidien → Réglages & sauvegarde → Exporter** avant de changer d’appareil ou de navigateur, puis importer le fichier JSON sur le nouvel appareil.

L’import accepte les sauvegardes Planner V2 et V3 valides. Une validation est effectuée avant remplacement des données en cours ; les formats ou valeurs manifestement invalides sont refusés. Les anciennes données de la V1 sont migrées lors du premier lancement lorsqu’elles sont encore présentes.

Les données ne sont pas envoyées à un serveur. Il reste toutefois important de protéger le fichier JSON exporté : il peut contenir des informations personnelles écrites dans les notes, les contacts ou les rendez-vous.

## Fonctionnalités V6.1

- **Aujourd’hui** : tableau de bord par date, tâches avec progression réelle, trois priorités, agenda du jour et repères personnels.
- **Avancer à ton rythme** : progression calculée à partir de quatre composantes de poids égal — eau, pages lues, six habitudes et durée de sommeil renseignée. Les tâches et les trois priorités ont une progression séparée.
- **Hydratation** : dix portions de 10 cl, soit un objectif quotidien de 1 L.
- **Lecture** : objectif quotidien de 50 pages.
- **Sommeil** : durée renseignée par une jauge manipulable et au clavier ; une durée non saisie reste affichée comme non renseignée, et peut être effacée.
- **Semaine / agenda** : navigation hebdomadaire qui conserve le jour sélectionné, rendez-vous modifiables, synchronisation début/durée/fin, prise en charge des rendez-vous passant minuit et détection des chevauchements.
- **Saisie rapide** : compréhension de formats usuels comme « demain 14h », « mardi 16h30 » ou une date `JJ/MM`. Les dates impossibles sont refusées.
- **Horaires de cours** : ajout de blocs indicatifs et retrait des seuls blocs automatiques ; les rendez-vous ajoutés manuellement sont conservés.
- **Objectifs** : roue de vie, top 10 et intentions trimestrielles.
- **Mon quotidien** : notes libres, contacts, suivi des finances et factures liées aux opérations comptables.
- **Confort** : thème clair/sombre, navigation adaptée aux petits écrans, raccourci clavier Échap pour les fenêtres modales, focus visible et lien d’accès direct au contenu.
- **Sauvegarde** : export JSON (avec feuille de partage iOS lorsque le navigateur le permet), import validé et réinitialisation locale.
- **PWA** : manifeste installable, icônes et cache hors ligne des fichiers essentiels après un premier chargement réussi.

## Repères et calcul de progression

La progression « Avancer à ton rythme » est la moyenne de quatre composantes, chacune plafonnée à 100 % et comptant pour 25 % :

| Composante | Objectif utilisé |
|---|---:|
| Eau | 10 portions de 10 cl = 1 L |
| Pages lues | 50 pages |
| Habitudes | 6 cases cochées |
| Sommeil | Repère indicatif de 7 h renseignées |

Le sommeil est un suivi personnel et non un conseil médical. Les tâches et les priorités sont indépendantes de ce score. Aucune durée de sommeil n’est inventée lorsqu’elle n’a pas été renseignée.

## Limites à connaître

- Les horaires de cours proposés sont un **modèle générique** : vérifie et adapte les blocs selon tes vrais horaires.
- La saisie rapide reconnaît des formulations usuelles ; pour les cas ambigus, utilise le formulaire détaillé.
- Les rendez-vous, opérations financières et sauvegardes sont stockés sur l’appareil/navigateur utilisé. Il n’y a ni compte, ni synchronisation entre appareils.
- Les rappels et notifications système ne sont pas inclus : GitHub Pages seul ne permet pas de garantir des notifications fiables en arrière-plan sur iOS.
- Le cache hors ligne est prévu pour les fichiers essentiels de l’application après une première visite en ligne. Il ne garantit pas que toutes les fonctionnalités du navigateur, notamment le partage de fichier, fonctionnent hors ligne.
- Les suppressions de cours anciens de la V6 sont reconnues à partir de leur intitulé, jour et horaires standards. Un rendez-vous manuel parfaitement identique à ce modèle historique peut donc être interprété comme un ancien bloc automatique ; les nouveaux blocs sont marqués explicitement et les rendez-vous manuels ordinaires sont préservés.
- Les tests automatisés ont été exécutés dans Chromium avec plusieurs tailles d’écran. Une vérification finale sur l’iPhone réel reste nécessaire, notamment pour l’installation à l’écran d’accueil, le service worker, les gestes tactiles, le partage de fichier et VoiceOver.

## Mise à jour du cache PWA

À chaque publication d’une nouvelle version, incrémente la constante `CACHE` dans `sw.js` (par exemple `planner-2027-v6-2`). Cela permet au service worker de créer un nouveau cache et de supprimer les anciens caches `planner-2027-*`.

## Structure du projet

- `index.html` : structure des pages et des fenêtres modales.
- `styles.css` : design responsive et thèmes clair/sombre.
- `app.js` : logique de l’application, gestion des événements, données et sauvegardes.
- `sw.js` : cache PWA et stratégie hors ligne.
- `manifest.webmanifest` : paramètres d’installation PWA.
- `icons/` : icônes 192×192 et 512×512.
- `AUDIT.md` : audit détaillé de la version V6.1.
- `AUDIT_HISTORY_V4-V5.md` : ancien document d’audit conservé comme historique.
