---
title: "Core update de décembre 2026 : non, ce n'est pas une première, et le calendrier m'agace"
slug: core-update-decembre-2026
type: news
status: publish
date: '2026-11-30T10:30:00'
origin: new
categories: [actus-seo, blog]
keyword: "core update décembre 2026"
keywords_secondaires: ["google core update december 2026", "core update google 2026"]
dek: "Une heure après avoir bouclé celle de novembre, Google annonce la core update de décembre. Tout le monde crie à l'inédit. J'ai vérifié : c'est faux. Le vrai problème est ailleurs, et il peut commencer demain."
seo_title: "Core update de décembre 2026 : ce qui m'agace"
meta_description: "Google préannonce la core update de décembre 2026. Pas une première : il l'avait fait en 2019 et 2021. Le piège du calendrier et quoi exporter."
essentiel:
  - "Google a préannoncé la core update de décembre **le 24 novembre 2026 à 16 h 03** (Paris), une heure après la fin de celle de novembre. Aucune date de départ."
  - "Ce n'est **pas une première** : juin 2019 et juillet 2021 avaient aussi été annoncées d'avance."
  - "La semaine propre pour juger novembre va du **25 novembre au 1er décembre**. Si décembre démarre le 1er, elle est déjà abîmée."
  - "À faire : **exporter** ses données Search Console. Et ne rien réécrire."
veille: "veille/2026-11-29.md, sujet 3"
sources:
  - "Google Search Status Dashboard, December 2026 core update, 24/11/2026 : https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X"
  - "Google Search Status Dashboard, November 2026 core update : https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc"
  - "Google Search Central, core updates : https://developers.google.com/search/docs/appearance/core-updates"
---

Franchement, Google aurait pu nous laisser souffler une semaine. Le 24 novembre à 15 h 03, heure de Paris, la core update de novembre est déclarée terminée. À 16 h 03, la suivante est annoncée « in December 2026 ». Une heure d'écart, pas de date, pas de durée.

Depuis, je lis que c'est « du jamais-vu » et une première historique. J'ai eu un doute, alors je suis remonté dans les archives. C'est faux.

## Une première ? Non, la troisième fois au moins

Le 2 juin 2019, Google écrit : « Tomorrow, we are releasing a broad core algorithm update ». La mise à jour sort le lendemain. Le 2 juin 2021, en annonçant celle de juin, Google glisse que celle de juillet suivra.

| Core update | Annoncée le | Délai d'annonce | Contexte |
|---|---|---|---|
| Juin 2019 | 2 juin 2019 | 1 jour | Google voulait éviter que les gens se grattent la tête après coup |
| Juillet 2021 | 2 juin 2021 | environ un mois | Deuxième moitié d'une mise à jour livrée en deux temps |
| Décembre 2026 | 24 novembre 2026 | une semaine au minimum | Pas de raison donnée, pas de jour |

Le plus drôle : en juin 2019, quand on demande à Danny Sullivan si Google préviendra aussi les fois suivantes, il répond « We probably will ». Sept ans plus tard, on en est à s'étonner que ça arrive. Je suis content qu'on nous prévienne. De là à applaudir une nouveauté, non.

Barry Schwartz, de Search Engine Roundtable, a une autre explication : sans la CMA, le gendarme britannique de la concurrence, Google n'aurait rien annoncé. Il le présente comme une intuition. Je la trouve crédible, je ne peux pas la prouver.

## Ce que je retiens du texte de Google

Deux morceaux de phrase. Google parle de mieux comprendre les contenus, « including for longer and more complex questions ». Et il promet de meilleurs résultats personnalisés à ceux qui ont activé la personnalisation.

Pour une annonce de core update, c'est bavard. Celle-ci nomme deux chantiers, et c'est le second qui me dérange. Si les résultats se personnalisent davantage, que vaut encore une position 4 mesurée depuis un navigateur sans historique ? Je n'ai pas de données pour l'affirmer, donc je ne l'affirme pas. Mais en janvier, je croirai les clics de la Search Console avant de croire un suivi de positions.

Quant aux questions longues, je vous vois venir. Non, ne lancez pas 200 pages de questions-réponses cette semaine. Une phrase dans un tableau de bord n'est pas une consigne de rédaction.

## Ce qui m'agace vraiment : la semaine de mesure

Google recommande d'attendre une semaine complète après la fin d'une core update, puis de la comparer à une semaine d'avant le lancement. Pour novembre, cela donne du 25 novembre au 1er décembre, contre du 3 au 9 novembre.

Regardez ce qu'il y a dans ces deux semaines :

- **27 novembre** : Black Friday. **30 novembre** : Cyber Monday, aujourd'hui. Bonne chance aux e-commerçants pour lire une courbe de clics.
- **1er décembre** : premier jour possible pour la mise à jour suivante. Elle peut aussi partir le 15, personne ne sait.
- **9 novembre** : début d'un bug d'enregistrement reconnu par Google, qui fait baisser les impressions du rapport IA générative jusqu'au 11. Il touche le dernier jour de la référence.

Et entre les deux, le 18 novembre, l'outil [Nozzle](https://nozzle.io/blog/google-killing-incognito-searches/) n'a reçu pendant dix heures que 11,6 % de ses relevés habituels. Il fait le lien avec le mur de connexion que Google a montré à des navigateurs privés. Si votre suivi de positions fait un trou ce jour-là, ce n'est peut-être pas la core update. Je dis peut-être : le chiffre vient d'un seul éditeur. Le contexte, c'est la fermeture progressive de l'accès aux résultats de Google, que je détaille à propos du [procès contre SerpApi](/google-serpapi-proces-outils-seo/).

Autrement dit, les bilans « gagnants et perdants de novembre » que vous allez lire reposent sur une mesure bancale. Le mien aussi, si j'en faisais un. Je préfère m'abstenir.

## Ce que je ferais maintenant

Une seule chose presse, et elle est courte :

1. Dans la Search Console, rapport Performances, exportez la semaine **du 3 au 9 novembre**. Puis, dès que les données sont complètes, celle **du 25 novembre au 1er décembre**.
2. Gardez requêtes et pages, et séparez la marque avec ces [filtres regex](/outils-seo/regex-search-console/).
3. Posez une annotation au 24 novembre, puis une autre le jour où Google lance décembre.

Méfiez-vous de la [position moyenne](/position-moyenne-search-console/) du site entier : lisez-la requête par requête. Et si vous hésitez à réécrire une page qui a reculé en novembre, attendez. La modifier maintenant, c'est ne plus jamais savoir ce qui a fait bouger quoi. La [méthode que je donnais pour novembre](/core-update-novembre-2026/) tient toujours.

Seule exception : une vraie panne. Une page en erreur 500 ne mérite pas qu'on attende Google.

## Ce que je ne sais pas

La date, la durée, l'ampleur. Ni si la personnalisation sera aussi visible en France qu'ailleurs : l'annonce vaut pour toutes les langues et tous les pays, elle ne dit rien de plus. Au 30 novembre, le tableau de bord ne signale aucun démarrage. Barry Schwartz décrit des outils de volatilité presque tous calmes, et titre sur le calme avant la tempête. Moi, pour l'instant, je vois surtout du calme. On en reparle en décembre.

<section class="faq" markdown="1">

## Questions fréquentes

### La core update de décembre 2026 a-t-elle commencé ?

Pas au 30 novembre 2026. Le tableau de bord de Google n'affiche que la préannonce du 24 novembre, sans date de départ.

### Faut-il modifier son site avant ?

Non, sauf panne technique. Google ne donne aucune consigne nouvelle, et une modification faite maintenant brouillerait la lecture des deux mises à jour.

</section>

Sources : [préannonce de décembre](https://status.search.google.com/incidents/AXrqxXXdtSjj3672ux7X) et [fin de novembre](https://status.search.google.com/incidents/WLxcJyC6jMWMfryxsKMc) sur le tableau de bord Google ; [documentation Google sur les core updates](https://developers.google.com/search/docs/appearance/core-updates) ; [anomalies de données Search Console](https://support.google.com/webmasters/answer/6211453) ; Search Engine Roundtable, [juin 2019](https://www.seroundtable.com/google-june-2019-core-update-27663.html), [suites de juin 2019](https://www.seroundtable.com/google-to-pre-announce-future-core-updates-27716.html), [juin 2021](https://www.seroundtable.com/google-june-2021-core-update-31527.html) et [29 novembre 2026](https://www.seroundtable.com/google-search-ranking-volatility-calm-before-the-storm-42638.html).
