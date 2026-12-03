---
title: "Perplexity : comment il choisit ses sources, et comment y être cité"
slug: perplexity-seo
status: future
date: 2026-12-07T07:30:00
origin: new
categories: [blog]
keyword: "perplexity seo"
keywords_secondaires:
  - "comment perplexity choisit ses sources"
  - "perplexitybot"
  - "être cité par perplexity"
dek: "Deux robots, une part de citations très concentrée sur Reddit, YouTube et Wikipédia, et un test qui montre qu'être lu ne veut pas dire être cité. Ce que l'on sait de Perplexity, ce que l'on ignore, et ce que je vérifierais sur votre site."
seo_title: "Perplexity SEO : comment être cité parmi ses sources"
meta_description: "Comment Perplexity choisit ses sources : les deux robots officiels, l'étude Ahrefs sur 3,1 millions de requêtes, un test sur le flux de réponse, et que faire."
essentiel:
  - "Perplexity utilise **deux robots différents** : PerplexityBot, qui alimente son index, et Perplexity-User, qui lit une page quand un utilisateur pose une question. Le second **ignore généralement robots.txt**, d'après la documentation de Perplexity."
  - "Selon Ahrefs (novembre 2026, 3,1 millions de requêtes américaines), **Reddit, YouTube et Wikipédia représentent 46 % des citations du top 50** des domaines cités."
  - "Un test de Search Engine Journal montre que Perplexity **récupère plus de pages qu'il n'en cite** : 10 à 15 sources lues, 2 à 9 citées selon la requête."
  - "Aucune étude publiée ne donne les critères exacts de sélection. Ce qui est vérifiable chez vous : l'accès des robots, les pages citées, et un panel de requêtes suivi dans le temps."
---

Perplexity affiche ses sources sous chaque réponse, ce qui en fait le moteur de réponses le plus facile à observer. C'est aussi un terrain où les affirmations sans preuve circulent beaucoup : en cherchant ce sujet, je trouve surtout des articles de blog qui se citent entre eux avec des chiffres incompatibles. J'ai donc fait le tri entre trois niveaux : ce que Perplexity écrit lui-même, ce que mesurent deux études, et ce que j'en conclus.

## Quels robots Perplexity envoie-t-il sur votre site ?

Perplexity en documente deux, et la différence entre les deux change ce que vous pouvez contrôler.

<figure class="alignleft">
<img src="media/perplexity-toile-araignee.webp" alt="Toile d'araignée couverte de gouttes de rosée, image des robots d'exploration qui parcourent les liens d'un site" loading="lazy">
<figcaption>Photo : mamp, CC0 (WordPress Photo Directory).</figcaption>
</figure>

| | PerplexityBot | Perplexity-User |
|---|---|---|
| Rôle selon Perplexity | Faire apparaître et lier des sites dans les résultats de recherche | Soutenir les actions d'un utilisateur : lire une page pour répondre à sa question |
| Respect de robots.txt | Perplexity recommande de l'autoriser ; la page ne dit pas explicitement qu'il le respecte | « Ce robot ignore généralement robots.txt », puisque l'utilisateur a demandé la visite |
| Entraînement des modèles | Non, d'après la documentation | Non, d'après la documentation |
| Liste d'adresses IP | `perplexity.ai/perplexitybot.json` | `perplexity.ai/perplexity-user.json` |

Source : documentation Perplexity, page « Perplexity Crawlers », consultée le 3 décembre 2026. La page ne porte aucune date de mise à jour. Pour Perplexity-User, la formulation de la documentation est « Since a user requested the fetch, this fetcher generally ignores robots.txt rules ».

Deux conséquences pratiques. Bloquer `PerplexityBot` dans robots.txt vous retire de l'index de recherche de Perplexity, mais ne garantit pas que votre page ne sera jamais lue quand un utilisateur la demande. Et si votre pare-feu bloque les deux robots, Perplexity ne peut pas vous lire, même si robots.txt les autorise. La documentation signale d'ailleurs que le **Bot Fight Mode de Cloudflare ne peut pas être contourné par une règle personnalisée** : s'il est actif, il peut encore bloquer ces robots.

Un point de prudence : à l'été 2025, Cloudflare a accusé Perplexity d'utiliser des robots non déclarés pour contourner des blocages. Je cite l'accusation, je ne la tranche pas, et je note simplement que la documentation officielle ne décrit que ces deux agents.

## Quels sites Perplexity cite-t-il le plus ?

Ahrefs publie un classement mensuel construit avec son outil Brand Radar. Le relevé de novembre 2026 porte sur plus de 3,1 millions de requêtes américaines, et il est mis à jour automatiquement chaque mois.

| Rang | Domaine | Part des citations du top 50 |
|---|---|---|
| 1 | reddit.com | 24,6 % |
| 2 | youtube.com | 14,2 % |
| 3 | en.wikipedia.org | 7,2 % |
| 4 | amazon.com | 4,3 % |
| 5 | facebook.com | 3,1 % |
| 6 | healthline.com | 2,9 % |
| 7 | nytimes.com | 2,0 % |

Source : Ahrefs, Si Quan Ong, « The 50 Most-Cited Websites in Perplexity (November 2026) », mise à jour du 3 novembre 2026.

<figure class="alignright">
<img src="media/perplexity-bibliotheque.webp" alt="Rayonnages d'une bibliothèque remplis de livres, image d'un ensemble de sources parmi lesquelles un moteur de réponses choisit" loading="lazy">
<figcaption>Photo : Patrik Goethe, CC0 (StockSnap).</figcaption>
</figure>

Trois précautions avant d'en tirer une règle.

1. **Le pourcentage se calcule sur le top 50, pas sur toutes les citations.** Reddit, YouTube et Wikipédia pèsent 46 % de ces 50 domaines, pas 46 % de tout ce que cite Perplexity.
2. **Ce sont des requêtes américaines en anglais.** Rien ne dit que la répartition est la même en France.
3. **L'article n'explique pas comment Perplexity choisit.** Il mesure un résultat, pas un mécanisme, et il n'énonce aucune limite méthodologique.

Le même relevé montre que presque tous les domaines du classement ont perdu entre 10 % et 30 % de citations par rapport au mois précédent, sans commentaire de l'auteur. Je ne sais pas si cela traduit un changement chez Perplexity ou dans l'échantillon.

## Récupérer une page, est-ce la citer ?

Non, et c'est le résultat le plus utile d'un test publié par Suganthan Mohanadasan dans Search Engine Journal le 29 juillet 2026. L'auteur a lu le flux de données que le navigateur reçoit pendant une réponse, plutôt que la réponse elle-même, sur 8 captures : 7 types de requêtes et une exécution Deep Research.

| Requête testée | Pages récupérées | Pages citées | Ce qui a été cité |
|---|---|---|---|
| « best AI SEO tools 2026 » (commerciale) | 10 | 6 | Des comparatifs de sites tiers ; Semrush a été lu mais pas cité |
| Actualité (mise à jour Google) | 10 | 3 | Uniquement des propriétés de Google ; un article de Search Engine Land de trois jours n'a pas été cité |
| Shopping (écouteurs à moins de 150 $) | 10 | 2 | YouTube et un site de marque ; trois fils Reddit lus, jamais cités |
| Local (café à Dubaï) | 15 | 5 | Uniquement des fiches de lieux ; les 10 listes éditoriales n'ont reçu aucune citation |
| Deep Research | 15 | 4 | Un seul site a pris 20 des 30 marqueurs de citation |

Source : Search Engine Journal, 29 juillet 2026 (captures du 25 juin et du 21 juillet 2026). Les chiffres de ce tableau sont ceux de l'article.

L'auteur est lui-même prudent : un seul compte Pro, géolocalisé à Dubaï, des requêtes tournées vers le SaaS, la technologie et le local. Il parle de « direction, pas de mesure ». Il observe aussi que Perplexity cherche systématiquement sur le web, avec une recherche proche de la requête littérale pour 6 requêtes sur 7. La suite de ses conseils s'en déduit : être la source directe sur son propre sujet, publier ses propres pages de comparaison et de statut, faire des vidéos.

## Ce que j'en pense

Je ne parierais pas sur Reddit pour être cité par Perplexity. L'étude d'Ahrefs le place premier à grande échelle, le test de Search Engine Journal montre des fils Reddit lus et jamais cités sur ses requêtes d'achat. Ces deux observations ne s'opposent pas forcément, mais elles ne permettent pas de décider. Tant que vous n'avez pas mesuré sur **vos** requêtes, je mettrais l'effort ailleurs.

Ce que je retiens comme robuste, parce que les deux sources s'accordent : Perplexity cherche sur le web à chaque question, il cite peu de pages parmi celles qu'il lit, et il favorise les sources qui sont l'autorité directe sur le sujet. Pour le reste, je n'ai pas de donnée qui tienne, donc je ne l'affirme pas.

## Que vérifier sur votre site, dans cet ordre

1. **Regardez si vos robots sont autorisés.** Ouvrez `votre-site.fr/robots.txt` et cherchez `PerplexityBot`. Aucune ligne `Disallow: /` ne doit viser ce robot si vous voulez figurer dans les résultats. Perplexity indique qu'un changement peut prendre jusqu'à 24 heures à être pris en compte.
2. **Regardez si votre pare-feu laisse passer les deux robots.** Dans les journaux d'accès, filtrez les lignes qui contiennent `PerplexityBot` ou `Perplexity-User` et comptez les codes de réponse. Un 403 ou un 429 répété indique un blocage. Si vous utilisez Cloudflare, la documentation de Perplexity décrit une règle « Skip » combinant le nom du robot et ses plages d'adresses, à placer au-dessus des règles de blocage.
3. **Vérifiez le robot par l'adresse, pas seulement par le nom.** Un nom d'agent se falsifie. Comparez l'adresse source avec les fichiers JSON publiés par Perplexity, et mettez la liste à jour régulièrement : la documentation insiste sur l'usage des plages les plus récentes.
4. **Bâtissez un panel de 20 requêtes** sur lesquelles vous voulez être cité, posez-les à Perplexity, et notez à chaque fois les domaines cités, avec la date. Refaites-le toutes les quatre semaines. C'est la seule façon de savoir si ce qui est vrai en moyenne l'est chez vous.
5. **Cherchez ce qui manque à votre page** par rapport à celles qui sont citées : la requête littérale dans le titre, une réponse directe en tête, des chiffres datés. C'est la logique générale du [guide du SEO pour les IA](/seo-ia/).

Si vous voulez voir comment le même exercice se déroule côté ChatGPT, c'est l'objet de [SEO ChatGPT](/seo-chatgpt/). Pour les chiffres d'ensemble sur la recherche par IA, voir [les statistiques GEO](/stats-geo/). Et pour ce qu'un fichier `llms.txt` change ou pas, voir [llms.txt](/llms-txt/).

<section class="faq" markdown="1">

## Questions fréquentes

### Faut-il autoriser PerplexityBot dans robots.txt ?

Si vous voulez être cité par Perplexity, oui : la documentation de Perplexity recommande de l'autoriser. Bloquer ce robot retire votre site de ses résultats de recherche, sans empêcher une lecture déclenchée par un utilisateur via Perplexity-User.

### Perplexity utilise-t-il mon contenu pour entraîner ses modèles ?

D'après sa documentation, PerplexityBot n'est pas utilisé pour entraîner des modèles de fondation, et Perplexity-User non plus. C'est une déclaration de l'éditeur, et la page ne traite que ces deux robots.

### Combien de sources Perplexity cite-t-il par réponse ?

Aucune source primaire ne donne de moyenne fiable : les chiffres qui circulent viennent d'études d'éditeurs d'outils, avec des méthodes différentes, et je n'en utilise aucun. Dans le test de Search Engine Journal, Perplexity a lu 10 à 15 pages par requête et en a cité de 2 à 9, sur un seul compte.

</section>

## Sources

- Perplexity, documentation « Perplexity Crawlers », consultée le 3 décembre 2026 : [docs.perplexity.ai](https://docs.perplexity.ai/docs/resources/perplexity-crawlers.md)
- Ahrefs, Si Quan Ong, « The 50 Most-Cited Websites in Perplexity (November 2026) », mise à jour du 3 novembre 2026 : [ahrefs.com](https://ahrefs.com/blog/most-cited-domains-perplexity/)
- Search Engine Journal, Suganthan Mohanadasan, « How Perplexity Actually Picks Sources (I Read The Stream, Not The Answers) », 29 juillet 2026 : [searchenginejournal.com](https://www.searchenginejournal.com/how-perplexity-actually-picks-sources/581025/)
- Cloudflare, « Perplexity is using stealth, undeclared crawlers to evade website no-crawl directives » : [blog.cloudflare.com](https://blog.cloudflare.com/perplexity-is-using-stealth-undeclared-crawlers-to-evade-website-no-crawl-directives/)
