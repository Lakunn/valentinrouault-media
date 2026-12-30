---
title: "Google Discover, c'est quoi ? Fonctionnement, réglages et ce qu'un site peut en attendre"
slug: google-discover-definition
status: future
date: '2027-01-08T07:30:00'
origin: new
categories: [seo]
keyword: "google discover c'est quoi"
keywords_secondaires: ["google discover", "comment fonctionne google discover", "désactiver google discover", "apparaître dans google discover"]
seo_title: "Google Discover : c'est quoi et comment y apparaître ?"
meta_description: "Google Discover est le flux d'articles que Google affiche sans recherche. Où le trouver, comment le régler, ce qu'il faut pour y apparaître et ses limites."
dek: "Google Discover est le flux d'articles et de vidéos que Google affiche sur votre téléphone sans que vous ayez rien cherché. Pour un média, c'est une source de trafic énorme et instable. Pour la plupart des autres sites, c'est un bonus, pas une stratégie."
essentiel:
  - "**Définition** : un flux personnalisé, sans requête, alimenté par vos centres d'intérêt et votre activité Google."
  - "**Pour y entrer** : être indexé et respecter les règles de contenu. Aucune balise spéciale, et aucune garantie."
  - "**Le réglage technique qui compte** : une image d'au moins 1 200 px de large et `max-image-preview:large`."
  - "**Le risque** : en novembre 2026, le trafic Discover de titres de presse français a reculé de 40,1 % en médiane, selon Wysistat."
sources:
  - "Google Search Central, Discover et votre site Web (mis à jour le 8 décembre 2026) : https://developers.google.com/search/docs/appearance/google-discover?hl=fr"
  - "Google Search Central, Mise à jour principale de Google Discover de février 2026 (5 février 2026) : https://developers.google.com/search/blog/2026/02/discover-core-update?hl=fr"
  - "Aide Recherche Google, Personnaliser le contenu affiché dans Discover : https://support.google.com/websearch/answer/2819496?hl=fr"
  - "Aide Search Console, Rapport sur les performances pour Discover : https://support.google.com/webmasters/answer/9216516?hl=fr"
  - "Blog du Modérateur, Google Discover, première source de trafic des médias français (baromètre APIG, mars 2025) : https://www.blogdumoderateur.com/google-discover-premiere-source-trafic-medias-francais/"
  - "Siècle Digital, étude Wysistat sur 168 titres de presse (26 novembre 2026) : https://siecledigital.fr/2026/11/26/google-ai-overviews-ne-serait-pas-le-principal-responsable-de-la-chute-du-trafic-des-medias/"
---

Vous ouvrez l'application Google, vous n'avez rien tapé, et des articles sont déjà là : une critique du film vu hier, votre club de foot, une recette. C'est Discover. La différence avec la recherche tient en une phrase : dans la recherche, vous posez une question ; dans Discover, Google devine ce qui va vous intéresser.

## Où se trouve Google Discover ?

Selon l'aide de Google, on y accède de trois façons :

- dans l'**application Google**, sur Android comme sur iPhone ;
- sur **google.com**, depuis le navigateur d'un téléphone ;
- sur certains appareils Android, en **balayant l'écran d'accueil vers la droite**.

Chrome affiche aussi des articles suggérés quand on ouvre un nouvel onglet sur mobile. Discover est donc avant tout un produit de téléphone.

## Comment Google Discover choisit-il les articles ?

Google s'appuie sur votre activité : recherches, navigation enregistrée si l'option « Activité sur le Web et les applications » est activée, centres d'intérêt suivis ou masqués. Il croise cela avec les signaux de qualité qu'il utilise déjà pour la recherche.

Un article ancien peut ressortir s'il correspond à un centre d'intérêt. Discover n'est pas Google Actualités, et il n'est pas réservé à la presse : Google cite le sport, la santé, le divertissement et le mode de vie.

| | Recherche Google | Discover |
|---|---|---|
| Point de départ | Une requête | Vos centres d'intérêt |
| Durée de vie d'un contenu | Des mois, des années | Souvent quelques jours |
| Ce qu'on optimise | La réponse à une question | Le sujet, le titre, l'image |
| Prévisible ? | En partie | Non, et Google l'écrit |

La ligne sur la durée de vie est mon appréciation, pas un chiffre de Google.

## Comment activer, régler ou désactiver Discover ?

- **Masquer un sujet ou un site** : sur la carte de l'article, ouvrez le menu, puis choisissez « ne m'intéresse pas » ou « Ne pas afficher les contenus » de cette source.
- **Suivre un éditeur** : ajoutez-le à vos favoris depuis la recherche ou depuis Discover.
- **Tout couper** : dans l'application Google, touchez votre photo de profil, ouvrez les paramètres et désactivez Discover.

Google prévient qu'il modifie ces réglages en ce moment. Les libellés peuvent donc différer sur votre téléphone.

## Comment apparaître dans Google Discover ?

Vous ne demandez pas à entrer. D'après la documentation, un contenu est éligible dès qu'il est **indexé** et qu'il respecte le règlement de Discover, sans balise ni données structurées particulières. Éligible ne veut pas dire affiché.

Voici ce que Google recommande, dans l'ordre où je le vérifierais sur un site.

1. **L'image.** Au moins 1 200 px de large, plus de 300 000 pixels au total, au format 16:9. Une grande image a plus de chances d'amener des visites, dit Google.
2. **L'autorisation de l'afficher en grand.** La balise robots doit contenir `max-image-preview:large`.
3. **L'image déclarée.** Elle se donne dans `og:image` ou dans les données structurées. Pas de logo, pas de visuel couvert de texte.
4. **Le titre.** Il résume le contenu sans cacher l'essentiel. « Vous ne devinerez jamais » est exactement ce que Google dit vouloir réduire.
5. **Le sujet.** Un angle actuel, ou une information qu'on ne trouve pas ailleurs.

Pour contrôler les points 2 et 3, affichez le code source d'un article et cherchez `max-image-preview`, puis `og:image`. Si la première recherche ne donne rien, commencez par là : c'est un réglage de quelques minutes dans la plupart des extensions SEO.

```html
<meta name="robots" content="index, follow, max-image-preview:large">
<meta property="og:image" content="https://www.exemple.fr/images/photo-1600x900.jpg">
```

## Ce que la mise à jour de février 2026 a changé

Le 5 février 2026, Google a annoncé une mise à jour principale consacrée à Discover. Trois objectifs affichés : davantage de sites du pays de l'utilisateur, moins de sensationnalisme, et plus de contenus approfondis venant de sites compétents sur leur sujet. Elle a commencé aux États-Unis, en anglais, avec une extension annoncée aux autres pays dans les mois suivants.

Le détail intéressant est ailleurs. Google précise que l'expertise s'évalue **thème par thème**. Un journal local qui tient une vraie rubrique jardinage peut être reconnu sur le jardinage. Un site de cinéma qui publie un seul article de jardinage, non.

J'en tire une règle simple : si vous sortez de votre sujet pour attraper une tendance, n'attendez rien de Discover.

## Faut-il miser sur Discover ?

Pour la presse, la question ne se pose plus. En décembre 2024, 569 des 820 millions de clics apportés par Google aux éditeurs français venaient de Discover, contre 189 millions pour la recherche, d'après le baromètre de l'APIG.

Cette dépendance se paie. Une étude Wysistat sur 168 titres français, publiée en novembre 2026, attribue à Discover un tiers de la baisse de trafic des sites en recul, contre 11 % aux AI Overviews. Après le nettoyage de novembre, le recul médian du trafic Discover atteignait 40,1 %. Google l'écrit d'ailleurs lui-même : ce trafic est moins fiable que celui de la recherche, et il faut le traiter comme un complément.

Mon avis, selon votre site :

| Votre site | Ce que je ferais |
|---|---|
| Média, blog d'actualité | Travailler Discover, sans jamais en faire la seule source de trafic |
| Blog spécialisé (cuisine, sport, voyage) | Régler les images une fois pour toutes, puis observer |
| E-commerce, site de service, B2B | Vérifier le réglage d'image et passer à autre chose |

Pour les deux derniers cas, l'effort rapporte davantage sur [les requêtes proches de la première page](/quick-wins-seo/).

## Comment mesurer son trafic Discover ?

Dans la Search Console, un rapport « Discover » apparaît sous les performances **seulement si** votre site a dépassé un seuil minimal d'impressions. S'il n'est pas dans votre menu, vous n'avez presque pas de visibilité dans Discover : ce n'est pas un bug.

Le rapport donne les clics, les impressions et le CTR sur 16 mois au plus. Il ne contient aucune requête, puisqu'il n'y a pas de recherche. Regardez surtout quelles pages sortent : leurs points communs en disent plus que la courbe.

Dans Google Analytics, ces visites sont mal isolées. Je pars toujours de la Search Console pour cette question ; j'explique pourquoi les deux outils divergent dans [Search Console ou Google Analytics](/search-console-vs-google-analytics/).

<section class="faq" markdown="1">

## Questions fréquentes

### Google Discover est-il gratuit ?

Oui, pour le lecteur comme pour le site. On ne paie pas pour y apparaître dans les résultats naturels ; des annonces peuvent s'y afficher, via Google Ads.

### Pourquoi mon trafic Discover s'est-il effondré ?

Les causes possibles sont nombreuses : sujet passé de mode, mise à jour de Google, règle enfreinte. Commencez par la rubrique « Sécurité et actions manuelles » de la Search Console, puis comparez la date de la chute au [calendrier des mises à jour 2026](/mises-a-jour-google-2026-calendrier/).

### Quelle est la différence entre Discover et Google Actualités ?

Google Actualités rassemble l'actualité et s'ouvre pour s'informer. Discover mélange tous les sujets, récents ou non, et s'affiche sans qu'on le demande.

### Faut-il un flux RSS pour être dans Discover ?

Non, l'indexation suffit.

</section>

## Sources

- Google Search Central, « Discover et votre site Web », mis à jour le 8 décembre 2026 : [developers.google.com](https://developers.google.com/search/docs/appearance/google-discover?hl=fr)
- Google Search Central, « Mise à jour principale de Google Discover de février 2026 » : [developers.google.com](https://developers.google.com/search/blog/2026/02/discover-core-update?hl=fr)
- Aide Recherche Google, « Personnaliser le contenu affiché dans Discover » : [support.google.com](https://support.google.com/websearch/answer/2819496?hl=fr)
- Aide Search Console, « Rapport sur les performances pour Discover » : [support.google.com](https://support.google.com/webmasters/answer/9216516?hl=fr)
- Blog du Modérateur, baromètre APIG, mars 2025 : [blogdumoderateur.com](https://www.blogdumoderateur.com/google-discover-premiere-source-trafic-medias-francais/)
- Siècle Digital, étude Wysistat, 26 novembre 2026 : [siecledigital.fr](https://siecledigital.fr/2026/11/26/google-ai-overviews-ne-serait-pas-le-principal-responsable-de-la-chute-du-trafic-des-medias/)
