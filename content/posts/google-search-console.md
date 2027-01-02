---
title: "Google Search Console : à quoi elle sert, comment l'installer et les 5 rapports à lire"
slug: google-search-console
status: future
date: '2027-01-15T07:30:00'
origin: new
categories: [seo]
keyword: "search console google"
keywords_secondaires: ["google search console", "google search console c'est quoi", "google search console connexion", "comment utiliser google search console", "google search console gratuit"]
seo_title: "Google Search Console : connexion, installation, rapports"
meta_description: "Google Search Console est gratuite et montre ce que Google sait de votre site. Connexion, choix de la propriété, 5 rapports à lire et routine de 15 minutes."
dek: "La Google Search Console est l'outil gratuit qui montre comment Google voit votre site : pages indexées, recherches qui vous affichent, clics reçus. Cinq rapports suffisent, et un quart d'heure par mois aussi."
essentiel:
  - "**Connexion** : search.google.com/search-console, avec un compte Google. C'est gratuit, sans version payante."
  - "**Propriété** : choisissez « Domaine », validé par DNS. Le préfixe d'URL oublie une partie des adresses de votre site."
  - "**À lire** : Pages, Performances, inspection d'URL, Sitemaps, actions manuelles et sécurité."
  - "**Ce qu'elle ne fait pas** : améliorer votre classement. La déclarer ne change rien à vos positions."
sources:
  - "Aide Search Console, À propos de la Search Console : https://support.google.com/webmasters/answer/9128668?hl=fr"
  - "Google Search Central, Premiers pas avec la Search Console (10 décembre 2026) : https://developers.google.com/search/docs/monitor-debug/search-console-start?hl=fr"
  - "Aide Search Console, Ajouter une propriété : https://support.google.com/webmasters/answer/34592?hl=fr"
  - "Aide Search Console, Valider la propriété de votre site : https://support.google.com/webmasters/answer/9008080?hl=fr"
  - "Aide Search Console, Rapport sur les performances : https://support.google.com/webmasters/answer/7576553?hl=fr"
  - "Aide Search Console, Outil d'inspection d'URL : https://support.google.com/webmasters/answer/9012289?hl=fr"
  - "Aide Search Console, Gérer les propriétaires et les utilisateurs : https://support.google.com/webmasters/answer/7687615?hl=fr"
---

Si vous ne deviez ouvrir qu'un seul outil SEO, ce serait celui-ci. Les autres estiment votre trafic Google. La Search Console vous donne les chiffres de Google lui-même, sur votre site, gratuitement.

Pour vous connecter : [search.google.com/search-console](https://search.google.com/search-console), avec n'importe quel compte Google. Si vous arrivez sur un écran qui vous demande d'ajouter une propriété, c'est que ce compte n'a accès à aucun site. Essayez un autre compte avant d'en créer une nouvelle.

## À quoi sert la Google Search Console ?

Elle répond à quatre questions, et à aucune autre.

| Votre question | Où regarder |
|---|---|
| Mes pages sont-elles dans Google ? | Indexation > Pages, inspection d'URL |
| Sur quelles recherches j'apparais, et qui clique ? | Performances |
| Google a-t-il un problème avec mon site ? | Sécurité et actions manuelles, e-mails d'alerte |
| Qui fait des liens vers moi ? | Liens |

Elle ne dit pas ce que les visiteurs font une fois arrivés : c'est le rôle de Google Analytics. Les deux outils n'affichent jamais le même nombre de visites, [et c'est normal](/search-console-vs-google-analytics/).

Google le précise dans son aide : il n'est **pas nécessaire** d'y être inscrit pour apparaître dans les résultats. L'inscription vous donne des yeux, pas des positions.

## Comment installer la Search Console sur son site ?

Comptez dix minutes. La seule décision importante est la première.

### 1. Choisir le bon type de propriété

| | Domaine | Préfixe d'URL |
|---|---|---|
| Ce que ça couvre | http, https, www et tous les sous-domaines | Uniquement les adresses qui commencent exactement ainsi |
| Validation | DNS, chez votre fournisseur de nom de domaine | Fichier, balise HTML, Analytics, Tag Manager ou DNS |
| Mon avis | **Le choix par défaut** | En complément, pour isoler un dossier comme /blog/ |

Le piège du préfixe d'URL : vous déclarez `https://exemple.fr` alors que votre site répond sur `https://www.exemple.fr`. Le rapport reste presque vide, et vous croyez que Google vous ignore.

### 2. Valider que le site est à vous

Pour une propriété de domaine, Google vous donne une ligne de texte à coller dans la zone DNS de votre nom de domaine (OVH, Gandi, Ionos…), dans un enregistrement de type TXT. Revenez ensuite cliquer sur « Valider ».

Ne supprimez pas cette ligne après coup. Google vérifie régulièrement qu'elle est toujours là, et l'accès expire si elle disparaît. C'est la même chose avec la balise HTML : un changement de thème l'efface, et vous perdez l'accès sans comprendre pourquoi.

### 3. Envoyer le sitemap

Dans « Sitemaps », collez l'adresse du vôtre, souvent `/sitemap_index.xml` ou `/wp-sitemap.xml` sous WordPress. Google sait trouver vos pages sans lui, mais l'envoi peut accélérer la découverte.

Ouvrez ce fichier dans votre navigateur avant de l'envoyer. Sur un guide pratique que j'édite, je réglais le sitemap dans Yoast. Celui que Google lisait sortait de Rank Math, l'autre extension active. Le problème de fond : [deux extensions SEO sur le même WordPress](/deux-extensions-seo-wordpress/).

### 4. Attendre quelques jours

La collecte commence à l'ajout de la propriété. Google parle de quelques jours avant que les données s'accumulent. Un rapport vide le lendemain n'est donc pas un problème.

## Les 5 rapports à lire, dans cet ordre

L'ordre compte : inutile d'étudier vos clics si vos pages ne sont pas indexées.

### 1. Sécurité et actions manuelles

Dix secondes. Vous voulez lire « Aucun problème détecté » deux fois. Sinon, tout le reste attend : une action manuelle peut retirer une partie du site, ou tout le site, des résultats.

### 2. Indexation > Pages

Comparez le nombre de pages indexées au nombre de pages que **vous voulez** voir dans Google. L'écart seul ne dit rien : des pages exclues, tout site en a, et c'est souvent volontaire.

Ouvrez ensuite les motifs. Deux méritent votre attention :

- **Explorée, actuellement non indexée** : Google a lu la page et ne l'a pas retenue. C'est souvent une question de contenu. [Comment je traite ce statut](/exploree-actuellement-non-indexee/).
- **Détectée, actuellement non indexée** : Google connaît l'adresse et n'est pas encore passé. Regardez vos liens internes.

### 3. Performances

Cochez les quatre cases en haut du graphique : clics, impressions, CTR, position. Par défaut, le rapport couvre trois mois.

La lecture utile commence quand vous croisez deux onglets. Cliquez sur une page, puis passez sur « Requêtes » : vous voyez les recherches qui affichent **cette** page.

Un exemple avec ce site. Sur 90 jours arrêtés au 19 décembre 2026, la Search Console lui comptait 6 370 impressions et 12 clics. Un tableau de bord se contenterait de « faible trafic ». En filtrant par page, le diagnostic change : trois pages totalisaient près de 2 400 impressions sans un seul clic, entre la 55e et la 78e position. Google les jugeait dans le sujet, pas assez bonnes. Je les ai donc réécrites.

Méfiez-vous de la position moyenne, qui mélange tout. J'ai détaillé [ce qu'elle mesure vraiment](/position-moyenne-search-console/).

### 4. Inspection d'URL

La barre tout en haut. Collez une adresse de votre site et vous saurez si elle est indexée, quand Google est passé pour la dernière fois et quelle version il a retenue.

La date d'exploration est l'information la plus sous-estimée de l'outil. Une page réécrite en novembre et explorée pour la dernière fois en septembre est encore jugée sur son ancienne version.

Le bouton « Demander une indexation » met la page dans une file. Google annonce jusqu'à une ou deux semaines, sans promettre le résultat. Gardez-le pour les pages importantes, il y a une limite quotidienne.

### 5. Performances dans l'IA générative

Ce rapport isole vos impressions et vos clics dans les AI Overviews et le Mode IA. S'il n'apparaît pas dans votre menu, votre site n'y a pas encore assez de visibilité. Le mode d'emploi est dans [le rapport IA générative](/search-console-rapport-ia/).

## Ma routine : 15 minutes par mois

Google conseille d'y passer environ une fois par mois et prévient par e-mail en cas de problème. Je suis d'accord, et voici comment je découpe ce quart d'heure :

1. **Actions manuelles et sécurité** : rien à signaler ? On avance.
2. **Pages** : la courbe des pages indexées a-t-elle décroché ? Quel motif d'exclusion grossit ?
3. **Performances, comparaison 28 jours contre les 28 précédents**, onglet Pages, trié par différence de clics. Notez les trois plus fortes baisses.
4. **Ces trois pages**, onglet Requêtes : la position a-t-elle baissé, ou seulement le CTR ? Ce ne sont pas les mêmes corrections.
5. **Une action**, une seule, à faire avant le mois prochain.

L'ouvrir tous les matins rend surtout nerveux. Les derniers jours affichés sont provisoires, et un lundi ne se compare pas à un dimanche.

Pour trier les requêtes sans tableur, servez-vous du filtre « Expression régulière ». Mon [générateur de regex](/outils-seo/regex-search-console/) écrit les plus courantes : questions, marque, longue traîne.

## Ce que la Search Console ne vous dira pas

- **Toutes vos requêtes.** Google masque les recherches trop rares pour protéger la vie privée. Le total des clics dépasse donc la somme des lignes du tableau.
- **Le passé lointain.** L'historique s'arrête à 16 mois. Exportez une fois par an, ou passez par [l'API](/search-console-api/).
- **Vos concurrents.** Vous ne voyez que vos sites.
- **Le pourquoi.** Elle montre une baisse, jamais sa cause. Pour la chercher méthodiquement, j'ai écrit [un diagnostic de baisse de trafic](/baisse-trafic-google-diagnostic/).

## Donner accès à quelqu'un sans tout lui confier

Passez par Paramètres > Utilisateurs et autorisations. Pour un prestataire, l'accès **complet** suffit presque toujours : il voit toutes les données et réalise certaines actions, mais ne peut pas ajouter d'autres personnes.

Ne donnez jamais votre mot de passe Google, et restez propriétaire validé vous-même. Quand le seul propriétaire validé est une agence et que la collaboration s'arrête, il faut tout revalider.

<section class="faq" markdown="1">

## Questions fréquentes

### La Google Search Console est-elle gratuite ?

Oui, entièrement. Il n'existe pas de version payante, quelle que soit la taille du site.

### Quelle est la différence entre Search Console et Google Analytics ?

La Search Console s'arrête au clic dans Google. Analytics commence à l'arrivée sur le site, toutes sources confondues.

### Pourquoi ma Search Console est-elle vide ?

Trois causes fréquentes : la propriété vient d'être créée, le préfixe d'URL ne correspond pas à l'adresse réelle du site, ou vos pages ne sont pas indexées. Vérifiez dans cet ordre.

### Faut-il déclarer son site sur Bing aussi ?

Oui, cela prend cinq minutes : Bing Webmaster Tools sait importer vos sites depuis la Search Console. [Voici comment](/bing-webmaster-tools-indexnow/).

### Peut-on suivre Instagram ou YouTube dans la Search Console ?

Google déploie progressivement des « propriétés de plate-forme » pour Instagram, TikTok, X et YouTube. Elles montrent les performances de ces comptes dans la recherche Google, pas vos statistiques sur le réseau lui-même. L'option peut ne pas être encore visible chez vous.

</section>

## Sources

- Aide Search Console, « À propos de la Search Console » : [support.google.com](https://support.google.com/webmasters/answer/9128668?hl=fr)
- Google Search Central, « Premiers pas avec la Search Console », mis à jour le 10 décembre 2026 : [developers.google.com](https://developers.google.com/search/docs/monitor-debug/search-console-start?hl=fr)
- Aide Search Console, types de propriétés : [support.google.com](https://support.google.com/webmasters/answer/34592?hl=fr)
- Aide Search Console, validation : [support.google.com](https://support.google.com/webmasters/answer/9008080?hl=fr)
- Aide Search Console, rapport sur les performances : [support.google.com](https://support.google.com/webmasters/answer/7576553?hl=fr)
- Aide Search Console, inspection d'URL : [support.google.com](https://support.google.com/webmasters/answer/9012289?hl=fr)
- Aide Search Console, utilisateurs et autorisations : [support.google.com](https://support.google.com/webmasters/answer/7687615?hl=fr)
- Données de ce site : Search Console, 90 jours au 19 décembre 2026.
