---
title: "Search Console : les clics des AI Overviews et du Mode IA enfin visibles"
slug: search-console-clics-ia
status: future
date: 2026-12-11T07:30:00
origin: new
categories: [actus-seo]
keyword: "search console clics ai overviews"
keywords_secondaires:
  - "clics ai mode search console"
  - "ctr ai overviews"
  - "query groups search console"
  - "impression share search console"
dek: "Depuis le 1er décembre 2026, la Search Console affiche les clics et le CTR de vos pages dans les AI Overviews et l'AI Mode. Ce qui est disponible tout de suite, ce qui arrive « dans les prochaines semaines », ce que le rapport ne dit toujours pas, et comment l'exploiter."
seo_title: "Search Console : clics et CTR des AI Overviews et AI Mode"
meta_description: "Google ajoute les clics et le CTR des réponses IA dans la Search Console (1er déc. 2026). Ce qui est disponible, les groupes de requêtes à venir, les limites."
essentiel:
  - "Le **1er décembre 2026**, Google a ajouté les **clics et le CTR moyen** aux rapports « IA générative » de la Search Console (Search et Discover). Jusqu'ici, ces clics étaient mélangés au reste du trafic web."
  - "Des **groupes de requêtes** et une **part d'impressions** arrivent par étapes, d'abord pour un sous-ensemble de sites. Les requêtes individuelles restent masquées, par respect de la vie privée."
  - "Le rapport n'affiche **ni position**, ni **dimension Requêtes**. L'API, elle, permet d'isoler les performances IA (paramètre `scope`, vérifié le 30 décembre 2026)."
  - "Premier retour de terrain : Barry Schwartz (Search Engine Roundtable) juge que les données de clics et de CTR sont « all over the place » le jour du lancement. Attendez avant de tirer des conclusions."
---

Pendant six mois, la Search Console disait combien de fois vos pages apparaissaient dans les réponses IA de Google, jamais combien de visiteurs elles envoyaient. Le 1er décembre 2026, Google a comblé la moitié de ce trou : les clics et le CTR sont arrivés. J'ai lu l'annonce officielle, la documentation d'aide et les deux premières analyses de la presse spécialisée, pour séparer ce qui est déjà là de ce qui est promis.

## Qu'est-ce qui change exactement dans la Search Console ?

L'annonce, signée Moshe Samet et Hillel Maoz (Google Search Central, 1er décembre 2026), liste quatre nouveautés. Leur disponibilité n'est pas la même.

| Nouveauté | Statut annoncé | Source |
|---|---|---|
| **Clics et CTR moyen** dans les rapports IA générative (Search et Discover) | « Starting today », le 1er décembre 2026 | Google Search Central |
| **Groupes de requêtes** et **part d'impressions** dans le rapport Insights | Déploiement progressif, d'abord pour un sous-ensemble mondial de propriétés ; « dans les prochaines semaines » selon SEJ et SER | Google, SEJ, SER |
| **Rapports IA pour les propriétés de plateformes** (YouTube, Instagram, TikTok, X) | Disponibles depuis le 1er décembre | Google Search Central |
| **Groupes de propriétés** (vue unifiée de vos sites et plateformes) | Déploiement progressif pour un premier sous-ensemble d'utilisateurs | Google Search Central |

Le rapport IA lui-même n'est pas nouveau : il est disponible pour toutes les propriétés dans le monde depuis le 31 août 2026, d'après l'aide de Google. Je l'avais décrit dans [le mode d'emploi du rapport IA générative](/search-console-rapport-ia/) ; cet article-ci traite des ajouts.

<figure class="alignright">
<img src="media/search-console-clics-graphiques.webp" alt="Ordinateur portable affichant des graphiques d'analyse de trafic" loading="lazy">
<figcaption>Photo : Negative Space, CC0 (StockSnap).</figcaption>
</figure>

## Que montre le rapport, et que ne montre-t-il pas ?

Voici ce que dit l'aide de la Search Console sur le rapport « Generative AI performance » :

| Élément | Ce qui est dit |
|---|---|
| Clics | Nombre de fois où un utilisateur a cliqué vers votre site depuis une fonctionnalité d'IA générative de Google Search |
| Impressions | Nombre de fois où des liens vers votre site ont été affichés dans une fonctionnalité IA |
| CTR | Clics divisés par impressions |
| Surfaces couvertes | AI Overviews et AI Mode ; Google prévoit de mettre la liste à jour |
| Surfaces exclues | Expériences Search Labs, application Gemini, autres produits Google hors Search |
| Dimensions | Pages, pays, dates, appareils |
| Filtre « type de recherche » | Web texte, web multimodal (Lens, Circle to Search, images importées) |
| Requêtes | **Non disponibles** : remplacées, dans Insights, par des groupes de requêtes |
| Position moyenne | **Non proposée** dans ce rapport |

Deux règles de comptage à connaître, issues de l'aide générale du rapport de performance : l'agrégation par propriété compte pour **une seule impression** deux liens de votre site dans une même réponse, et les dates sont en heure du Pacifique. Les totaux du graphique et ceux du tableau peuvent donc différer.

Ce que la documentation lue ne précise pas : comment est comptée la place d'un lien dans la réponse (citation, carte, lien de support). Pour automatiser vos exports, en revanche, la documentation de l'API décrit maintenant un paramètre `scope` qui isole les fonctions IA : je l'explique dans [l'API Search Console](/search-console-api/).

## Que sont les groupes de requêtes et la part d'impressions ?

Google ne montre pas de requêtes individuelles dans ce rapport, pour des raisons de confidentialité : « we can't expose individual queries while meeting our strict privacy standards ». À la place, le rapport Insights propose une carte « Generative AI features » qui regroupe des requêtes sémantiquement proches, classées en groupes principaux, en hausse et en baisse. Chaque groupe affiche deux chiffres.

| Métrique | Définition de Google | Précisions |
|---|---|---|
| Impressions | Total des impressions de votre propriété dans les fonctionnalités IA pour les requêtes du groupe | |
| **Part d'impressions** | Pourcentage des réponses IA de Google, pour un groupe de requêtes, qui contiennent au moins un lien vers votre propriété | Affichée en cinq tranches (0-20 %, 20-40 %…) ; seulement pour les groupes de plus de 100 impressions |

<figure class="alignleft">
<img src="media/search-console-clics-loupe.webp" alt="Enfant qui observe avec une loupe" loading="lazy">
<figcaption>Photo : Shenandoah National Park, domaine public (Flickr).</figcaption>
</figure>

La part d'impressions est la nouveauté la plus intéressante pour le GEO : c'est, pour la première fois, une mesure officielle de **votre part de présence dans les réponses**, pas seulement un volume. Elle reste plafonnée par la prudence de Google : cinq tranches, et une carte marquée « bêta » d'après SEJ.

## Peut-on déjà exploiter ces chiffres ?

Avec prudence. Le jour du lancement, Barry Schwartz notait que les données de clics et de CTR étaient « all over the place », et il renvoyait à une analyse des chiffres qu'il n'avait pas encore détaillée. Search Engine Journal signale de son côté une affirmation de Google : 50 % des sites qui ont des impressions quotidiennes dans les fonctionnalités IA y obtiennent un CTR supérieur à celui de la recherche globale. Je n'ai pas vu la méthode derrière ce chiffre, et il vient de Google : je ne m'appuierais pas dessus pour décider.

Ma méthode, en attendant que les données se stabilisent :

1. **Laissez passer deux à trois semaines** avant d'interpréter un CTR, le temps que le déploiement et les corrections de données se terminent.
2. **Comparez page à page**, avec le mode « Comparer » : identifiez les pages qui reçoivent des impressions IA sans clics, et celles dont le CTR IA dépasse nettement le CTR classique.
3. **Notez vos chiffres à date fixe** (par exemple le 1er de chaque mois), faute d'historique avant décembre pour les clics.
4. **Ne comparez pas** au trafic des assistants hors Google : celui-ci se mesure ailleurs, voir [le suivi du trafic des IA dans GA4](/chatgpt-trafic-ga4/).
5. **Croisez avec vos requêtes suivies** dans les assistants, comme décrit dans [le guide du SEO pour les IA](/seo-ia/).

## Et au Royaume-Uni ?

SER signale une nouveauté propre au Royaume-Uni : Google ajoute le paramètre d'URL `googsrc=ai-uk` aux liens cliqués dans les fonctionnalités IA. SEJ rappelle que l'autorité britannique de la concurrence (CMA) avait fixé à Google une échéance au 3 décembre pour appliquer des exigences de transparence aux éditeurs, avec des indicateurs d'impressions, de clics et de CTR. Google ne cite pas la CMA, et rien ne confirme que cette annonce y réponde. Si vous avez un public britannique, ce paramètre mérite d'être filtré dans vos outils de mesure.

<section class="faq" markdown="1">

## Questions fréquentes

### Où trouver les clics des AI Overviews dans la Search Console ?

Dans le rapport « Performance » dédié à l'IA générative (lien direct : `search.google.com/search-console/performance/search-analytics/ai`). Si le rapport n'apparaît pas, l'aide indique que c'est généralement faute d'impressions suffisantes, ou parce que la propriété est exclue des fonctionnalités IA.

### Les clics des AI Overviews étaient-ils déjà comptés ?

Oui, mais mélangés aux autres résultats web du rapport Performance, sans type d'apparence qui les sépare. Le nouveau rapport les isole, d'après Search Engine Journal.

### Peut-on voir sur quelles requêtes on apparaît ?

Pas individuellement. Google propose des groupes de requêtes dans Insights, en cours de déploiement, avec une part d'impressions en cinq tranches.

### Ces données sont-elles dans l'API de la Search Console ?

Oui. La documentation, relue le 30 décembre 2026, décrit la valeur `generativeAi` du paramètre `scope`, avec des données depuis le 18 mai 2026.

</section>

## Sources

- Google Search Central, Moshe Samet et Hillel Maoz, [« Deeper insights into your Search generative AI and property group performance in Search Console »](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights), 1er décembre 2026.
- Google Search Central, Danny Sullivan, [« How to be heard within the AI search conversation »](https://developers.google.com/search/blog/2026/12/the-ai-search-conversation), 1er décembre 2026.
- Google, Aide Search Console, [« Generative AI performance report (Search) »](https://support.google.com/webmasters/answer/16984139), consultée le 4 décembre 2026.
- Google, Aide Search Console, [« Property groups »](https://support.google.com/webmasters/answer/18965102), consultée le 4 décembre 2026.
- Search Engine Journal, Matt G. Southern, [« Google Breaks Out AI Overview & AI Mode Clicks In Search Console »](https://www.searchenginejournal.com/google-search-console-ai-overviews-ai-mode-clicks/599547/), 1er décembre 2026.
- Search Engine Roundtable, Barry Schwartz, [« Google Search Console Generative AI Click, Query & Impression Share Data »](https://www.seroundtable.com/google-search-console-generative-ai-data-42650.html), 1er décembre 2026.
