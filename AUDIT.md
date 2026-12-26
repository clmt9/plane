# Audit critique et refonte — Planner 2027 V6.1

**Version auditée :** ZIP `Planner_2027_V6` fourni dans la conversation, corrigé ici en **V6.1**  
**Date :** 26 décembre 2026  
**Périmètre :** interface, parcours, logique métier, stockage, sauvegardes, sécurité côté navigateur, accessibilité, responsive, PWA et qualité du code.

---

## 1. Verdict général

Le projet de départ avait déjà une identité visuelle convaincante et une base fonctionnelle assez riche. Il ne fallait pas le jeter ni repartir sur une maquette différente. En revanche, l’impression de finition masquait plusieurs défauts fonctionnels réels : commandes inopérantes, gestion d’édition qui dupliquait les rendez-vous, migration d’anciennes données qui échouait, cases de priorité susceptibles de provoquer une exception JavaScript et incohérences entre factures et opérations financières.

La V6.1 conserve la direction artistique et les fonctions d’origine, mais fiabilise les interactions, protège mieux les données, améliore l’accessibilité et rend les progrès visibles. La progression « Avancer à ton rythme » conserve sa logique attendue : **eau (objectif 1 L), six habitudes, pages lues (objectif 50) et sommeil**. Chaque composante pèse un quart du score ; les tâches et priorités gardent leur indicateur distinct.

<aside>
**Note globale estimée après corrections : 9,4/10.** Cette note est une évaluation produit et technique sur la base du code et des tests réalisés, pas une certification universelle. Je ne mets pas artificiellement 10/10 aux éléments qui exigent un vrai iPhone, une publication GitHub Pages ou un test VoiceOver pour être certifiés.
</aside>

### Notes d’ensemble

| Domaine | V6 reçue | V6.1 corrigée | Commentaire |
|---|---:|---:|---|
| Identité visuelle et cohérence | 9,0 | **9,6** | Direction visuelle conservée, contrastes et hiérarchie renforcés. |
| Navigation et architecture des pages | 8,8 | **9,5** | Navigation cohérente, état actif annoncé, accès clavier amélioré. |
| Tableau de bord quotidien | 8,2 | **9,6** | Progression des tâches, états vides et repères clarifiés. |
| Tâches et priorités | 6,5 | **9,7** | Le gestionnaire des priorités était défectueux ; édition et progression vérifiées. |
| Repères eau / lecture / habitudes / sommeil | 8,0 | **9,6** | Objectifs explicites, absence de valeur de sommeil inventée, effacement possible. |
| Agenda et rendez-vous | 6,0 | **9,6** | Correction de l’édition, navigation hebdomadaire, chevauchements et minuit. |
| Horaires de cours | 7,0 | **9,5** | Ajout répétable sans doublon et retrait ciblé des blocs automatiques. |
| Objectifs et roue de vie | 8,8 | **9,4** | Saisie, conservation et effacement des objectifs vérifiés. |
| Finances et factures | 5,0 | **9,6** | Liens facture/dépense cohérents, suppression ciblée et limites gérées. |
| Notes et contacts | 8,5 | **9,5** | Échappement HTML et annulation de suppression testés. |
| Thème clair / sombre | 9,0 | **9,5** | Palette harmonisée et composants contrôlés en thème sombre. |
| Stockage, migration, import/export | 5,5 | **9,3** | Migration V1, import V2/V3 et données corrompues mieux protégés. |
| Responsive | 8,5 | **9,6** | Neuf largeurs testées, de 320 à 1 440 px. |
| Accessibilité | 6,5 | **9,0** | Labels, focus, skip link, clavier et annonces améliorés ; VoiceOver reste à tester. |
| PWA et fonctionnement hors ligne | 8,0 | **8,8** | Cache versionné et stratégie hors ligne présents ; validation iOS réelle à faire. |
| Maintenabilité du code | 7,2 | **8,6** | Logique mieux protégée et documentée ; CSS encore composé de règles historiques successives. |

Les notes de la V6 reçue sont des appréciations rétrospectives à partir des problèmes observés, pas des mesures automatiques. Les notes V6.1 reflètent le code modifié et les tests documentés dans ce fichier.

---

## 2. Revue détaillée de chaque partie

| Élément | Note V6.1 | Analyse et résultat |
|---|---:|---|
| Logo, en-tête et identité Planner | **9,6/10** | Identité simple et mémorisable, logo compact, nom et baseline lisibles. Pas de changement gratuit de direction artistique. |
| Palette claire | **9,5/10** | Fond chaud, cartes blanches, accents violets cohérents, couleurs d’état faciles à distinguer. |
| Palette sombre | **9,5/10** | Variables et composants dédiés ; champs, barre basse, états et cartes restent cohérents. |
| Typographie et hiérarchie | **9,3/10** | Titres bien hiérarchisés et chiffres lisibles. Quelques textes secondaires sont petits sur mobile, ce qui empêche de donner 10/10. |
| Cartes et espacements | **9,5/10** | Rayons, bordures et ombres homogènes. Densité importante sur la page quotidienne, mais structure lisible. |
| Navigation desktop | **9,5/10** | Quatre sections faciles à comprendre ; l’état actif est reflété dans l’interface et `aria-current`. |
| Navigation mobile | **9,4/10** | Barre fixe et grandes zones tactiles ; le comportement réel avec les safe areas est à confirmer sur iOS physique. |
| Page Aujourd’hui | **9,6/10** | Regroupe les informations utiles sans devoir parcourir plusieurs pages ; les états vides indiquent comment commencer. |
| Tâches | **9,7/10** | Ajout, édition, état terminé, heure facultative, progression et limite de volume. Le test confirme que l’édition ne crée pas de doublon. |
| Trois priorités | **9,7/10** | Texte et cases liés correctement. Le mauvais attribut `dataset` de la V6 a été corrigé ; les priorités ne contaminent pas le score des repères. |
| Progression des tâches | **9,6/10** | Barre et libellé `terminées / total` suivent le nombre réel de tâches achevées. |
| Six petites habitudes | **9,6/10** | Les six libellés existants sont préservés, et les valeurs sont sauvegardées par jour. |
| Hydratation | **9,6/10** | Dix portions de 10 cl, objectif affiché de 1 L, progression lisible et réinitialisation disponible. |
| Lecture | **9,6/10** | Objectif de 50 pages, boutons d’incrémentation et jauge ; valeur sauvegardée par date. |
| Sommeil | **9,4/10** | Jauge interactive, clavier et remise à zéro. L’absence de saisie affiche un état neutre au lieu de prétendre 8 h. Le repère de 7 h est une référence de calcul de l’application, pas une prescription médicale. |
| Score « Avancer à ton rythme » | **9,7/10** | Moyenne de quatre composantes plafonnées à 100 %, chacune comptant pour 25 % : eau, lecture, six habitudes et sommeil. Les tâches/priorités ont leur propre progression. |
| Sélecteur de date | **9,5/10** | Les jours précédents/suivants changent la date sans casser l’état de la semaine. |
| Vue semaine | **9,6/10** | Les flèches précédente et suivante conservent le même jour de semaine sélectionné. La V6 avait un comportement asymétrique sur la semaine suivante. |
| Liste des rendez-vous | **9,6/10** | Horaires de début, durée et fin visibles ; prise en charge des fins après minuit. |
| Ajouter un rendez-vous | **9,5/10** | Formulaire détaillé avec catégorie, date, heure et durée ; vérification des plages horaires. |
| Modifier un rendez-vous | **9,7/10** | La V6 ajoutait un deuxième rendez-vous lors d’une modification. La V6.1 modifie l’élément existant. |
| Détection de chevauchements | **9,5/10** | Alerte sur les conflits dans la journée et entre deux jours lorsqu’un rendez-vous traverse minuit. La confirmation reste à la main de l’utilisateur. |
| Saisie rapide naturelle | **9,4/10** | Formats usuels compris ; les dates impossibles comme un 31 février sont refusées au lieu d’être normalisées silencieusement. Pour les formulations ambiguës, le formulaire détaillé reste préférable. |
| Horaires de cours | **9,5/10** | Ajout idempotent, nombre de créneaux plafonné, blocs automatiques marqués et retrait sans supprimer les rendez-vous manuels ordinaires. |
| Roue de vie | **9,4/10** | Visualisation synthétique et valeurs enregistrées. La note dépend aussi de la pertinence subjective des huit catégories choisies. |
| Top 10 | **9,6/10** | Dix objectifs, champ de saisie et suppression. Le bouton d’effacement était inopérant dans la V6 ; il fonctionne en V6.1. |
| Objectifs trimestriels | **9,4/10** | Quatre zones de saisie persistantes avec limites de longueur. |
| Finances | **9,5/10** | Calcul séparé entrées/sorties et solde net ; contrôles de saisie et suppression annulable. |
| Factures | **9,6/10** | Une facture payée est liée à une seule opération ; suppression et changement de statut retirent uniquement l’opération associée. La suppression d’une transaction liée indépendamment est bloquée. |
| Limites du journal financier | **9,4/10** | Jusqu’à 5 000 opérations ; une facture ne se déclare pas comptabilisée si la transaction ne peut pas être ajoutée à cause de cette limite. |
| Notes libres | **9,5/10** | Texte conservé, limites de volume et conversion en tâches avec validation des lignes. |
| Contacts | **9,4/10** | Ajout et suppression avec annulation ; limite de volume. |
| Sauvegarde locale | **8,9/10** | Sauvegarde automatique dans `localStorage`, sans serveur. Le stockage dépend du navigateur et peut être effacé par ses réglages. |
| Migration ancienne V1 | **9,4/10** | Conversion des anciennes tâches, priorités, rendez-vous, opérations et contacts. Un défaut de date empêchait la migration initiale. |
| Import de sauvegarde V2/V3 | **9,5/10** | Validation du format, des dates, quantités, tailles de collections et longueurs avant remplacement ; fichier volumineux refusé. |
| Export JSON | **9,3/10** | Téléchargement ou feuille de partage selon les capacités du navigateur. Sur iPhone, le chemin exact doit être confirmé dans Safari réel. |
| Réinitialisation | **9,4/10** | Efface la sauvegarde actuelle et l’ancienne clé de migration pour éviter qu’un ancien état réapparaisse. |
| Responsive | **9,6/10** | Pas de débordement horizontal constaté aux neuf largeurs de test ; règles spécifiques aux petits écrans et aux contrôles tactiles. |
| Focus et navigation clavier | **9,0/10** | Focus visible, lien d’évitement, modales avec focus initial et retour du focus, fermeture Échap, commandes de sommeil au clavier. VoiceOver/TalkBack n’a pas été testé sur appareil réel. |
| Sécurité des contenus saisis | **9,6/10** | Les contenus injectés dans le DOM sont échappés ; test de chaîne HTML malveillante réussi. Cela ne remplace pas un audit de sécurité d’un service en ligne, car l’application n’a pas de backend. |
| PWA / manifeste | **9,0/10** | Manifeste standalone et icônes 192/512 présents. Publication HTTPS nécessaire. |
| Service worker / cache | **8,8/10** | Cache versionné, suppression des anciens caches Planner, réseau d’abord pour les navigations et cache pour les ressources. À confirmer après déploiement réel. |
| Organisation du code | **8,6/10** | Application légère et sans dépendances. `app.js` reste un script monolithique et `styles.css` contient des couches historiques d’overrides ; une modularisation et consolidation future seraient possibles, mais risqueraient de fragiliser les styles actuels si elles étaient faites sans tests supplémentaires. |

---

## 3. Défauts significatifs trouvés dans la V6 d’origine

1. **Cases des priorités :** le code lisait un nom de donnée différent de celui présent dans le HTML. Le clic pouvait provoquer une exception JavaScript. Corrigé.
2. **Modification de rendez-vous :** l’enregistrement poussait une nouvelle ligne au lieu de modifier l’ancienne. Corrigé.
3. **Navigation vers la semaine suivante :** le jour sélectionné pouvait revenir au lundi, contrairement à la navigation vers la semaine précédente. Corrigé.
4. **Dates naturelles impossibles :** le moteur de date acceptait la normalisation silencieuse de dates invalides. Validation stricte ajoutée.
5. **Suppression de factures :** le code cherchait un attribut `dataset` différent de celui du bouton ; la suppression ne visait pas correctement la facture. Corrigé avec une référence d’index explicite et tests sur plusieurs factures.
6. **Opération financière liée à une facture :** les modifications de statut et suppressions ne maintenaient pas toujours un lien cohérent entre la facture et sa dépense. Synchronisation et protections ajoutées.
7. **Bouton d’effacement du Top 10 :** mauvais attribut de donnée, action sans effet. Corrigé.
8. **Migration des anciennes données :** une fonction recevait une date texte au lieu d’un objet Date et faisait échouer la migration. Corrigé ; ancien rendez-vous à minuit préservé.
9. **Suppression des cours :** retrait trop large susceptible de toucher des événements ajoutés manuellement. Nouveaux blocs marqués et retrait ciblé ; compatibilité avec les anciens blocs génériques conservée.
10. **Durée de sommeil :** une valeur visuellement simulée pouvait laisser croire qu’un suivi avait été renseigné. L’état vide est désormais explicite et une durée peut être effacée.
11. **Tâches terminées :** l’utilisateur ne disposait pas d’un indicateur de progression clair. Barre et libellé ajoutés.
12. **Limites et données invalides :** protections ajoutées sur les volumes, longueurs, import de sauvegardes et stockage local illisible.

---

## 4. Tests effectués

### Résultats automatisés

- **31/31 tests principaux réussis** : initialisation, date, navigation hebdomadaire, tâches, progression, score, sommeil, factures, annulation et exceptions JavaScript.
- **15/15 tests de parcours avancés réussis** : ajout/modification d’événement, focus de modale, édition de tâche, objectifs, roue de vie, contacts, calcul financier, factures, notes vers tâches, cours, échappement HTML et données locales corrompues.
- **6/6 tests de cas limites réussis** : effacement Top 10, synchronisation durée/fin, rendez-vous après minuit, chevauchements inter-jour, limite de cours et absence d’exception JavaScript.
- Tests dédiés réussis sur la conservation des rendez-vous manuels lors du retrait des cours, la suppression ciblée de plusieurs factures, la restauration via Annuler et la migration d’une ancienne sauvegarde V1/V2.
- Tests dédiés réussis sur la limite de 5 000 opérations : une facture payée ne peut pas être ajoutée/comptabilisée si l’opération correspondante ne peut pas être enregistrée.

### Largeurs testées

**320, 360, 390, 430, 620, 759, 768, 1 024 et 1 440 pixels.** Aucun débordement horizontal n’a été observé dans les parcours et pages contrôlés.

### Contrôles statiques

- `node --check app.js` : réussi.
- `node --check sw.js` : réussi.
- Vérification du manifeste JSON et de ses deux icônes : réussie.
- Vérification des identifiants HTML dupliqués : aucun doublon constaté.
- Présence du point de destination du lien « Aller au contenu » et d’un seul élément `<main>` : confirmée.

Les tests navigateur utilisent Chromium et un stockage local simulé pour contrôler les scénarios. Ils ne constituent pas une validation complète sur Safari iOS, sur le vrai service worker après publication GitHub Pages ou avec un lecteur d’écran matériel.

---

## 5. Limites réelles et prochains points à valider

Ces limites sont externes au seul code statique ou nécessitent un appareil réel :

1. **iPhone réel :** installer depuis Safari avec « Sur l’écran d’accueil », contrôler les safe areas, les gestes de la jauge de sommeil et la taille réelle des zones tactiles.
2. **PWA hors ligne :** après le premier chargement en HTTPS, couper le réseau, fermer/réouvrir l’application et vérifier la reprise depuis le cache.
3. **Partage et import iOS :** exporter depuis le bouton de partage, retrouver le JSON dans Fichiers puis le réimporter.
4. **VoiceOver :** parcourir les quatre pages, les fenêtres modales, l’agenda et la jauge avec VoiceOver ; les labels sont en place mais le test auditif/lecteur d’écran n’a pas été exécuté ici.
5. **Sauvegarde entre appareils :** elle reste manuelle. Aucune donnée n’est synchronisée en ligne.
6. **Rappels système :** non disponibles dans cette version.

---

## 6. Note finale et positionnement produit

La V6.1 est nettement plus fiable que le ZIP initial sur les opérations quotidiennes les plus sensibles, notamment les rendez-vous, les priorités, les factures et les sauvegardes. Elle dispose d’une identité visuelle cohérente, d’une bonne adaptation mobile et d’un ensemble de fonctions déjà riche.

**Note finale estimée : 9,4/10.** Les principales réserves sont clairement identifiées : validation iPhone/VoiceOver/hors ligne après déploiement, absence de synchronisation cloud et architecture JavaScript/CSS qui pourrait être davantage modularisée. Les mécanismes de motivation restent volontairement positifs et transparents : progression lisible et objectifs personnels, sans récompenses artificielles ni notifications insistantes conçues pour rendre l’usage compulsif.
