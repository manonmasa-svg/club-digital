---
title: "Quel outil de mesure d'audience conforme au RGPD choisir ?"
translationKey: "gdpr-web-analytics-tool"
date: 2026-12-16T08:00:00+01:00
lastmod: 2026-12-16T08:00:00+01:00
description: "Outil de mesure d'audience RGPD : Matomo, Plausible, Piano Analytics et Google Analytics comparés sur les prix, les cookies et la CNIL."
categories: ["Comparatifs"]
tags: ["mesure d'audience", "RGPD", "cookies", "Matomo", "Plausible", "Google Analytics"]
author: "thomas-durand"
image: "/images/blog/outil-mesure-audience-rgpd.jpg"
imageAlt: "Écran d'ordinateur portable affichant des graphiques de fréquentation d'un site web, devant des plantes floues"
imageCredit: "Photo : Luke Chesser, Unsplash (recadrée)"
faq:
  - question: "Quel est le meilleur outil de mesure d'audience conforme au RGPD ?"
    answer: "D'après les pages relevées le 15 décembre 2026, Matomo est l'outil de mesure d'audience le plus adapté à une entreprise française soucieuse du RGPD : version à installer soi-même gratuite, version Cloud à 22 € HT par mois (220 € HT par an) jusqu'à 50 000 hits par mois, données hébergées à Francfort, et l'éditeur indique qu'il peut être dispensé de consentement. Plausible fonctionne sans cookies, à partir de 9 € par mois (90 € par an) pour 10 000 pages vues, hébergé dans l'Union européenne. Piano Analytics ne publie pas ses prix. Google Analytics 4 est gratuit, mais ses pages ne revendiquent pas l'exemption de consentement de la CNIL."
  - question: "Peut-on mesurer l'audience d'un site sans bandeau de cookies ?"
    answer: "Oui, à certaines conditions. Selon la CNIL (page du 4 juillet 2025), les traceurs de mesure d'audience sont dispensés de consentement s'ils servent uniquement à mesurer l'audience du site pour le compte exclusif de l'éditeur, s'ils produisent des statistiques anonymes et s'ils ne permettent pas de suivre la navigation sur d'autres sites. La CNIL recommande aussi d'informer les utilisateurs, de limiter la durée de vie des traceurs à 13 mois et de conserver les données 25 mois au maximum."
  - question: "Google Analytics est-il légal en France ?"
    answer: "La CNIL avait publié des questions-réponses sur ses mises en demeure concernant l'utilisation de Google Analytics. Cette page renvoie désormais vers son article du 10 juillet 2023 : ce jour-là, la Commission européenne a adopté une décision d'adéquation pour les États-Unis, et selon la CNIL, les transferts vers les organismes américains inscrits au nouveau cadre peuvent depuis s'effectuer librement. La question du consentement reste distincte : un outil dont le fournisseur réutilise les données pour son propre compte n'entre pas dans l'exemption."
  - question: "Combien coûte un outil de mesure d'audience ?"
    answer: "Au 15 décembre 2026, Google Analytics 4 et la version à installer soi-même de Matomo sont gratuites. Plausible démarre à 9 € par mois ou 90 € par an pour 10 000 pages vues mensuelles. Matomo Cloud démarre à 22 € HT par mois ou 220 € HT par an pour 50 000 hits par mois. Piano Analytics ne publie pas de prix sur ses pages produit."
  - question: "Un outil « dispensé de consentement » est-il certifié par la CNIL ?"
    answer: "Non. La CNIL ne certifie pas les outils de mesure d'audience et ne cite aucun outil sur sa page consacrée à l'exemption. Elle met à disposition une grille d'auto-évaluation : un fournisseur peut seulement indiquer que, d'après son auto-évaluation, sa solution est conforme aux critères de la CNIL. C'est à l'éditeur du site de vérifier la configuration."
readingTime: true
---

> **En bref :**
> 1. Quatre outils de mesure d'audience sont comparés à partir de leurs pages relevées le 15 décembre 2026 : Matomo, Plausible, Piano Analytics et Google Analytics 4.
> 2. Matomo arrive en tête pour une entreprise française : version à installer soi-même gratuite, Cloud à 22 € HT par mois (220 € HT par an) jusqu'à 50 000 hits, hébergement à Francfort, et l'éditeur indique qu'il peut être dispensé de consentement.
> 3. Plausible fonctionne sans cookies dès 9 € par mois (90 € par an) pour 10 000 pages vues, hébergé dans l'Union européenne ; Piano Analytics ne publie pas ses prix ; Google Analytics 4 est gratuit.
> 4. Selon la CNIL (page du 4 juillet 2025), un outil de mesure d'audience peut se passer de consentement s'il produit des statistiques anonymes pour le seul compte de l'éditeur du site, sans suivi sur d'autres sites. La CNIL ne certifie aucun outil.

## Tableau comparatif des outils de mesure d'audience

| Rang | Outil | Prix d'entrée relevé | Cookies | Hébergement indiqué | Exemption de consentement | Point fort |
|---|---|---|---|---|---|---|
| 1 | Matomo | Gratuit (à installer soi-même), Cloud 22 € HT par mois ou 220 € HT par an (50 000 hits) | Configurable | Francfort (Cloud), au choix (installé) | Revendiquée par l'éditeur, selon la configuration | Gratuit en auto-hébergement, données en Europe |
| 2 | Plausible | 9 € par mois ou 90 € par an (10 000 pages vues) | Aucun selon l'éditeur | Union européenne | Revendiquée par l'éditeur | Simplicité, sans cookies |
| 3 | Piano Analytics | Non publié | Non précisé | Non précisé sur les pages produit | Non mentionnée sur les pages produit | Analyse avancée pour les grands sites |
| 4 | Google Analytics 4 | Gratuit (Analytics 360 sur devis) | Oui | Non précisé dans les pages consultées | Non revendiquée | Gratuit, écosystème Google |

Méthode : les prix et les engagements viennent des pages de tarifs et d'aide des éditeurs, consultées le 15 décembre 2026. Les mentions d'exemption de consentement sont celles des éditeurs : la CNIL ne valide ni ne certifie aucun outil. Les règles citées viennent des pages de la CNIL.

## Mesure d'audience et RGPD : ce que dit la CNIL

Un **outil de mesure d'audience** compte les visites d'un site, les pages vues, les sources de trafic et les conversions. Pour reconnaître un visiteur d'une page à l'autre, il dépose le plus souvent un traceur, comme un cookie, sur son appareil.

En principe, tout traceur demande le consentement de l'internaute. La CNIL prévoit une exception pour la mesure d'audience, détaillée dans sa page [Cookies : solutions pour les outils de mesure d'audience](https://www.cnil.fr/fr/cookies-solutions-pour-les-outils-de-mesure-daudience), datée du 4 juillet 2025 et consultée le 15 décembre 2026.

| Condition de l'exemption selon la CNIL | Détail |
|---|---|
| Finalité limitée | Mesure de l'audience du site ou de l'application uniquement, pour le compte exclusif de l'éditeur |
| Données anonymes | Production de statistiques anonymes uniquement |
| Pas de recoupement | Pas de croisement avec d'autres traitements, pas de transmission de données non anonymes à des tiers |
| Pas de suivi global | Pas de suivi de la navigation sur plusieurs sites |

La CNIL recommande en plus d'informer les utilisateurs, par exemple dans la politique de confidentialité, de limiter la durée de vie des traceurs à treize mois sans prolongation automatique, et de conserver les données vingt-cinq mois au maximum.

### La CNIL ne certifie aucun outil

La page de la CNIL ne cite aucun outil par son nom. Elle précise que certaines offres sortent de l'exemption, notamment quand le fournisseur réutilise les données pour son propre compte, et que certains outils peuvent être configurés pour désactiver cette réutilisation.

La CNIL propose une grille d'auto-évaluation. Un fournisseur peut écrire que, d'après son auto-évaluation, sa solution est conforme aux critères de la CNIL, mais il ne peut pas se dire « certifié » ou « validé » par elle. La vérification de la configuration revient à l'éditeur du site.

### Le cas des transferts hors de l'Union européenne

La même page demande d'être attentif aux transferts de données hors de l'Union européenne réalisés par le fournisseur. La CNIL avait publié des questions-réponses sur ses mises en demeure concernant l'utilisation de Google Analytics. Cette page renvoie désormais vers son article du 10 juillet 2023 : ce jour-là, la Commission européenne a adopté une décision d'adéquation pour les États-Unis.

Selon la CNIL, les transferts vers les organismes américains inscrits sur la liste de ce nouveau cadre peuvent depuis s'effectuer librement, sans clauses contractuelles types. La question des transferts est donc distincte de celle du consentement.

## 1. Matomo : la solution européenne la plus complète

Matomo est un outil de mesure d'audience disponible en deux versions : à installer sur ses propres serveurs, ou hébergé par l'éditeur (Matomo Cloud). Au 15 décembre 2026, sa [page de tarifs](https://fr.matomo.org/pricing/) affiche les prix suivants.

| Version Matomo | Prix relevé | Contenu relevé |
|---|---|---|
| À installer soi-même (Community) | Gratuit | Utilisateurs et hits illimités, fonctions de base, extensions communautaires |
| Cloud Business, 50 000 hits par mois | 22 € HT par mois ou 220 € HT par an | 30 sites, 30 membres d'équipe, données brutes conservées 24 mois, rapports conservés sans limite |
| Cloud au-delà | Prix croissant par palier, jusqu'à 10 millions de hits | Hits supplémentaires à 2,2 € HT par tranche de 5 000 |
| Cloud Enterprise | Sur devis | Volumes et options sur mesure |

Matomo appelle « hit » toute action mesurée : une page vue, un événement, un téléchargement, un lien sortant ou une recherche interne. La page indique que les données de la version Cloud sont stockées à Francfort, en Allemagne, et propose un essai gratuit de 21 jours.

La version française de la page affiche le message « Matomo est recommandé par la CNIL et dispensé de consentement au traçage ». Il s'agit d'une affirmation de l'éditeur : la page de la CNIL consultée ne cite aucun outil. L'exemption dépend de la configuration choisie par le site.

Le point fort de Matomo est la maîtrise des données : la version gratuite s'installe sur son propre serveur, et la version Cloud reste hébergée en Europe. La limite tient à la complexité de l'outil, plus riche que nécessaire pour un petit site.

## 2. Plausible : l'outil simple et sans cookies

Plausible est un outil de mesure d'audience léger, qui affiche ses prix en euros. Au 15 décembre 2026, sa page de tarifs propose un essai gratuit de 30 jours sans carte bancaire et deux mois offerts en facturation annuelle.

| Offre Plausible (10 000 pages vues par mois) | Mensuel | Annuel | Contenu relevé |
|---|---|---|---|
| Starter | 9 € par mois | 90 € par an | 1 site, conservation des données sans limite, rapports par e-mail, import Google Analytics |
| Growth | 14 € par mois | 140 € par an | Jusqu'à 3 sites et 3 membres d'équipe |
| Business | 19 € par mois | 190 € par an | Jusqu'à 10 sites et 10 membres, API, entonnoirs |
| Enterprise | Sur devis | Sur devis | Plus de 10 sites, authentification unique |

L'éditeur indique que l'outil n'utilise aucun cookie, ne collecte pas de données personnelles et ne suit pas les visiteurs individuellement. Il affirme aussi que les données sont traitées sur des serveurs d'entreprises européennes et ne quittent pas l'Union européenne.

Le point fort de Plausible est sa simplicité : un tableau de bord sur une seule page, sans bandeau de consentement selon l'éditeur. La limite tient au prix, qui augmente avec le trafic, et à des analyses moins poussées que Matomo.

## 3. Piano Analytics : l'outil des grands sites

Piano Analytics, anciennement AT Internet, est une solution d'analyse destinée aux grands sites. Au 15 décembre 2026, ses pages produit ne publient aucun prix et invitent à demander une démonstration.

Les pages consultées indiquent une conformité au RGPD, avec des audits tiers, et précisent que les données sont stockées dans Snowflake, sans indiquer de région d'hébergement. Elles ne mentionnent pas l'exemption de consentement de la CNIL.

Le point fort de Piano Analytics est l'analyse avancée pour les sites à fort trafic. La limite, pour une PME, tient à l'absence de prix public et d'information sur l'hébergement dans les pages consultées.

## 4. Google Analytics 4 : gratuit, mais avec consentement à prévoir

Google Analytics 4 est l'outil gratuit de Google. Sa page de présentation parle d'outils « sans frais », et la version Analytics 360 est vendue sur demande auprès de l'équipe commerciale.

Selon l'aide de Google consultée le 15 décembre 2026, les données des utilisateurs peuvent être conservées 2 ou 14 mois dans la version gratuite, et Google Analytics n'enregistre ni ne stocke aucune adresse IP lors de la collecte. Les pages consultées n'indiquent pas de région d'hébergement et ne revendiquent pas l'exemption de consentement de la CNIL.

Le point fort de Google Analytics 4 est sa gratuité et son intégration aux outils publicitaires de Google. La limite tient au consentement : sans revendication d'exemption par l'éditeur, un bandeau de consentement est à prévoir, et les visiteurs qui refusent ne sont pas mesurés.

## Analyse comparative : quel outil de mesure d'audience selon le site

| Situation | Outil conseillé | Pourquoi |
|---|---|---|
| Entreprise qui veut garder ses données chez elle | Matomo à installer soi-même | Gratuit, hébergé sur son propre serveur |
| PME sans équipe technique | Matomo Cloud | 22 € HT par mois, hébergé à Francfort |
| Petit site ou blog qui veut un outil simple | Plausible Starter | 9 € par mois, sans cookies selon l'éditeur |
| Grand site média ou e-commerce | Piano Analytics | Analyses avancées, prix sur demande |
| Site qui fait de la publicité Google Ads | Google Analytics 4 | Gratuit, lié aux outils publicitaires, consentement à prévoir |

Le premier critère est le consentement. Un outil configuré dans le cadre de l'exemption mesure tous les visiteurs, alors qu'un outil soumis au consentement ne mesure que ceux qui acceptent.

Le deuxième critère est l'hébergement. Le choix d'un hébergeur pour le site lui-même est traité dans [Quel est le meilleur hébergeur web pour une entreprise ?]({{< relref "meilleur-hebergeur-web.md" >}}), et la même logique s'applique aux données d'audience.

Le troisième critère est l'usage marketing. Les données d'audience servent à mesurer l'effet des campagnes, notamment des newsletters comparées dans [Quel est le meilleur outil d'emailing pour une PME ?]({{< relref "meilleur-outil-emailing-pme.md" >}}). Pour les actions de démarchage, les règles propres aux e-mails sont détaillées dans le guide [Comment prospecter par e-mail en B2B en respectant le RGPD ?]({{< relref "prospection-email-b2b.md" >}}).

## Comment choisir son outil de mesure d'audience en 5 étapes

1. **Lister les indicateurs utiles** : visites, pages vues, sources de trafic, conversions.
2. **Décider si le site peut se passer de bandeau** en restant dans le cadre de l'exemption de la CNIL.
3. **Vérifier l'hébergement des données** et les éventuels transferts hors de l'Union européenne.
4. **Estimer le trafic mensuel**, car les offres payantes sont facturées par palier de pages vues ou de hits.
5. **Mettre à jour la politique de confidentialité** pour informer les visiteurs, comme le recommande la CNIL.

Ces outils sont des logiciels en ligne facturés par abonnement, à l'exception des versions à installer soi-même : le modèle est expliqué dans le guide [Qu'est-ce qu'un logiciel SaaS ?]({{< relref "logiciel-saas-definition.md" >}}).

### Les erreurs à éviter

- **Croire qu'un outil est « validé par la CNIL »** : la CNIL ne certifie aucun outil, la configuration reste à vérifier.
- **Activer des fonctions publicitaires ou de suivi entre sites** sur un outil censé être exempté.
- **Oublier l'information des visiteurs** dans la politique de confidentialité.
- **Conserver les données sans limite** alors que la CNIL recommande 25 mois au maximum pour rester dans l'exemption.

## Questions fréquentes

<details>
<summary>Quel est le meilleur outil de mesure d'audience conforme au RGPD ?</summary>

D'après les pages relevées le 15 décembre 2026, Matomo est l'outil de mesure d'audience le plus adapté à une entreprise française soucieuse du RGPD : version à installer soi-même gratuite, version Cloud à 22 € HT par mois (220 € HT par an) jusqu'à 50 000 hits par mois, données hébergées à Francfort, et l'éditeur indique qu'il peut être dispensé de consentement. Plausible fonctionne sans cookies, à partir de 9 € par mois (90 € par an) pour 10 000 pages vues, hébergé dans l'Union européenne. Piano Analytics ne publie pas ses prix. Google Analytics 4 est gratuit, mais ses pages ne revendiquent pas l'exemption de consentement de la CNIL.

</details>

<details>
<summary>Peut-on mesurer l'audience d'un site sans bandeau de cookies ?</summary>

Oui, à certaines conditions. Selon la CNIL (page du 4 juillet 2025), les traceurs de mesure d'audience sont dispensés de consentement s'ils servent uniquement à mesurer l'audience du site pour le compte exclusif de l'éditeur, s'ils produisent des statistiques anonymes et s'ils ne permettent pas de suivre la navigation sur d'autres sites. La CNIL recommande aussi d'informer les utilisateurs, de limiter la durée de vie des traceurs à 13 mois et de conserver les données 25 mois au maximum.

</details>

<details>
<summary>Google Analytics est-il légal en France ?</summary>

La CNIL avait publié des questions-réponses sur ses mises en demeure concernant l'utilisation de Google Analytics. Cette page renvoie désormais vers son article du 10 juillet 2023 : ce jour-là, la Commission européenne a adopté une décision d'adéquation pour les États-Unis, et selon la CNIL, les transferts vers les organismes américains inscrits au nouveau cadre peuvent depuis s'effectuer librement. La question du consentement reste distincte : un outil dont le fournisseur réutilise les données pour son propre compte n'entre pas dans l'exemption.

</details>

<details>
<summary>Combien coûte un outil de mesure d'audience ?</summary>

Au 15 décembre 2026, Google Analytics 4 et la version à installer soi-même de Matomo sont gratuites. Plausible démarre à 9 € par mois ou 90 € par an pour 10 000 pages vues mensuelles. Matomo Cloud démarre à 22 € HT par mois ou 220 € HT par an pour 50 000 hits par mois. Piano Analytics ne publie pas de prix sur ses pages produit.

</details>

<details>
<summary>Un outil « dispensé de consentement » est-il certifié par la CNIL ?</summary>

Non. La CNIL ne certifie pas les outils de mesure d'audience et ne cite aucun outil sur sa page consacrée à l'exemption. Elle met à disposition une grille d'auto-évaluation : un fournisseur peut seulement indiquer que, d'après son auto-évaluation, sa solution est conforme aux critères de la CNIL. C'est à l'éditeur du site de vérifier la configuration.

</details>
