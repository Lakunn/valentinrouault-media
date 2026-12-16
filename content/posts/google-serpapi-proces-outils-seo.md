---
title: "Google contre SerpApi : troisième plainte, et ce que ça change pour vos outils SEO"
slug: google-serpapi-proces-outils-seo
status: future
date: '2026-12-17T07:30:00'
origin: new
categories: [actus-seo]
keyword: "google serpapi"
keywords_secondaires: ["procès google serpapi", "scraping google résultats", "searchguard google", "outils de suivi de position google"]
seo_title: "Google contre SerpApi : la 3e plainte et vos outils SEO"
meta_description: "Google a déposé le 10 décembre 2026 sa troisième plainte contre SerpApi, après deux rejets. Chronologie, ce qui est en jeu, et ce que je vérifierais."
dek: "Google a déposé le 10 décembre 2026 une troisième version de sa plainte contre SerpApi, le service qui revend les résultats de recherche aspirés. Les deux premières ont été rejetées. Le procès compte moins que ce qu'il révèle : Google ferme l'accès à ses résultats, et une partie de vos outils SEO en dépend."
essentiel:
  - "**Le procès** : Google attaque SerpApi depuis décembre 2025 pour contournement de son système anti-robots, sur le fondement du DMCA américain. Deux versions de la plainte ont été rejetées, le 20 juillet et le 9 novembre 2026."
  - "**La nouvelle plainte** (10 décembre 2026) nomme Getty Images et Musixmatch comme partenaires dont Google protégerait les contenus. SerpApi doit répondre avant le 11 janvier 2027."
  - "**Pour vous** : suivi de positions, analyse de SERP et outils de visibilité dans les IA reposent souvent sur ce type de collecte. Leur prix et leur fiabilité dépendent de cette bataille."
  - "**Mon conseil** : traitez la Search Console comme la donnée de référence et sachez d'où viennent les données de chacun de vos outils."
sources:
  - "Search Engine Roundtable, Google Takes Another Swing at SerpApi With Second Amended Scraping Lawsuit (décembre 2026) : https://www.seroundtable.com/google-vs-serpapi-lawsuit-ammend-42756.html"
  - "PPC Land, Google names Getty and Musixmatch in its third swing at SerpApi (décembre 2026) : https://ppc.land/google-names-getty-and-musixmatch-in-its-third-swing-at-serpapi/"
  - "SerpApi, Court dismisses Google's amended complaint against SerpApi (novembre 2026) : https://serpapi.com/blog/court-dismisses-googles-amended-complaint-against-serpapi/"
  - "Search Engine Land, Google loses key DMCA claims against SerpApi in scraping lawsuit (juillet 2026) : https://searchengineland.com/google-loses-key-dmca-claims-against-serpapi-in-scraping-lawsuit-483185"
  - "Search Engine Journal, Google amends SerpApi suit with content licensing terms (août 2026) : https://www.searchenginejournal.com/google-amends-serpapi-suit-with-content-licensing-terms/585505/"
  - "CourtListener, dossier Google LLC v. SerpApi LLC, 4:25-cv-10826-YGR (N.D. Cal.) : https://www.courtlistener.com/?q=Google+v.+SerpApi"
---

Google a déposé le 10 décembre 2026 sa troisième version de plainte contre SerpApi, une société texane qui revend, sous forme d'API, les résultats de recherche Google qu'elle collecte automatiquement. La juge fédérale de Californie a rejeté les deux premières versions. Je ne crois pas que l'issue du procès soit le plus important. Ce qui compte pour vous, c'est que Google ferme l'accès à ses résultats depuis deux ans, et qu'une partie de vos outils SEO vit de cet accès.

## Ce que Google reproche à SerpApi

Google ne poursuit pas SerpApi pour le scraping en lui-même. Il invoque une disposition du **DMCA**, la loi américaine sur le droit d'auteur, qui interdit de **contourner une mesure technique** protégeant des œuvres. La mesure en question est SearchGuard, le système anti-robots que Google a déployé sur son moteur à partir de janvier 2025 (c'est lui qui rend JavaScript obligatoire pour afficher les résultats).

Le raisonnement de Google : ses pages de résultats contiennent des contenus protégés (images, extraits, paroles de chansons) qu'il diffuse sous licence ; en contournant SearchGuard, SerpApi contourne une protection de ces œuvres. Le point faible, c'est que la loi protège les **titulaires des droits**, et la juge a reproché deux fois à Google de ne pas démontrer que ces titulaires l'avaient autorisé à protéger leurs contenus de cette façon.

## La chronologie

| Date | Étape |
|---|---|
| Janvier 2025 | Google impose JavaScript pour afficher ses résultats : début de SearchGuard |
| Septembre 2025 | Google ne prend plus en compte le paramètre `num=100`, qui permettait d'obtenir 100 résultats en une requête : les outils de suivi doivent multiplier les appels |
| Octobre 2025 | Reddit attaque SerpApi et d'autres collecteurs, ainsi que Perplexity, pour la collecte de ses contenus via Google |
| Décembre 2025 | Google dépose sa plainte contre SerpApi en Californie (affaire 4:25-cv-10826-YGR) |
| 20 juillet 2026 | Premier rejet : Google ne montre pas que les titulaires des droits l'ont autorisé à utiliser SearchGuard pour eux |
| 10 août 2026 | Plainte modifiée : Google cite sa licence avec Reddit, deux partenaires non nommés et ses propres règles de confidentialité |
| 9 novembre 2026 | Deuxième rejet, avec une dernière possibilité de corriger les seuls défauts relevés par la juge |
| 18 novembre 2026 | L'outil de suivi Nozzle ne reçoit pendant dix heures que 11,6 % de ses relevés habituels, en pleine [core update de décembre](/core-update-decembre-2026/) |
| 10 décembre 2026 | Troisième plainte : Getty Images et Musixmatch sont nommés, avec des exemples de contenus collectés en annexe |
| 11 janvier 2027 | Date limite de réponse de SerpApi, qui peut demander un troisième rejet |

*Chronologie établie à partir des comptes rendus de Search Engine Land, Search Engine Journal, Search Engine Roundtable, PPC Land et du blog de SerpApi. Les décisions elles-mêmes sont consultables sur CourtListener.*

Ce que je lis dans cette série : juridiquement, Google est en difficulté, et la juge a prévenu qu'elle rejetterait définitivement l'affaire si la plainte restait insuffisante. Techniquement, en revanche, Google gagne déjà : chaque étape de SearchGuard et la fin du `num=100` ont rendu la collecte plus chère pour tout le monde.

## Pourquoi un consultant français devrait s'en soucier

Parce que vous utilisez ces données sans forcément le savoir. Le procès vise une entreprise, mais il concerne tout un pan de l'outillage SEO :

- **Le suivi de positions** : un outil qui vous donne votre rang sur une requête interroge Google, directement ou via un fournisseur de données comme SerpApi.
- **L'analyse de SERP** : formats présents, « Autres questions posées », AI Overviews et sources citées. Tout cela vient de pages de résultats collectées.
- **Les outils de visibilité dans les IA** : beaucoup lisent les AI Overviews et le mode IA de Google de la même façon.

Le procès se joue aux États-Unis, sur une loi américaine. Il ne change rien au droit français. Mais les fournisseurs de données sont presque tous des sociétés américaines ou servent le marché américain : une décision contre SerpApi ferait peser le même risque sur ses concurrents, quel que soit le pays de leurs clients.

## Ce que je vérifierais dans vos outils

Mon avis : il ne faut pas paniquer, mais il faut savoir d'où viennent vos chiffres. Trois vérifications simples :

1. **Demandez à chaque outil d'où viennent ses données de SERP** : collecte propre, fournisseur tiers, fréquence de relevé. Un éditeur sérieux répond.
2. **Comparez ses positions à la Search Console** sur quelques requêtes importantes. Les écarts sont normaux (personnalisation, localisation, moyenne sur la période), mais un écart qui se creuse brutalement signale un problème de collecte.
3. **Ne faites dépendre aucun reporting d'une seule source tierce.** La Search Console reste la seule donnée que Google vous fournit lui-même, sans collecte : c'est elle qui doit servir de référence. J'en ai détaillé les limites dans [Search Console contre Google Analytics](/search-console-vs-google-analytics/) et dans [la position moyenne](/position-moyenne-search-console/).

Ce que je ne sais pas : si les tarifs des outils vont augmenter à cause de ce procès en particulier. La fin du `num=100` a déjà renchéri la collecte en 2025 ; je n'ai pas de données qui isolent l'effet du procès, donc je ne l'affirme pas.

## Ce que je surveille d'ici février

- La réponse de SerpApi, attendue au plus tard le **11 janvier 2027**. Une nouvelle demande de rejet est probable.
- La décision de la juge sur cette troisième plainte : un rejet définitif fermerait la voie du DMCA pour Google.
- L'issue de la plainte de Reddit, qui vise aussi Perplexity : c'est elle qui dira si un moteur de réponse peut s'appuyer sur des résultats Google collectés par d'autres. Je l'avais évoqué en parlant des [sources que citent les IA](/ia-citent-reddit-wikipedia/).

<section class="faq" markdown="1">

## Questions fréquentes

### Qu'est-ce que SerpApi ?

Une société américaine qui collecte automatiquement les pages de résultats de Google et d'autres moteurs, puis les revend sous forme de données structurées via une API. Des outils SEO, des agences et des développeurs l'utilisent pour suivre des positions ou analyser des SERP.

### Le scraping de Google est-il illégal en France ?

Le procès ne tranche pas cette question : il porte sur le DMCA, une loi américaine. Les conditions d'utilisation de Google interdisent la collecte automatisée, mais une violation des conditions d'utilisation n'est pas, en soi, une infraction pénale. Pour un usage professionnel à grande échelle, demandez l'avis d'un juriste.

### Mon outil de suivi de positions va-t-il s'arrêter ?

Rien ne l'indique à ce stade. Personne n'a encore tranché le procès, et les outils ont plusieurs fournisseurs ou leur propre collecte. Le risque le plus concret est une hausse des coûts, déjà amorcée en 2025.

</section>

## Sources

- Search Engine Roundtable, « Google Takes Another Swing at SerpApi With Second Amended Scraping Lawsuit », décembre 2026 : [seroundtable.com](https://www.seroundtable.com/google-vs-serpapi-lawsuit-ammend-42756.html)
- PPC Land, « Google names Getty and Musixmatch in its third swing at SerpApi », décembre 2026 : [ppc.land](https://ppc.land/google-names-getty-and-musixmatch-in-its-third-swing-at-serpapi/)
- SerpApi, « Court dismisses Google's amended complaint against SerpApi », novembre 2026 : [serpapi.com](https://serpapi.com/blog/court-dismisses-googles-amended-complaint-against-serpapi/)
- Search Engine Land, « Google loses key DMCA claims against SerpApi in scraping lawsuit », juillet 2026 : [searchengineland.com](https://searchengineland.com/google-loses-key-dmca-claims-against-serpapi-in-scraping-lawsuit-483185)
- Search Engine Journal, « Google amends SerpApi suit with content licensing terms », août 2026 : [searchenginejournal.com](https://www.searchenginejournal.com/google-amends-serpapi-suit-with-content-licensing-terms/585505/)
- CourtListener, dossier Google LLC v. SerpApi LLC, 4:25-cv-10826-YGR : [courtlistener.com](https://www.courtlistener.com/?q=Google+v.+SerpApi)
