---
title: "Core Web Vitals : seuils LCP, INP et CLS, et ce qu'ils changent pour le SEO"
slug: core-web-vitals-inp-lcp-cls
status: future
date: 2026-12-23T07:30:00
origin: new
categories: [seo]
keyword: "core web vitals"
keywords_secondaires:
  - "inp lcp cls"
  - "seuils core web vitals"
  - "améliorer inp"
  - "pagespeed insights données terrain"
dek: "Trois métriques, trois seuils, un 75e centile et deux sources de mesure qui ne disent pas la même chose. Ce qu'impliquent vraiment les Core Web Vitals pour votre référencement, selon les pages officielles de Google."
seo_title: "Core Web Vitals : seuils LCP, INP, CLS et impact SEO (2026)"
meta_description: "Seuils des Core Web Vitals (LCP 2,5 s, INP 200 ms, CLS 0,1), règle du 75e centile, données terrain contre labo, et poids réel dans le classement Google."
essentiel:
  - "Les seuils « bon » sont **LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1**, mesurés au **75e centile** des chargements de page, séparément sur mobile et ordinateur."
  - "Google recommande de viser de bons Core Web Vitals pour réussir dans la recherche, mais **aucun poids chiffré** n'est publié dans ses pages officielles."
  - "**Données de terrain et données de labo diffèrent** : seule la mesure sur de vrais utilisateurs (CrUX, période glissante de 28 jours) compte pour l'évaluation."
  - "Lighthouse **ne peut pas mesurer l'INP**, faute d'interaction réelle : un bon score de labo ne prouve rien sur ce point."
---

Les Core Web Vitals reviennent dans chaque audit, avec des seuils que tout le monde cite et des affirmations sur leur poids dans le classement que presque personne ne source. J'ai relu les pages officielles de web.dev, de Google Search et de PageSpeed Insights le 3 décembre 2026 pour séparer ce qui est écrit de ce qui est supposé.

## Quels sont les trois indicateurs et leurs seuils ?

Les Core Web Vitals mesurent trois aspects de l'expérience : le chargement, l'interactivité et la stabilité visuelle. Les seuils ci-dessous sont ceux de web.dev et de PageSpeed Insights.

| Indicateur | Ce qu'il mesure | Bon | À améliorer | Mauvais |
|---|---|---|---|---|
| **LCP** (Largest Contentful Paint) | Temps d'affichage du plus grand élément visible : image, bloc de texte ou vidéo | 2,5 s ou moins | de 2,5 s à 4,0 s | plus de 4,0 s |
| **INP** (Interaction to Next Paint) | Réactivité aux clics, appuis et touches du clavier | 200 ms ou moins | de 200 ms à 500 ms | plus de 500 ms |
| **CLS** (Cumulative Layout Shift) | Décalages visuels inattendus de la mise en page | 0,1 ou moins | de 0,1 à 0,25 | plus de 0,25 |

Sources : web.dev, pages « Web Vitals » (mise à jour du 31 octobre 2024), « INP » (2 septembre 2025) et « LCP » (4 septembre 2025) ; PageSpeed Insights pour le tableau complet. La page CLS de web.dev ne porte pas de date.

<figure class="alignright">
<img src="media/core-web-vitals-chronometres.webp" alt="Plusieurs chronomètres alignés sur une surface, image des mesures de temps de chargement" loading="lazy">
<figcaption>Photo : sofiaflorina2021, CC BY-SA 2.0 (Flickr).</figcaption>
</figure>

L'INP est le plus récent. web.dev indique qu'il est devenu un indicateur stable en 2024, successeur du FID, qui ne mesurait que le délai de la toute première interaction. L'INP retient en revanche, pour toute la visite, l'interaction la plus lente, en écartant une valeur aberrante pour 50 interactions.

## Que veut dire « au 75e centile » ?

C'est la règle qui change la lecture de tous vos rapports. Une page « réussit » si **75 % des chargements** atteignent le seuil « bon », et cela pour les trois indicateurs, séparément sur mobile et sur ordinateur. web.dev l'explique ainsi : le 75e centile garantit que la page fonctionne bien pour la majorité des visiteurs, y compris dans des conditions difficiles.

Conséquence concrète : une moyenne n'a aucun sens ici. Un LCP moyen de 2,2 s peut cacher un quart de visiteurs à 4 s. Regardez la valeur du 75e centile affichée dans la Search Console ou PageSpeed Insights, pas la moyenne de votre outil d'analyse.

## Données de terrain ou de labo : lesquelles regarder ?

PageSpeed Insights affiche deux jeux de données qui se contredisent souvent, ce qui déroute.

| | Données de terrain | Données de labo |
|---|---|---|
| Origine | CrUX, expérience de vrais utilisateurs de Chrome | Lighthouse, chargement simulé |
| Conditions | Appareils et réseaux variés | Un appareil simulé (« Moto G4 » en mobile), réseau fixe |
| Période | 28 jours glissants, mise à jour quotidienne dans PageSpeed Insights | Un seul chargement, à l'instant du test |
| Sert à | Évaluer la page | Déboguer |
| INP | Mesuré | **Non mesurable** : pas d'interaction réelle |

D'après PageSpeed Insights, la page ou l'origine réussit l'évaluation si les trois indicateurs sont « bons » au 75e centile ; si les données INP sont insuffisantes, LCP et CLS suffisent. Si une page manque de visites, l'outil se replie sur l'origine entière, et à défaut n'affiche aucune donnée de terrain.

Deux pièges fréquents :

- **Corriger sur le labo et ne rien voir bouger** : les données de terrain n'évoluent qu'au rythme de la fenêtre de 28 jours. Un correctif déployé aujourd'hui apparaît progressivement, pas du jour au lendemain.
- **Un site à faible trafic n'a pas de données de terrain** : CrUX n'inclut que les pages publiques avec assez de visiteurs. Dans ce cas, le labo est votre seul repère, avec ses limites.

## Pourquoi un indicateur est-il mauvais ? Les causes documentées

web.dev ne dresse une liste de causes que pour le CLS. Pour le LCP et l'INP, les pages que j'ai lues renvoient à des guides d'optimisation distincts, que je n'ai pas détaillés ici.

| Indicateur | Causes citées par web.dev |
|---|---|
| CLS | Images ou vidéos sans dimensions connues ; polices qui s'affichent plus grandes ou plus petites que la police de secours ; publicités et widgets tiers qui se redimensionnent |
| INP | Longues tâches sur le fil principal, durée d'exécution des gestionnaires d'événements, délai avant l'affichage de l'image suivante |
| LCP | Temps de réponse du serveur, redirections, connexion et ressources qui bloquent l'affichage, inclus dans la mesure |

Pour le CLS, web.dev recommande aussi de préférer `transform` aux propriétés `height`, `width`, `top` ou `left` dans les animations.

<figure class="alignleft">
<img src="media/core-web-vitals-embouteillage.webp" alt="Embouteillage sur une autoroute, image d'un ralentissement qui empêche d'avancer" loading="lazy">
<figcaption>Photo : Rawpixel, CC0.</figcaption>
</figure>

## Les Core Web Vitals pèsent-ils sur le classement ?

La page de Google Search dit : « We highly recommend site owners achieve good Core Web Vitals for success with Search ». Elle ajoute que cela s'aligne avec ce que les systèmes de classement « cherchent à récompenser ». La page de CrUX indique que ces données servent à Google pour le facteur d'expérience de page.

Ce que ces pages **ne disent pas** : aucun pourcentage, aucun seuil à partir duquel un site serait pénalisé, aucune comparaison avec la pertinence du contenu. Je n'ai pas lu les pages de Google consacrées à l'expérience de page dans son ensemble ; je ne peux donc pas exclure une précision ailleurs. En l'état des pages lues, la lecture honnête est la suivante : de mauvais indicateurs sont une raison de corriger, pas une explication démontrée d'une baisse de trafic.

Ma règle de priorité, qui reste un jugement et pas un fait sourcé : corrigez d'abord les indicateurs classés « mauvais » sur vos pages les plus visitées, puis passez à des sujets qui ont plus d'effet sur la visibilité, comme [l'indexation](/indexation-google/) ou les [quick wins SEO](/quick-wins-seo/).

## Comment auditer ses Core Web Vitals en 20 minutes ?

1. **Search Console**, rapport « Core Web Vitals » : repérez les groupes d'URL en « mauvais », séparément pour le mobile et l'ordinateur.
2. **PageSpeed Insights** sur deux ou trois URL représentatives : lisez d'abord l'onglet « données de terrain », puis l'onglet de labo pour comprendre pourquoi.
3. **Notez les causes** par indicateur à l'aide du tableau ci-dessus, en commençant par le CLS, le plus simple à corriger.
4. **Déployez un correctif à la fois** et notez la date : vous pourrez suivre l'évolution sur la fenêtre de 28 jours.
5. **Revenez 4 semaines plus tard** : seule cette mesure confirme l'effet.

Pour les sites qui s'appuient sur beaucoup de JavaScript, voir aussi [les erreurs de SEO JavaScript](/javascript-seo-erreurs/).

<section class="faq" markdown="1">

## Questions fréquentes

### Quels sont les seuils des Core Web Vitals en 2026 ?

LCP de 2,5 secondes ou moins, INP de 200 millisecondes ou moins, CLS de 0,1 ou moins, au 75e centile, d'après web.dev et PageSpeed Insights.

### L'INP a-t-il remplacé le FID ?

Oui : web.dev présente l'INP comme le successeur du FID et indique qu'il est devenu un indicateur stable en 2024. Je n'ai pas relu le billet d'annonce, donc je ne cite pas de mois précis.

### Pourquoi mon score Lighthouse est bon alors que la Search Console signale un problème ?

Parce que la Search Console s'appuie sur des données de terrain, sur 28 jours glissants, alors que Lighthouse simule un seul chargement. De plus, Lighthouse ne mesure pas l'INP.

### Faut-il viser 100 sur PageSpeed Insights ?

Non. Le score Lighthouse (90 et plus est « bon ») est un indicateur de labo. L'évaluation Core Web Vitals repose sur les trois indicateurs de terrain.

</section>

## Sources

- web.dev, [« Web Vitals »](https://web.dev/articles/vitals), mise à jour du 31 octobre 2024.
- web.dev, [« Interaction to Next Paint (INP) »](https://web.dev/articles/inp), mise à jour du 2 septembre 2025.
- web.dev, [« Largest Contentful Paint (LCP) »](https://web.dev/articles/lcp), mise à jour du 4 septembre 2025.
- web.dev, [« Cumulative Layout Shift (CLS) »](https://web.dev/articles/cls), page sans date affichée.
- Google, [« Understanding Core Web Vitals and Google search results »](https://developers.google.com/search/docs/appearance/core-web-vitals), page sans date affichée, consultée le 3 décembre 2026.
- Chrome, [« Chrome UX Report (CrUX) »](https://developer.chrome.com/docs/crux), consultée le 3 décembre 2026.
- Google, [« About PageSpeed Insights »](https://developers.google.com/speed/docs/insights/v5/about), consultée le 3 décembre 2026.
