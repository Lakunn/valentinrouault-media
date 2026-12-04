---
title: "Suivre le trafic de ChatGPT et des IA dans GA4 : méthode pas à pas"
slug: chatgpt-trafic-ga4
status: future
date: 2026-12-16T07:30:00
origin: new
categories: [seo]
keyword: "trafic chatgpt ga4"
keywords_secondaires:
  - "groupe de canaux ga4 ia"
  - "suivre les visites depuis chatgpt"
  - "ai assistant ga4"
dek: "GA4 range maintenant le trafic des assistants IA dans un canal à part, mais ne sépare pas les clics des AI Overviews. Où le trouver, comment créer votre propre groupe de canaux, et ce qui restera toujours invisible."
seo_title: "Trafic ChatGPT dans GA4 : canal AI Assistant et groupe perso"
meta_description: "Comment voir les visites venues de ChatGPT, Gemini, Perplexity ou Claude dans GA4 : canal par défaut, groupe de canaux personnalisé, regex et limites."
essentiel:
  - "GA4 propose un **canal par défaut « AI Assistant »** (ChatGPT, Gemini, Deepseek, Copilot, Grok), qui **exclut les AI Overviews et le Mode IA de Google**."
  - "Les clics issus des AI Overviews et du Mode IA sont **comptés dans Organic Search** : GA4 ne permet pas de les isoler."
  - "Un **groupe de canaux personnalisé** (Admin > Affichage des données > Groupes de canaux) permet de regrouper les assistants avec votre propre liste de sources."
  - "Une part du trafic des assistants tombera toujours en **« Direct »** quand le lien ne transmet ni référent ni UTM."
---

« Combien de visiteurs m'envoie ChatGPT ? » La question revient dans presque tous mes échanges sur le GEO, et la réponse tient en une configuration de dix minutes dans Google Analytics 4. Je décris ici ce que la documentation de Google confirme, la marche à suivre, et les trous que l'outil ne comblera pas. Les pages d'aide de Google ont été consultées le 3 décembre 2026.

## GA4 a-t-il un canal pour les assistants IA ?

Oui. Le groupe de canaux par défaut contient désormais un canal **AI Assistant**. D'après l'aide de Google, il regroupe les utilisateurs qui arrivent « from sources like ChatGPT, Gemini, Deepseek, Copilot, or Grok ». Pour le trafic balisé à la main, la règle est que le medium vaut exactement `ai-assistant`.

Deux précisions importantes, également écrites dans cette page :

- le canal **exclut** les AI Overviews et le Mode IA de Google ;
- ces derniers sont classés dans **Organic Search**, sans distinction.

| Origine du clic | Canal par défaut dans GA4 |
|---|---|
| ChatGPT, Gemini (application), Copilot, Grok, Deepseek | AI Assistant |
| AI Overviews et Mode IA de Google | Organic Search |
| Lien sans référent ni UTM | Direct |
| Autre site qui vous cite | Referral |

Source : Google, Aide Analytics, « Default channel group ». Les définitions des canaux par défaut ne sont pas modifiables et peuvent évoluer. La liste exacte des sources reconnues est dans un tableur téléchargeable, que je n'ai pas ouvert : vérifiez-y votre assistant avant de supposer qu'il est couvert.

Je n'ai trouvé aucune déclaration officielle de Google sur une séparation possible des clics AI Overviews dans GA4. La documentation les fusionne explicitement avec la recherche organique. Pour approcher ce chiffre, passez par la Search Console : depuis le 1er décembre 2026, son [rapport sur les réponses IA](/search-console-clics-ia/) affiche les clics et le CTR des AI Overviews et de l'AI Mode, ce que GA4 ne sépare pas.

## Où voir ce trafic dans les rapports ?

Dans GA4 : **Acquisition > Acquisition de trafic**, avec la dimension « Groupe de canaux par défaut de la session ». Cherchez la ligne **AI Assistant**. Pour voir **quel assistant**, ajoutez la dimension secondaire « Source de la session » : vous verrez `chatgpt.com`, `gemini.google.com`, `perplexity.ai`, etc.

<figure class="alignright">
<img src="media/ga4-panneau-directions.webp" alt="Panneau indicateur à plusieurs flèches, image des différentes origines du trafic dans un rapport d'acquisition" loading="lazy">
<figcaption>Photo : Tim Green, CC BY 2.0 (Flickr).</figcaption>
</figure>

Pour comparer avec le reste, ouvrez une exploration en format libre, avec ces colonnes : sessions, utilisateurs engagés, événements clés. Ce que je regarde en premier : le taux d'engagement et le nombre d'événements clés **par session** du canal AI Assistant, plutôt que le volume brut. Il est souvent petit, et seule la qualité permet de juger s'il mérite un travail spécifique.

## Comment créer un groupe de canaux personnalisé ?

Le canal par défaut ne suffit pas si vous voulez votre propre liste, par exemple pour ajouter un assistant que Google ne reconnaît pas encore. Google documente la marche à suivre :

1. Dans **Admin**, sous **Affichage des données**, ouvrez **Groupes de canaux** (rôle Éditeur ou supérieur requis).
2. Cliquez sur **Créer un groupe de canaux** : GA4 copie le groupe par défaut.
3. Choisissez **Ajouter un canal**, nommez-le « Assistants IA », puis ajoutez une condition sur la **source** avec l'opérateur **correspond à l'expression régulière**.
4. **Réordonnez** les canaux : placez « Assistants IA » **au-dessus** de « Referral » et, selon le cas, au-dessus d'« Organic Search ». Le trafic est rattaché au premier canal dont la définition correspond.
5. **Enregistrez** le groupe, puis ouvrez-le dans Acquisition > Acquisition de trafic.

Google fournit lui-même une expression régulière d'exemple pour ce canal. Elle est très large : sa première branche (`^.*ai`) correspond à toute source qui contient « ai ». Je préfère une liste explicite, plus facile à relire :

```
chatgpt\.com|openai|perplexity|gemini\.google|copilot\.microsoft|claude\.ai
```

C'est mon expression, pas celle de Google : elle ne couvre que les domaines que je liste, et il faudra l'enrichir quand un nouvel assistant apparaîtra. Testez-la sur vos sources réelles (Rapports > Acquisition > Source) avant de l'enregistrer.

Les limites données par Google : **2 groupes personnalisés** par propriété standard, **50 canaux** par groupe, application rétroactive aux rapports, mais **pas d'export BigQuery** ni d'usage dans le rapport de chemins des événements clés. Une suppression est irréversible. Si vous voulez que ce groupe devienne celui par défaut des rapports, cliquez sur l'icône crayon en haut de la page des groupes : les données utiliseront alors la nouvelle définition à partir de ce moment.

## Que GA4 ne vous montrera jamais ?

Voici le point faible de toutes les mesures du trafic des assistants.

- **Le trafic « Direct ».** L'aide de Google liste les causes d'un trafic Direct : liens sans UTM, redirections qui retirent les UTM, raccourcisseurs, saisie directe, bloqueurs. Elle ne cite pas les assistants. C'est ma déduction, pas une affirmation de Google : si un assistant ou une application n'envoie ni référent ni UTM, la visite ressemblera à du Direct.
- **Les mentions sans clic.** Un assistant qui cite votre marque sans lien ne génère aucune session. Seules des mesures de visibilité, comme un panel de requêtes suivies, les voient.
- **Les clics AI Overviews**, déjà évoqués, noyés dans Organic Search.

J'ai cherché une déclaration d'OpenAI confirmant l'ajout systématique d'un paramètre `utm_source=chatgpt.com` aux liens de ChatGPT : sur les pages d'aide que j'ai pu lire le 3 décembre 2026, je n'en ai trouvé aucune. Je ne présente donc pas ce paramètre comme établi. Si vous le constatez dans vos données, c'est un fait de terrain à documenter, pas une garantie.

## Comment faire parler ces chiffres ?

Trois habitudes simples.

1. **Notez la date de création du groupe** et laissez 4 à 8 semaines de recul avant d'interpréter.
2. **Comparez la qualité, pas seulement le volume** : taux d'engagement, événements clés par session, pages d'atterrissage.
3. **Croisez avec la visibilité**. Si vos pages sont citées mais sans visites, regardez l'[indexation](/indexation-google/) et le [guide du SEO pour les IA](/seo-ia/). Si vos robots sont bloqués, c'est [dans robots.txt](/robots-txt-bots-ia/) qu'il faut chercher.

<section class="faq" markdown="1">

## Questions fréquentes

### Le trafic de ChatGPT apparaît-il dans « Organic Search » ?

Non, il est classé dans le canal AI Assistant quand GA4 reconnaît la source. Ce sont les clics des AI Overviews et du Mode IA de Google qui vont dans Organic Search.

### Puis-je rattacher les anciennes données à mon nouveau groupe ?

Oui pour les rapports : les groupes de canaux personnalisés s'appliquent rétroactivement. Pas pour les audiences, où une modification n'est pas rétroactive.

### Pourquoi mon trafic IA est-il si faible ?

Souvent parce qu'une partie arrive en Direct et parce que les assistants citent sans renvoyer systématiquement vers les sources. Le volume reste un indicateur parmi d'autres.

</section>

## Sources

- Google, Aide Analytics, « Default channel group », consultée le 3 décembre 2026 : [support.google.com](https://support.google.com/analytics/answer/9756891)
- Google, Aide Analytics, « Custom channel groups », consultée le 3 décembre 2026 : [support.google.com](https://support.google.com/analytics/answer/13051316)
- Google, Aide Analytics, « Understand (direct) / (none) traffic », consultée le 3 décembre 2026 : [support.google.com](https://support.google.com/analytics/answer/15258820)
