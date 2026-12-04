---
title: "SEO technique : les règles chiffrées de Google, de robots.txt aux redirections"
slug: seo-technique-guide
status: future
date: 2026-12-21T07:30:00
origin: new
categories: [seo]
keyword: "seo technique"
keywords_secondaires:
  - "seo technique guide"
  - "limites robots.txt sitemap"
  - "404 et seo"
  - "canonical google"
  - "crawl budget"
dek: "500 Kio pour robots.txt, 50 000 URL par sitemap, 2 Mo lus par Googlebot, 10 sauts de redirection : les chiffres de la documentation de Google réunis en un guide de SEO technique, avec ce que Google dit ne pas être un problème."
seo_title: "SEO technique : règles et limites chiffrées de Google (2026)"
meta_description: "Le guide de SEO technique fondé sur la documentation de Google : limites de robots.txt et des sitemaps, 404, canonical, JavaScript, redirections, crawl budget."
essentiel:
  - "Les **limites chiffrées** à retenir : robots.txt 500 Kio, sitemap 50 000 URL ou 50 Mo non compressé, Googlebot lit les 2 premiers Mo d'un fichier, une redirection de plus de 5 sauts est traitée comme une erreur 404 pour robots.txt."
  - "**Les 404 ne pénalisent pas un site** : Google écrit que c'est « une partie normale du fonctionnement du web ». Ce qui pose problème : les soft 404 et les redirections de masse vers l'accueil."
  - "**robots.txt ne sert pas à désindexer** : pour exclure une page de Google, il faut `noindex` ou un mot de passe."
  - "Le **crawl budget** ne concerne que les très gros sites : environ un million de pages mises à jour chaque semaine, ou 10 000 pages mises à jour chaque jour."
---

Le SEO technique a la réputation d'un domaine flou, plein de règles non écrites. Pourtant, une grande partie de ce qui compte est écrite noir sur blanc par Google, avec des chiffres. J'ai relu treize pages de la documentation Search Central le 4 décembre 2026 pour en tirer un guide : les règles chiffrées, les erreurs que Google liste lui-même, et ce qu'il dit ne **pas** être un problème. Aucune de ces pages n'affiche de date de mise à jour dans la version que j'ai consultée.

## Comment Google traite-t-il une page : crawl, indexation, affichage ?

Google décrit trois étapes, et précise que « not all pages make it through each stage ». Ce n'est donc jamais garanti.

| Étape | Ce qui se passe | Ce qui peut bloquer |
|---|---|---|
| **Crawl** | Découverte par les liens, les pages connues et les sitemaps ; rendu avec une version récente de Chrome | robots.txt, connexion obligatoire, erreurs serveur ou réseau |
| **Indexation** | Analyse du texte, des balises title, des images ; regroupement des doublons et choix d'une canonique | Contenu de faible qualité, balises meta robots qui interdisent l'indexation, conception qui gêne l'analyse |
| **Affichage** | Choix des pages pertinentes selon le lieu, la langue, l'appareil | Contenu non pertinent ou de faible qualité, règles meta robots |

Google ajoute qu'il n'accepte pas de paiement pour crawler plus souvent ou classer plus haut, et qu'il ne garantit ni crawl, ni indexation, ni affichage, même pour un site qui suit ses recommandations.

## robots.txt : quelles sont les règles ?

<figure class="alignright">
<img src="media/seo-technique-plan-architecture.webp" alt="Plan d'architecte posé sur une table, image de l'architecture technique d'un site" loading="lazy">
<figcaption>Photo : Karol Dach, CC0 (StockSnap).</figcaption>
</figure>

| Règle | Ce que dit Google |
|---|---|
| Taille maximale | 500 kibioctets ; le contenu au-delà est ignoré |
| Mise en cache | Jusqu'à 24 heures en général |
| Emplacement | À la racine, un fichier par hôte, protocole et port, sensible à la casse |
| Champs reconnus | `user-agent`, `allow`, `disallow`, `sitemap` ; `crawl-delay` n'est pas pris en charge |
| Redirections | Jusqu'à cinq sauts suivis, puis le fichier est traité comme un 404 |
| Réponse 4xx (hors 429) | Traité comme s'il n'y avait pas de robots.txt : aucune restriction |
| Réponse 5xx ou 429 | Arrêt du crawl pendant 12 heures, puis dernière version valide jusqu'à 30 jours |
| Conflit entre règles | La règle la plus spécifique (chemin le plus long) l'emporte ; à égalité, la moins restrictive |

Le piège le plus courant : **robots.txt n'est pas un moyen de garder une page hors de Google**, d'après la documentation. Une page bloquée peut quand même apparaître dans les résultats, sans description, si d'autres pages pointent vers elle. Pour l'exclure, il faut `noindex` (ce qui suppose que Google puisse lire la page) ou un mot de passe. Et ne bloquez pas les CSS, JavaScript et images qui aident Google à comprendre la page. Pour les robots d'IA, voir [robots.txt et bots d'IA](/robots-txt-bots-ia/).

## Sitemaps : quelles limites et quelles règles ?

| Règle | Valeur |
|---|---|
| URL par sitemap | 50 000 |
| Poids par sitemap | 50 Mo non compressé (la compression ne change pas la limite) |
| Index de sitemaps | 50 000 sitemaps maximum, jusqu'à 500 index par site dans la Search Console, pas d'index imbriqués |
| `priority` et `changefreq` | Ignorés par Google |
| `lastmod` | Utilisé seulement s'il est « constamment et vérifiablement exact » ; une modification de copyright n'est pas une mise à jour significative |
| Formats | XML, RSS, Atom, texte brut ; un sitemap HTML ne se soumet pas |

Les URL doivent être absolues, canoniques et celles que vous voulez voir dans les résultats. Google traite le sitemap comme « un simple indice » : il ne garantit pas le crawl. Ne le soumettez pas plusieurs fois par jour s'il n'a pas changé.

## Faut-il corriger toutes les erreurs 404 ?

Non, et c'est probablement l'idée reçue la plus coûteuse en temps. D'après la documentation de Google : « 404 errors are a normal part of how the web works ». Un 404 ou un 410 sur une page disparue ne déclenche pas d'action manuelle et ne nuit pas à l'indexation ou au classement global du site.

<figure class="alignleft">
<img src="media/seo-technique-cles.webp" alt="Clés à molette alignées sur une surface, image des outils du SEO technique" loading="lazy">
<figcaption>Photo : Krzysztof Puszczyński, CC0 (StockSnap).</figcaption>
</figure>

| Situation | Que dit Google | Action |
|---|---|---|
| URL inconnue ou mal saisie | Peut généralement être ignorée | Aucune |
| 404 sur une page supprimée volontairement | Ne réduit pas la capacité de crawl | Retirer l'URL du sitemap |
| Page déplacée | Un 301 est approprié **s'il existe un remplaçant équivalent** | Redirection 301 vers la page équivalente |
| Page supprimée définitivement | 404 et 410 sont traités de la même façon pour l'indexation ; le 410 peut espacer un peu plus le crawl | 404 ou 410 |
| Redirection de masse vers l'accueil | Traitée comme un **soft 404** | À éviter |
| URL en 404 bloquée dans robots.txt | Google doit pouvoir crawler l'URL pour voir le code | Ne pas bloquer |

Un **soft 404** est une page qui dit « introuvable » mais renvoie un code 200, ou une page vide. Elle est exclue de la recherche, et elle gaspille du crawl. Causes citées : fichier manquant, base de données coupée, page de recherche interne vide, JavaScript non chargé.

## Canonical et doublons : comment dire à Google quelle URL garder ?

| Méthode | Force du signal |
|---|---|
| Redirection | Forte |
| `rel="canonical"` | Forte |
| Présence dans le sitemap | Faible |

Aucune n'est obligatoire : Google écrit que votre site s'en sortira probablement bien sans préférence. Quelques règles : un canonical auto-référent sur la page canonique, des URL absolues, la balise uniquement dans le `<head>`. Pour un site en rendu côté client, ne modifiez pas le canonical par JavaScript s'il est déjà dans le HTML.

Erreurs listées par Google : canonicaliser par robots.txt, utiliser `noindex` pour choisir une canonique (cela bloque la page), mettre un fragment d'URL, utiliser des canonicals différents selon les méthodes, laisser la version HTTP dans le sitemap. Google préfère HTTPS sauf certificat invalide, redirection de HTTPS vers HTTP ou canonical vers HTTP.

## JavaScript : que doit-on vérifier ?

D'après Google, toutes les pages en statut 200 passent par la file de rendu, sauf instruction `noindex`. Le délai est de quelques secondes, parfois plus. Points de contrôle :

- les liens sont des `<a href>` : pas de fragments du type `#/produits` ;
- le **canonical** est dans le HTML d'origine ; s'il est ajouté en JavaScript, il doit être unique et identique ;
- **ne comptez pas sur JavaScript pour retirer un `noindex`** : quand Google le voit, il peut sauter le rendu ;
- ne bloquez pas les fichiers JavaScript dans robots.txt : Google ne rend pas le JavaScript des fichiers ou pages bloqués ;
- le rendu côté serveur ou le pré-rendu reste recommandé, car tous les robots n'exécutent pas JavaScript ;
- pour une application monopage, un soft 404 se traite par une redirection JavaScript vers une URL qui renvoie un vrai 404, ou par un `noindex` ajouté sur la page d'erreur.

Pour aller plus loin : [les erreurs de SEO JavaScript](/javascript-seo-erreurs/) et [les bonnes pratiques](/bonnes-pratiques-javascript-seo/).

## Redirections et migration : combien de temps et combien de sauts ?

| Sujet | Règle de Google |
|---|---|
| Redirections permanentes | 301, 308 : signal fort de canonique ; 302, 307 : signal faible |
| Sauts suivis | Jusqu'à 10 pour Googlebot ; viser « pas plus de 3 et moins de 5 », idéalement une redirection directe |
| Durée de conservation | Au moins un an, « as long as possible » |
| PageRank | Les redirections permanentes n'en font pas perdre : « Don't worry about link credit » |
| Délai de la migration | Quelques semaines ou plus pour un site moyen |
| Outil « Changement d'adresse » | Uniquement pour un changement de domaine ou de sous-domaine, inutile pour HTTP vers HTTPS ou www vers non-www |

Erreurs fréquentes : oublier un `noindex` ou un blocage robots.txt de la préproduction, rediriger vers des URL inexistantes, ne pas mettre les sitemaps à jour, rediriger de nombreuses URL vers une seule page non pertinente. Changez **une seule chose à la fois**.

## Googlebot et crawl budget : qui est concerné ?

Googlebot lit les **2 premiers Mo** d'un fichier d'un type pris en charge (64 Mo pour un PDF), non compressé, ressource par ressource. Au-delà, il arrête le téléchargement. Il ne devrait pas accéder à votre site plus d'une fois toutes les quelques secondes en moyenne.

Le crawl budget, lui, ne concerne que de très gros sites. Google cite, « à titre d'estimation grossière », environ **un million de pages uniques** mises à jour chaque semaine, ou **10 000 pages** mises à jour chaque jour, ou une forte proportion d'URL « Découverte, actuellement non indexée ». Sinon, un sitemap à jour et un coup d'œil régulier au rapport d'indexation suffisent. Les 404 déjà connus ne pèsent pas sur ce budget.

À ne pas faire pour « économiser » du budget : utiliser `noindex` (Google doit quand même demander la page) ou modifier robots.txt de façon répétée. Pour les nouvelles pages, Google précise que l'indexation prend plusieurs jours au minimum, souvent trois jours ou plus ; le jour même est réservé aux sites d'actualité.

## Par où commencer sur votre site ?

1. Ouvrez **robots.txt** : vérifiez qu'il répond en 200, qu'il fait moins de 500 Kio, et qu'il ne bloque pas de CSS ni de JavaScript.
2. Contrôlez vos **sitemaps** : seulement des URL canoniques en 200, sans doublon.
3. Dans la Search Console, rapport d'indexation : classez les motifs d'exclusion avant de corriger quoi que ce soit. Voir [exploré actuellement non indexé](/exploree-actuellement-non-indexee/).
4. Cherchez les **soft 404** et les redirections de masse vers l'accueil.
5. Vérifiez vos **canonicals** sur dix pages représentatives.
6. Mesurez les [Core Web Vitals](/core-web-vitals-inp-lcp-cls/) ensuite : ils pèsent moins que l'indexation.

<section class="faq" markdown="1">

## Questions fréquentes

### Un 404 nuit-il au référencement ?

D'après Google, non : un 404 sur une page disparue ne nuit pas à l'indexation ni au classement global. Ce sont les soft 404 et les redirections de masse vers l'accueil qui posent problème.

### Peut-on désindexer une page avec robots.txt ?

Non. Une page bloquée peut rester dans les résultats, sans description. Utilisez `noindex` (la page doit rester crawlable) ou un mot de passe.

### Mon site est-il concerné par le crawl budget ?

Seulement s'il compte environ un million de pages mises à jour chaque semaine, ou 10 000 pages mises à jour chaque jour, selon l'estimation de Google. Sinon, ce n'est pas votre sujet.

### Combien de temps garder une redirection 301 ?

Au moins un an, d'après Google, et aussi longtemps que possible.

</section>

## Sources

Documentation Google Search Central, pages consultées le 4 décembre 2026 (aucune ne porte de date de mise à jour dans la version lue) :

- [Comment fonctionne la recherche Google](https://developers.google.com/search/docs/fundamentals/how-search-works)
- [Introduction à robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro) et [spécification robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)
- [Créer un sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) et [sitemaps volumineux](https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps)
- [Résoudre les erreurs de crawl](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors) et [codes HTTP et erreurs réseau](https://developers.google.com/search/docs/crawling-indexing/http-network-errors)
- [Consolider les URL en double](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Bases du SEO JavaScript](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Redirections 301](https://developers.google.com/search/docs/crawling-indexing/301-redirects) et [migration de site avec changement d'URL](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Googlebot](https://developers.google.com/search/docs/crawling-indexing/googlebot) et [gestion du crawl budget](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)
