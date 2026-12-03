---
title: "robots.txt et bots d'IA : lesquels autoriser, lesquels bloquer ?"
slug: robots-txt-bots-ia
status: future
date: 2026-12-14T07:30:00
origin: new
categories: [seo]
keyword: "robots.txt ia"
keywords_secondaires:
  - "bloquer gptbot"
  - "claudebot robots.txt"
  - "google-extended"
  - "oai-searchbot"
dek: "Bloquer l'entraînement des modèles sans disparaître des réponses des assistants : c'est possible chez certains éditeurs, pas chez d'autres. Les jetons exacts, ce que chacun contrôle, et un robots.txt prêt à adapter."
seo_title: "robots.txt et bots d'IA : GPTBot, ClaudeBot, Google-Extended"
meta_description: "Quels robots d'IA autoriser ou bloquer dans robots.txt ? Jetons exacts d'OpenAI, Anthropic, Google, Apple et Perplexity, effets réels et exemple de fichier."
essentiel:
  - "Les éditeurs séparent désormais **le robot d'entraînement** (GPTBot, ClaudeBot) **du robot de recherche** (OAI-SearchBot, Claude-SearchBot) : on peut refuser l'un et accepter l'autre."
  - "Les robots qui agissent **à la demande d'un utilisateur** (ChatGPT-User, Perplexity-User) ne sont pas garantis de suivre robots.txt, d'après OpenAI et Perplexity."
  - "**Google-Extended** n'a aucun effet sur l'inclusion dans Google Search, d'après la documentation de Google ; il gère l'usage pour Gemini."
  - "robots.txt exprime une préférence. Pour bloquer réellement, il faut aussi regarder le pare-feu, et vérifier les robots par leurs adresses IP."
---

Un seul fichier, `robots.txt`, doit désormais arbitrer deux questions qui n'ont rien à voir : voulez-vous que vos textes servent à entraîner des modèles, et voulez-vous être cité quand un assistant répond à une question ? Les éditeurs ont fini par séparer les deux, chacun à sa façon. J'ai relu la documentation officielle de cinq d'entre eux le 3 décembre 2026 pour en tirer un tableau exact, parce que les listes qui circulent mélangent souvent les jetons.

## Quels robots d'IA existent, et à quoi servent-ils ?

Le principe est le même chez tous : trois familles de robots, avec des effets différents.

| Éditeur | Entraînement | Recherche (index) | À la demande de l'utilisateur |
|---|---|---|---|
| OpenAI | `GPTBot` | `OAI-SearchBot` | `ChatGPT-User` |
| Anthropic | `ClaudeBot` | `Claude-SearchBot` | `Claude-User` |
| Perplexity | aucun déclaré | `PerplexityBot` | `Perplexity-User` |
| Google | `Google-Extended` (jeton de contrôle) | `Googlebot` | non traité ici |
| Apple | `Applebot-Extended` (jeton de contrôle) | `Applebot` | non traité ici |

Sources : documentation OpenAI « Overview of OpenAI Crawlers », page d'aide Anthropic sur ses robots, documentation Perplexity « Perplexity Crawlers », documentation Google sur les robots courants, page Apple « About Applebot » (publiée le 4 septembre 2026). Aucune des pages OpenAI, Perplexity et Google ne porte de date de mise à jour. Anthropic indique « Updated over a month ago ».

<figure class="alignright">
<img src="media/robots-txt-robot-jouet.webp" alt="Petit robot jouet posé sur une surface claire, image des robots d'exploration que robots.txt permet d'autoriser ou de refuser" loading="lazy">
<figcaption>Photo : James Pond, CC0 (StockSnap).</figcaption>
</figure>

Deux subtilités qui changent la lecture du tableau :

- `Google-Extended` et `Applebot-Extended` **ne sont pas des robots**. Ce sont des jetons qui indiquent ce que Google et Apple peuvent faire des pages déjà explorées par `Googlebot` et `Applebot`. Apple le dit en toutes lettres : « Applebot-Extended does not crawl webpages ».
- Chez Anthropic, la page d'aide précise que bloquer `Claude-User` ou `Claude-SearchBot` « may reduce your site's visibility », ce qui confirme que ces deux robots alimentent les réponses, pas l'entraînement.

## Que se passe-t-il si vous bloquez chaque robot ?

C'est la partie que les listes omettent. J'ai relevé, pour chaque jeton, l'effet décrit par l'éditeur lui-même.

| Jeton bloqué | Effet décrit par l'éditeur |
|---|---|
| `GPTBot` | Le contenu ne doit pas servir à entraîner les modèles génératifs d'OpenAI |
| `OAI-SearchBot` | Le site n'apparaît plus dans les réponses de recherche de ChatGPT, mais « can still appear as navigational links » |
| `ChatGPT-User` | OpenAI indique que « robots.txt rules may not apply » aux actions déclenchées par un utilisateur |
| `ClaudeBot` | Les contenus futurs sont exclus des jeux de données d'entraînement |
| `Claude-User`, `Claude-SearchBot` | Visibilité réduite dans les réponses et la recherche de Claude |
| `PerplexityBot` | Retrait des résultats de recherche de Perplexity |
| `Perplexity-User` | Ne change généralement rien : « this fetcher generally ignores robots.txt rules » |
| `Google-Extended` | Pas d'effet sur Google Search ; contrôle l'entraînement de Gemini et son « grounding » |
| `Applebot-Extended` | Pas d'entraînement des modèles génératifs d'Apple ; le site peut rester dans les résultats de recherche |

<figure class="alignleft">
<img src="media/ga4-panneau-directions.webp" alt="Panneau indicateur à plusieurs flèches, image des choix à faire dans robots.txt" loading="lazy">
<figcaption>Photo : Tim Green, CC BY 2.0 (Flickr).</figcaption>
</figure>

Trois conséquences concrètes.

1. **Refuser l'entraînement sans perdre sa visibilité est possible** chez OpenAI, Anthropic et Apple, en bloquant `GPTBot`, `ClaudeBot` ou `Applebot-Extended` sans toucher aux robots de recherche.
2. **Chez Google, le choix n'existe pas sous cette forme.** `Google-Extended` n'agit pas sur la recherche ; les préférences adressées à `Googlebot` concernent « Google Search including Discover and all Google Search features ». La page de Google ne mentionne pas les AI Overviews à propos de `Google-Extended` : je ne peux donc pas affirmer que le bloquer les retire, ni le contraire.
3. **Un blocage dans robots.txt ne couvre pas les visites à la demande.** Si un utilisateur colle votre URL dans ChatGPT ou Perplexity, le robot concerné peut lire la page quand même.

## À quoi ressemble un robots.txt équilibré ?

Voici un exemple pour un site éditorial qui veut rester cité, mais refuse l'entraînement. À adapter : c'est un choix de politique, pas une recommandation universelle.

```
# Refuser l'entraînement des modèles
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Applebot-Extended
Disallow: /

# Rester visible dans les réponses des assistants
User-agent: OAI-SearchBot
Allow: /

User-agent: Claude-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /
```

Les éditeurs précisent que chaque réglage est indépendant des autres, et que la prise en compte peut demander jusqu'à 24 heures chez OpenAI et Perplexity. Anthropic demande de répéter la règle pour chaque sous-domaine et déconseille de bloquer par adresse IP, car cela empêche le robot de lire robots.txt.

## robots.txt suffit-il vraiment ?

Non, et c'est ce qui compte le plus pour la suite. Le fichier est une **demande**, que les robots déclarés honorent ou non. Trois vérifications complètent le travail.

1. **Votre pare-feu peut bloquer ce que robots.txt autorise.** Un robot de recherche autorisé mais bloqué par une règle de sécurité n'indexera rien. Perplexity documente ce cas et signale que le Bot Fight Mode de Cloudflare ne peut pas être contourné par une règle personnalisée.
2. **Un nom d'agent se falsifie.** Anthropic et Perplexity publient leurs plages d'adresses (`claude.com/crawling/bots.json`, `perplexity.ai/perplexitybot.json`) : comparez l'adresse source des visites à ces listes.
3. **Regardez vos journaux d'accès.** Filtrez sur les jetons du tableau et comptez les visites et les codes de réponse. C'est la seule preuve que votre fichier est respecté sur votre site.

Pour la suite de la chaîne, mesurer ce que ces robots rapportent comme visites, voir [le suivi du trafic ChatGPT dans GA4](/chatgpt-trafic-ga4/) et [le guide du SEO pour les IA](/seo-ia/). Sur l'autre fichier dont on parle beaucoup, voir [llms.txt](/llms-txt/). Le cas de [Perplexity](/perplexity-seo/) est détaillé dans un article à part.

<section class="faq" markdown="1">

## Questions fréquentes

### Bloquer GPTBot me retire-t-il de ChatGPT ?

Non, d'après OpenAI : `GPTBot` concerne l'entraînement, `OAI-SearchBot` concerne l'affichage dans la recherche de ChatGPT. Les deux réglages sont indépendants.

### Bloquer Google-Extended fait-il baisser mon classement ?

Selon la documentation de Google, `Google-Extended` n'affecte pas l'inclusion dans Google Search et n'est pas un signal de classement. Il contrôle l'usage des contenus pour les modèles Gemini.

### Un robot bloqué peut-il quand même lire ma page ?

Oui, dans deux cas décrits par les éditeurs : les lectures déclenchées par un utilisateur (`ChatGPT-User`, `Perplexity-User`), et les robots qui n'ont pas de jeton dédié. D'où l'intérêt de contrôler aussi au niveau du serveur.

### Faut-il bloquer tous les robots d'IA ?

C'est une décision éditoriale. Bloquer l'entraînement protège vos textes ; bloquer la recherche vous retire des réponses. Comme les deux sont dissociés, vous pouvez choisir séparément.

</section>

## Sources

- OpenAI, « Overview of OpenAI Crawlers », consultée le 3 décembre 2026 : [developers.openai.com](https://developers.openai.com/api/docs/bots)
- Anthropic, « Does Anthropic crawl data from the web, and how can site owners block the crawler » (page d'aide), consultée le 3 décembre 2026 : [support.claude.com](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- Perplexity, « Perplexity Crawlers », consultée le 3 décembre 2026 : [docs.perplexity.ai](https://docs.perplexity.ai/docs/resources/perplexity-crawlers.md)
- Google, « Google's common crawlers », consultée le 3 décembre 2026 : [developers.google.com](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)
- Apple, « About Applebot », publiée le 4 septembre 2026 : [support.apple.com](https://support.apple.com/en-us/119829)
