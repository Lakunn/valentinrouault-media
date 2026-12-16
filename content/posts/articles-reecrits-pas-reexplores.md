---
title: "J'ai réécrit 30 articles, Google ne les a pas relus : vérifier la dernière exploration"
slug: articles-reecrits-pas-reexplores
status: future
date: '2027-01-04T07:30:00'
origin: new
categories: [seo-technique]
keyword: "demander l'indexation search console"
keywords_secondaires: ["date de dernière exploration google", "google ne réindexe pas", "forcer google à réexplorer une page", "sitemap lastmod"]
seo_title: "Articles réécrits mais pas réexplorés : le diagnostic"
meta_description: "J'ai réécrit 30 articles en un mois : Google jugeait encore les versions de septembre. Comment le voir dans la Search Console, et ce que j'ai corrigé."
dek: "Réécrire un article ne sert à rien tant que Google ne l'a pas relu. Sur un site que j'édite, 17 articles refaits en novembre avaient été explorés pour la dernière fois entre le 18 septembre et le 24 octobre. Voici comment repérer ce décalage en cinq minutes, et les deux erreurs qui l'aggravaient."
essentiel:
  - "Le rapport d'indexation affiche la **date de dernière exploration** de chaque URL : si elle précède votre réécriture, Google juge encore l'ancienne version."
  - "Sur mon cas, 17 articles exclus comme « Explorée, actuellement non indexée » n'avaient pas été revus depuis septembre-octobre, alors que je les avais réécrits du 17 novembre au 4 décembre."
  - "Un petit site jugé faible est peu exploré : environ **2 pages HTML par jour** en moyenne sur 90 jours dans mes statistiques d'exploration."
  - "Deux corrections : demander l'indexation page par page, et vérifier **quelle extension génère vraiment le sitemap**. Chez moi, c'était Rank Math, alors que je réglais Yoast."
sources:
  - "Données Search Console du site concerné (rapport Indexation des pages au 11 décembre 2026, statistiques d'exploration sur 90 jours), relevées par l'auteur le 16 décembre 2026."
  - "Google Search Central, Demander à Google d'explorer à nouveau vos URL : https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl"
  - "Google Search Central, Créer et envoyer un sitemap (usage de lastmod) : https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap"
  - "Aide Search Console, Rapport Statistiques sur l'exploration : https://support.google.com/webmasters/answer/9679690"
  - "Aide Search Console, Rapport sur l'indexation des pages : https://support.google.com/webmasters/answer/7440203"
---

Si vous avez réécrit des pages exclues de l'index et que rien ne bouge, regardez d'abord la date à laquelle Google les a explorées pour la dernière fois. Sur un site que j'édite, la réponse tenait en une colonne : Google n'avait pas relu un seul des articles refaits. Il jugeait les versions de septembre. Je raconte ici ce que j'ai trouvé le 16 décembre 2026, et ce que j'ai corrigé dans la foulée.

## Le contexte : un site désindexé, puis réécrit

C'est la suite d'un cas que j'ai déjà décrit : un guide pratique sur les chiens, passé de 28 à 14 pages indexées entre septembre et novembre 2026, avec des impressions tombées à zéro. Le diagnostic était un jugement de qualité, pas un problème technique (voir [« Explorée, actuellement non indexée »](/exploree-actuellement-non-indexee/)).

J'ai donc fait ce que je recommande : réécrire les contenus faibles un par un, en partant des pages qui avaient eu des impressions. Entre le 17 novembre et le 4 décembre 2026, une trentaine d'articles ont été refaits, sourcés, raccourcis ou fusionnés.

Mi-décembre, le rapport « Indexation des pages » affichait **21 pages indexées et 53 non indexées**. Mieux qu'en novembre, mais loin de ce que j'attendais.

## Le diagnostic : la colonne « Dernière exploration »

Dans le rapport, cliquez sur le motif « Explorée, actuellement non indexée ». Le tableau des exemples liste chaque URL avec sa **date de dernière exploration**. C'est la donnée que je regarde en premier depuis ce cas.

Sur les 30 URL de ce motif :

| Type d'URL | Nombre | Dernière exploration |
|---|---|---|
| Articles réécrits entre le 17/11 et le 04/12 | 17 | entre le 18 septembre et le 24 octobre 2026 |
| Flux RSS de rubriques et pages de pagination | 13 | de juin à octobre 2026 |

Les 13 flux et paginations sont normaux : ces URL n'ont pas vocation à être indexées. Les 17 articles, eux, racontent le vrai problème. **Aucun n'avait été exploré après sa réécriture.** Google ne refusait pas mes nouveaux textes : il ne les avait pas lus.

Le motif voisin, « Détectée, actuellement non indexée », comptait 17 URL marquées « Sans objet » en dernière exploration : des pages connues de Google mais jamais visitées, dont plusieurs pages d'outils et deux articles réécrits.

## Pourquoi Google ne revient pas

Parce qu'il passe très peu sur ce site. Le rapport **Statistiques sur l'exploration** (Paramètres de la Search Console) donnait sur 90 jours :

- **499 requêtes** d'exploration au total, dont environ un tiers sur des pages HTML. Le reste : images, CSS, JavaScript.
- **89 % d'actualisation** et 11 % de découverte : Google revient surtout sur ce qu'il connaît déjà.
- Un temps de réponse moyen de 328 ms, sans erreur de serveur.

Un tiers de 499 requêtes sur 90 jours, c'est moins de **2 pages HTML par jour**. Le serveur n'y est pour rien. C'est la demande d'exploration qui est faible : Google ne voit pas de raison de revenir souvent sur un site qu'il a classé comme peu utile, sans liens externes pour lui signaler le contraire.

Mon avis : c'est le piège classique de la remise à niveau d'un site pénalisé. Le jugement de qualité réduit l'exploration, et l'exploration réduite retarde la prise en compte des corrections. Sans action, on peut attendre des mois.

## Première correction : demander l'indexation, mais pas n'importe comment

L'outil d'inspection d'URL permet de **demander l'indexation** d'une page. Google l'écrit dans sa documentation : cela place l'URL dans une file d'exploration prioritaire, sans garantie d'indexation, et il existe un quota de demandes que Google ne chiffre pas publiquement.

Ce que j'ai fait le 16 décembre :

1. Lister les articles réécrits dont la dernière exploration précède la réécriture.
2. Les trier par potentiel : les sujets avec le plus de demande d'abord.
3. Inspecter chaque URL, vérifier que la page en ligne est la bonne, puis cliquer sur « Demander une indexation ». Le message « Indexation demandée » confirme l'envoi.
4. M'arrêter à **dix URL dans la journée**, et garder le reste pour le lendemain.

Je ne redemande jamais l'indexation d'une page inchangée : ça ne sert à rien, la décision de Google portera sur le même contenu.

## Deuxième correction : savoir qui génère vraiment le sitemap

En vérifiant le sitemap, j'ai trouvé une erreur que je n'aurais pas soupçonnée. J'avais exclu du sitemap, par un filtre de Yoast, les pages en `noindex` et les articles dont la canonical pointe vers une autre page. Elles y étaient toujours.

La raison tenait dans la dernière ligne du fichier XML : un commentaire « XML Sitemap generated by Rank Math SEO Plugin ». Les deux extensions étaient installées (je l'ai raconté dans [deux extensions SEO sur un même WordPress](/deux-extensions-seo-wordpress/)) ; Yoast gérait le `robots.txt` et les balises, mais c'est **Rank Math qui servait `/sitemap_index.xml`**. Tous mes réglages Yoast sur le sitemap étaient sans effet depuis des semaines.

Après correction, le sitemap est passé de 34 à 31 articles et de 14 à 12 pages : deux pages en `noindex` et trois articles canonicalisés ailleurs en sont sortis. Ce n'était pas la cause de la désindexation, mais un sitemap qui contredit les balises de ses propres pages n'aide pas Google à faire confiance au reste.

Pour le vérifier chez vous en deux minutes :

1. Ouvrez votre sitemap dans le navigateur et lisez la **fin du code source** : la plupart des extensions y signent le fichier.
2. Comparez avec l'extension que vous croyez configurer.
3. Cherchez dans le sitemap une URL que vous savez en `noindex` : si elle y est, vos réglages ne s'appliquent pas.

## Et le lastmod du sitemap ?

Il aide, à une condition. Google indique dans sa documentation qu'il utilise la valeur `lastmod` si elle est **régulièrement et vérifiablement exacte**. Une date qui change à chaque déploiement sans que le contenu change est vite ignorée. Sur ce site, les dates de modification étaient justes, mais elles n'ont visiblement pas suffi à déclencher une nouvelle exploration en deux mois : la demande d'exploration restait trop faible.

## Ce que j'en retiens

- **Regardez la date de dernière exploration avant de juger une réécriture.** Si elle précède votre travail, vous n'avez encore aucun verdict.
- **Sur un site peu exploré, ne réécrivez pas tout d'un coup sans plan de réexploration.** J'aurais dû demander l'indexation au fil des lots, dès le 17 novembre.
- **Vérifiez qui produit le sitemap** dès que deux extensions SEO ont cohabité, même brièvement.
- Ce que je ne sais pas encore : combien de ces 17 articles Google gardera une fois relus. Je relirai le rapport début janvier et je complèterai cet article avec le résultat.

<section class="faq" markdown="1">

## Questions fréquentes

### Où voir la date de dernière exploration d'une page ?

Dans l'inspection d'URL de la Search Console (rubrique « Exploration », ligne « Dernière exploration »), ou dans le tableau d'exemples de chaque motif du rapport « Indexation des pages ». Le second permet de voir des dizaines d'URL d'un coup.

### Combien de demandes d'indexation peut-on faire par jour ?

Google indique qu'il existe un quota sans en donner le chiffre. Je m'en tiens à une dizaine par jour et par site, en commençant par les pages les plus importantes.

### Faut-il renvoyer le sitemap après une réécriture ?

Ce n'est pas nécessaire si le sitemap est déjà déclaré et que ses dates de modification sont justes. Renvoyer le même fichier ne force pas l'exploration ; la demande d'indexation page par page est plus directe.

### Combien de temps après la demande Google explore-t-il la page ?

Souvent en quelques jours, parfois plus. La documentation de Google parle de quelques jours à quelques semaines. Vérifiez la date de dernière exploration une semaine après.

</section>

## Sources

- Données Search Console du site concerné, relevées par l'auteur le 16 décembre 2026 (rapport « Indexation des pages » mis à jour le 11 décembre, statistiques d'exploration sur 90 jours).
- Google Search Central, « Demander à Google d'explorer à nouveau vos URL » : [developers.google.com](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
- Google Search Central, « Créer et envoyer un sitemap » : [developers.google.com](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- Aide Search Console, « Rapport Statistiques sur l'exploration » : [support.google.com](https://support.google.com/webmasters/answer/9679690)
- Aide Search Console, « Rapport sur l'indexation des pages » : [support.google.com](https://support.google.com/webmasters/answer/7440203)
