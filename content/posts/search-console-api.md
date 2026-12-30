---
title: "API Search Console : ce qu'elle donne de plus que l'interface, ses limites et un premier script"
slug: search-console-api
status: future
date: '2027-01-12T07:30:00'
origin: new
categories: [seo-technique]
keyword: "search console api"
keywords_secondaires: ["google search console api", "api search console python", "search console api limits", "exporter données search console"]
seo_title: "API Search Console : limites, accès et premier script"
meta_description: "L'API Search Console sort 25 000 lignes par requête au lieu de 1 000. Accès, quotas, données IA, pièges des totaux et script Python commenté."
dek: "L'API Search Console est gratuite et sort jusqu'à 50 000 lignes par jour et par type de recherche, là où l'interface s'arrête à 1 000. Elle isole aussi les performances dans les réponses IA. En revanche, elle ne rend pas les requêtes que Google masque."
essentiel:
  - "**1 000 lignes** à l'export dans l'interface, **25 000 par requête** avec l'API, 50 000 par jour et par type de recherche."
  - "**Réponses IA** : le paramètre `scope: generativeAi` les isole, avec des données depuis le 18 mai 2026."
  - "**Inspection d'URL** : 2 000 URL par jour et par site."
  - "**Le piège** : la somme des requêtes ne fait jamais le total du site, et ce n'est pas une erreur de votre script."
sources:
  - "Google, Search Console API, Search Analytics: query : https://developers.google.com/webmaster-tools/v1/searchanalytics/query"
  - "Google, Search Console API, Usage Limits : https://developers.google.com/webmaster-tools/limits"
  - "Google, Search Console API, Getting your performance data : https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data"
  - "Google Search Central, A deep dive into Search Console performance data filtering and limits (octobre 2022) : https://developers.google.com/search/blog/2022/10/performance-data-deep-dive"
  - "Google, Search Console API, index.inspect : https://developers.google.com/webmaster-tools/v1/urlInspection.index/inspect"
  - "Aide Search Console, Exportation groupée vers BigQuery : https://support.google.com/webmasters/answer/12918484?hl=fr"
---

Si votre site reçoit des visites sur plus de 1 000 requêtes, l'export de la Search Console vous en cache une partie. L'API règle ce problème, et elle est gratuite. Elle en laisse un autre intact, que beaucoup découvrent après avoir écrit leur script : les requêtes anonymisées.

## Interface, API ou BigQuery : que choisir ?

| | Interface | API | Export BigQuery |
|---|---|---|---|
| Lignes | 1 000 par export | 25 000 par requête, 50 000 par jour et par type de recherche | Toutes, sauf requêtes anonymisées |
| Historique | 16 mois | 16 mois | À partir de l'activation seulement |
| Compétence | Aucune | Un peu de Python, ou un connecteur | SQL |
| Coût | Gratuit | Gratuit | Facturation Google Cloud au-delà du volume gratuit |

Mon conseil : restez sur l'interface tant que vos exports font moins de 1 000 lignes. Passez à l'API pour un gros site, plusieurs sites, ou un rapport à refaire chaque mois. BigQuery se justifie quand vous voulez garder l'historique au-delà de 16 mois ; dans ce cas, activez-le tôt, car il ne remonte pas le temps.

## Ce que l'API Search Console permet de faire

Elle couvre quatre usages :

- **Search Analytics** : clics, impressions, CTR et position, par requête, page, pays, appareil, date ou heure ;
- **Inspection d'URL** : le statut d'indexation d'une page ;
- **Sitemaps** : lister, envoyer, supprimer ;
- **Sites** : lister les propriétés du compte.

Elle ne donne ni le rapport d'indexation complet, ni les liens. Elle ne permet pas non plus de demander une indexation : l'inspection par l'API lit la version connue de Google, sans tester la page en direct.

## Obtenir un accès en cinq étapes

Pour un script qui tourne seul, je préfère un compte de service : pas de fenêtre de connexion à valider.

1. Créez un projet dans la **console Google Cloud**.
2. Dans la bibliothèque d'API, activez **Google Search Console API**.
3. Créez un **compte de service**, puis une clé au format JSON.
4. Dans la Search Console, ouvrez **Paramètres > Utilisateurs et autorisations** et ajoutez l'adresse e-mail du compte de service. L'accès restreint suffit pour lire.
5. Installez les bibliothèques : `pip install google-api-python-client google-auth`.

L'étape 4 est celle qu'on oublie. Sans elle, l'API répond par une erreur 403 alors que tout le reste est correct.

Ne mettez jamais la clé JSON dans un dépôt git, même privé. Elle donne accès aux données sans mot de passe.

## Un premier script pour dépasser les 1 000 lignes

Ce script récupère toutes les lignes requête et page d'une journée, par paquets de 25 000. Il suit la méthode de Google : une journée à la fois, puis `startRow` jusqu'à une réponse vide.

```python
from google.oauth2 import service_account
from googleapiclient.discovery import build

SITE = "sc-domain:exemple.fr"   # ou "https://www.exemple.fr/"
JOUR = "2027-01-05"

acces = service_account.Credentials.from_service_account_file(
    "cle.json",
    scopes=["https://www.googleapis.com/auth/webmasters.readonly"],
)
api = build("searchconsole", "v1", credentials=acces)

lignes, debut = [], 0
while True:
    reponse = api.searchanalytics().query(siteUrl=SITE, body={
        "startDate": JOUR,
        "endDate": JOUR,
        "dimensions": ["query", "page"],
        "type": "web",
        "rowLimit": 25000,
        "startRow": debut,
    }).execute()
    paquet = reponse.get("rows", [])
    if not paquet:
        break
    lignes += paquet
    debut += len(paquet)

print(len(lignes), "lignes")
```

Trois détails font perdre du temps :

- **`siteUrl` doit être exact.** Une propriété de domaine s'écrit `sc-domain:exemple.fr`. Une propriété à préfixe garde son `https://` et sa barre finale.
- **Les dates sont à l'heure du Pacifique**, pas à celle de Paris.
- **Les données arrivent en général avec deux à trois jours de décalage.** Une réponse vide pour hier est normale. Pour des chiffres provisoires, ajoutez `"dataState": "all"`.

## Isoler les AI Overviews et l'AI Mode avec l'API

Ajoutez `"scope": "generativeAi"` au corps de la requête. D'après la documentation, vous obtenez alors les seules performances dans les fonctions d'IA générative, pour les types `web`, `webMultimodal` et `discover`, avec des données à partir du **18 mai 2026**.

Sans ce paramètre, la valeur est `overall` : l'IA est comprise dans le total. N'additionnez donc pas les deux résultats, vous compteriez deux fois les mêmes impressions. Pour lire ces chiffres, voyez [le mode d'emploi du rapport IA générative](/search-console-rapport-ia/).

## Pourquoi vos totaux ne tombent pas juste

Vous additionnez les clics de toutes les requêtes et trouvez moins que le total du site. Deux raisons, toutes deux documentées par Google.

**Les requêtes anonymisées.** Une requête tapée par trop peu de personnes, quelques dizaines sur deux à trois mois, est retirée des lignes pour protéger la vie privée. Ses clics restent dans le total. Aucun réglage ne la fait revenir, ni dans l'API ni dans BigQuery.

**Le regroupement.** Dès que vous demandez la dimension `page` ou `query`, Google peut écarter des lignes pour limiter le calcul.

La conséquence pratique est simple : prenez vos totaux dans une requête **sans** `page` ni `query`, et gardez le détail pour l'analyse. L'écart entre les deux est une information. S'il est grand, une bonne part de votre trafic vient de requêtes rares.

Attention aussi à la position : regroupée par page ou par propriété, elle ne se calcule pas de la même façon. J'en parle dans [ce que mesure la position moyenne](/position-moyenne-search-console/).

## Quelles sont les limites de l'API ?

| Ressource | Limite documentée |
|---|---|
| Lignes par requête | 25 000 (1 000 par défaut) |
| Lignes par jour, par site et par type de recherche | 50 000 |
| Search Analytics | 1 200 requêtes par minute et par site |
| Inspection d'URL | 2 000 par jour et 600 par minute, par site |

Il existe en plus un quota de charge. Les requêtes les plus coûteuses regroupent par page **et** par requête sur une longue période. Si vous recevez « quota exceeded », attendez 15 minutes, puis découpez par jour au lieu de demander six mois d'un coup.

## Trois usages qui valent l'effort

1. **Trouver les requêtes en positions 4 à 15** sur tout le site, y compris celles que l'export coupe. C'est la base de la méthode décrite dans [quick wins SEO](/quick-wins-seo/).
2. **Repérer deux pages qui se partagent une requête** : regroupez par requête, gardez celles qui ont au moins deux pages avec des impressions, puis lisez [comment traiter une cannibalisation](/cannibalisation-seo/).
3. **Suivre l'indexation d'un lot de pages** avec l'inspection d'URL. À 2 000 par jour, un site moyen se contrôle en une fois. La date de dernière exploration montre si Google a vu votre nouvelle version, ce qui change le diagnostic, comme je l'ai constaté sur [des articles réécrits que Google n'avait pas relus](/articles-reecrits-pas-reexplores/).

## Et sans coder ?

Looker Studio propose un connecteur Search Console gratuit, et plusieurs modules pour Google Sheets interrogent l'API à votre place. Avant d'autoriser un outil tiers, regardez les droits demandés : la lecture seule suffit pour un rapport. Un outil qui réclame la gestion complète de vos propriétés doit pouvoir dire pourquoi.

<section class="faq" markdown="1">

## Questions fréquentes

### L'API Search Console est-elle gratuite ?

Oui, dans la limite des quotas. Il faut un projet Google Cloud, mais l'API elle-même n'est pas facturée.

### Peut-on utiliser une simple clé d'API ?

Non. Les données d'un site sont privées : il faut une autorisation OAuth ou un compte de service ajouté à la propriété.

### L'API permet-elle de demander l'indexation d'une page ?

Non. L'inspection lit un statut. La demande d'indexation se fait à la main dans la Search Console.

### Peut-on récupérer plus de 16 mois ?

Pas après coup. Il faut enregistrer les données au fur et à mesure, avec un script quotidien ou l'export BigQuery.

</section>

## Sources

- Google, Search Console API, « Search Analytics: query » : [developers.google.com](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)
- Google, Search Console API, « Usage Limits » : [developers.google.com](https://developers.google.com/webmaster-tools/limits)
- Google, Search Console API, « Getting your performance data » : [developers.google.com](https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data)
- Google Search Central, « A deep dive into Search Console performance data filtering and limits », octobre 2022 : [developers.google.com](https://developers.google.com/search/blog/2022/10/performance-data-deep-dive)
- Google, Search Console API, « index.inspect » : [developers.google.com](https://developers.google.com/webmaster-tools/v1/urlInspection.index/inspect)
- Aide Search Console, « Exportation groupée vers BigQuery » : [support.google.com](https://support.google.com/webmasters/answer/12918484?hl=fr)
