---
title: "Baisse de trafic Google : le diagnostic en 5 étapes, et les annotations GA4"
slug: baisse-trafic-google-diagnostic
status: future
date: 2026-12-30T07:30:00
origin: new
categories: [seo]
keyword: "baisse de trafic google"
keywords_secondaires:
  - "baisse de trafic seo"
  - "diagnostic baisse de trafic"
  - "annotations ga4"
  - "comparer périodes search console"
dek: "Une courbe qui chute ne dit rien de sa cause. La méthode officielle de Google pour distinguer une mise à jour, un problème technique, la saisonnalité ou un simple bug de rapport, en cinq étapes dans la Search Console, avec des annotations dans GA4 pour garder la mémoire des événements."
seo_title: "Baisse de trafic Google : diagnostic en 5 étapes (Search Console)"
meta_description: "Comment diagnostiquer une baisse de trafic Google : 16 mois de données, comparaison de périodes, types de recherche, pages touchées, annotations GA4."
essentiel:
  - "Google distingue **six causes** : mise à jour de l'algorithme, problème technique, sécurité, spam, saisonnalité ou intérêts qui changent, migration. Une courbe sans cause identifiée ne justifie aucun changement radical."
  - "Après une **petite baisse de position** (de la 2e à la 4e place par exemple), Google déconseille de faire des changements radicaux si la page marche déjà."
  - "La méthode tient en **cinq étapes** : 16 mois de données, comparaison à une période équivalente, types de recherche séparés, position moyenne, motifs dans les pages touchées."
  - "**GA4 propose des annotations** (1 000 par propriété) : à créer à chaque déploiement, mise à jour Google ou migration, pour dater les ruptures."
---

« Mon trafic a chuté de 30 %. » La phrase est souvent suivie d'une cause affirmée, la dernière mise à jour de Google, alors qu'elle n'a été vérifiée contre rien. Google publie une méthode de diagnostic dans sa documentation : « Debugging drops in Google Search traffic ». Je l'ai relue le 4 décembre 2026 (la page n'affiche pas de date de mise à jour), avec la documentation de la Search Console et de GA4.

## À quoi ressemble chaque type de baisse ?

Google propose d'identifier d'abord la forme de la courbe.

| Forme de la courbe | Cause la plus probable d'après Google |
|---|---|
| Chute brutale sur tout le site | Mise à jour de l'algorithme, problème de sécurité ou de spam |
| Creux qui revient chaque année | Saisonnalité |
| Baisse progressive, ou sur un groupe de pages | Problème technique, intérêts qui changent |
| Écart entre deux outils, sans changement réel | Bug ou changement de traitement des données : consulter la page « Data anomalies » de la Search Console |

<figure class="alignright">
<img src="media/baisse-trafic-boussole.webp" alt="Boussole posée sur une carte, image de l'orientation dans un diagnostic" loading="lazy">
<figcaption>Photo : Vintage RS, CC0 (StockSnap).</figcaption>
</figure>

## Quelles sont les six causes possibles ?

| Cause | À vérifier | Où |
|---|---|---|
| **Mise à jour de l'algorithme** | Date de la baisse comparée au calendrier des mises à jour | [Calendrier officiel](/mises-a-jour-google-2026-calendrier/) |
| **Problème technique** | Serveur, robots.txt, pages introuvables, `noindex` mal placé | Rapports « Statistiques sur l'exploration » et « Indexation des pages » |
| **Sécurité** | Malware, hameçonnage, avertissements affichés | Rapport « Problèmes de sécurité » |
| **Spam** | Détection automatique ou action manuelle | Rapport « Actions manuelles » |
| **Saisonnalité, intérêts qui changent** | Requêtes en baisse comparées dans Google Trends | Rapport Performances, puis Trends |
| **Migration** | Fluctuations pendant la ré-exploration, quelques semaines pour un site moyen | Guide de migration de Google |

À propos de la mise à jour de l'algorithme, Google écrit qu'il n'y a peut-être « rien de fondamentalement faux » dans votre contenu. Pour une **petite baisse de position** (de la position 2 à la 4, par exemple), le trafic recule sans grand changement d'impressions : ces fluctuations sont normales et réversibles, et Google conseille d'éviter les changements radicaux si la page marche déjà bien. Pour une **grosse baisse** (du top 10 à la position 29 sur de nombreux termes), il recommande d'évaluer le site entier avec les critères du contenu utile, voir [la grille d'audit de contenu](/audit-contenu-grille-google/), et de patienter quelques semaines avant de réanalyser, sans garantie de retour.

## Comment mener le diagnostic dans la Search Console ?

Google propose cinq étapes dans le rapport Performances. Les voici avec les gestes exacts.

<figure class="alignleft">
<img src="media/baisse-trafic-loupe.webp" alt="Enfant qui observe attentivement avec une loupe" loading="lazy">
<figcaption>Photo : SimonXIX, CC BY 2.0 (Flickr).</figcaption>
</figure>

| Étape | Geste | Ce qu'on cherche |
|---|---|---|
| 1. **Allonger la période** | Date > « 16 derniers mois » | Une baisse qui revient chaque année (fêtes, tendance) |
| 2. **Comparer à une période équivalente** | Date > onglet Comparer > « 3 derniers mois par rapport à la période précédente » ou « d'une année sur l'autre » | Écarts par requête, page, pays, appareil |
| 3. **Séparer les types de recherche** | Filtre type de recherche : Web, Images, Vidéos, Actualités | Une baisse limitée à un seul type |
| 4. **Suivre la position moyenne** | Activer « Position moyenne » | Une baisse de position, ou impressions stables mais clics en baisse (problème de titre ou d'extrait, ou concurrent avec un résultat enrichi) |
| 5. **Chercher les motifs dans les pages** | Tableau « Pages », trier par différence de clics | Tout le site (voir l'indexation) ou un groupe de pages (outil d'inspection d'URL) |

Quelques précisions utiles de l'aide de la Search Console :

- La **comparaison** ajoute une colonne « Différence ». Une seule comparaison est active à la fois.
- Pour comparer deux périodes, utilisez une granularité **hebdomadaire ou mensuelle** pour neutraliser l'effet du jour de la semaine.
- Les données les plus récentes sont **préliminaires** (ligne pointillée) et peuvent changer dans les heures qui suivent.
- Au-delà de 16 mois, il faut passer par l'API Search Analytics ou l'export en masse.
- Les filtres sur une requête ou une URL peuvent modifier les totaux, à cause de la troncature des données et des requêtes anonymisées.

Google rappelle aussi qu'il ne faut pas trop se focaliser sur la position absolue : « Impressions and clicks are ultimately the measure of success ». Si vous cherchez ce que vaut la position moyenne, voir [la position moyenne de la Search Console](/position-moyenne-search-console/).

## Comment garder la mémoire des événements avec les annotations GA4 ?

La plupart des baisses « inexpliquées » le sont parce que personne n'a noté ce qui s'est passé : refonte, changement de balisage, déploiement, campagne. GA4 propose des **annotations** dans les rapports, d'après l'aide de Google.

| Point | Détail |
|---|---|
| Rôles | Analyste ou supérieur pour créer, modifier, supprimer ; lecteur pour voir |
| Limite | 1 000 annotations par propriété |
| Création | Rapports > clic droit sur un point d'un graphique en courbes > « Ajouter une annotation » |
| Contenu | Titre (60 caractères maximum), description (150 maximum), date ou plage de dates, couleur |
| Visibilité | Visible sur tous les rapports et cartes avec graphique en courbes |
| Gestion globale | Admin > Affichage des données > Annotations (créer, modifier, supprimer, exporter) |
| Annotations système | GA peut en créer pour des événements affectant les données ; elles ne sont pas modifiables |

L'aide ne dit pas si les annotations sont disponibles dans les Explorations. Mon usage, qui reste une préférence : annoter une date unique plutôt qu'une plage, comme Google le conseille lorsque beaucoup d'annotations se chevauchent, et décrire en 150 caractères ce qui a changé.

À noter : GA4 ne reflète que les visites avec le suivi activé, alors que la Search Console mesure les affichages et clics dans Google. Les deux n'ont aucune raison de coïncider exactement. Voir [Search Console contre Google Analytics](/search-console-vs-google-analytics/).

## Que faire une fois la cause identifiée ?

| Cause identifiée | Action |
|---|---|
| Problème technique | Corriger, puis demander une validation dans le rapport concerné |
| Mise à jour de l'algorithme, grosse baisse | Évaluer le site avec la grille de Google, améliorer le fond, attendre quelques semaines |
| Mise à jour, petite baisse | Ne rien changer de radical |
| Saisonnalité | Comparer d'une année sur l'autre, ne rien corriger |
| Problème de titre ou d'extrait | Retravailler titre et meta description sur les pages concernées |
| Spam ou sécurité | Suivre la procédure du rapport de la Search Console |

<section class="faq" markdown="1">

## Questions fréquentes

### Comment savoir si ma baisse vient d'une core update ?

Comparez la date de la baisse avec la liste officielle des mises à jour, et vérifiez que la chute touche beaucoup de requêtes. Google précise qu'une baisse après une mise à jour ne signifie pas forcément qu'il y a un problème dans votre contenu.

### Combien de temps attendre avant de réanalyser ?

Google parle de quelques semaines après des changements de fond, sans garantie de retour.

### GA4 a-t-il des annotations ?

Oui, dans les rapports avec graphique en courbes : 1 000 par propriété, titre de 60 caractères et description de 150 au maximum.

### Combien d'historique garde la Search Console ?

Le guide de Google parle de 16 mois pour le rapport Performances ; au-delà, il faut l'API ou l'export en masse.

</section>

## Sources

- Google Search Central, [« Debugging drops in Google Search traffic »](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops), consultée le 4 décembre 2026.
- Google, Aide Search Console, [« Performance report (Search results) »](https://support.google.com/webmasters/answer/7576553) et pages associées sur le filtrage et la comparaison, consultées le 4 décembre 2026.
- Google, Aide Analytics, [« About annotations »](https://support.google.com/analytics/answer/15884203), consultée le 4 décembre 2026.
- Google, [Search Status Dashboard, historique « Ranking »](https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history).
