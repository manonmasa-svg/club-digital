---
title: "Comment utiliser ChatGPT au travail en respectant le RGPD ?"
translationKey: "chatgpt-at-work-gdpr"
date: 2026-12-01T08:00:00+01:00
lastmod: 2026-12-28T14:10:00+01:00
description: "ChatGPT en entreprise et RGPD : données à ne pas saisir, réglages, offres Business, charte interne et recommandations de la CNIL."
categories: ["IA et Automatisation"]
tags: ["ChatGPT", "RGPD", "IA générative", "CNIL", "données personnelles"]
author: "thomas-durand"
image: "/images/blog/chatgpt-entreprise-rgpd.jpg"
imageAlt: "Smartphone affichant l'écran d'accueil de ChatGPT, posé devant un ordinateur portable sur un support"
imageCredit: "Photo : Tim Witzdam, Unsplash (recadrée)"
faq:
  - question: "Comment utiliser ChatGPT au travail en respectant le RGPD ?"
    answer: "Il faut d'abord ne saisir aucune donnée personnelle ni information confidentielle dans un compte ChatGPT grand public. Ensuite, l'entreprise choisit une offre adaptée : selon OpenAI (pages consultées le 30 novembre 2026), les données de ChatGPT Business, Enterprise, Edu et de l'API ne servent pas à entraîner les modèles par défaut, alors que le partage est activé par défaut sur les comptes personnels Free, Plus et Pro. La CNIL recommande enfin une charte interne listant les usages autorisés et interdits, la formation des utilisateurs, l'association du DPO et, le cas échéant, une analyse d'impact."
  - question: "Peut-on mettre des données personnelles dans ChatGPT ?"
    answer: "Sur un service grand public, la CNIL recommande de ne jamais partager d'informations confidentielles, comme des données personnelles ou des secrets d'affaires. Avec une offre professionnelle encadrée par un contrat, l'usage de données personnelles reste soumis au RGPD : il faut une finalité précise, une base légale, la minimisation des données et un contrat avec le fournisseur. La règle la plus sûre reste d'anonymiser ou de retirer les noms et identifiants avant de saisir un texte."
  - question: "Comment empêcher ChatGPT d'utiliser ses conversations pour entraîner ses modèles ?"
    answer: "Sur un compte personnel, le réglage « Improve the model for everyone » (intitulé de la page d'aide d'OpenAI) se désactive dans les paramètres, rubrique des contrôles des données. Les discussions temporaires ne servent pas à l'entraînement et peuvent être conservées jusqu'à 30 jours pour des raisons de sécurité. Selon OpenAI, les données des offres ChatGPT Business, Enterprise et Edu sont exclues de l'entraînement par défaut."
  - question: "ChatGPT est-il conforme au RGPD ?"
    answer: "La conformité ne dépend pas seulement de l'outil, mais de l'usage qu'en fait l'entreprise. OpenAI indique que, pour les utilisateurs de l'Espace économique européen, le responsable de traitement des services grand public est OpenAI Ireland Limited, sous le contrôle de l'autorité irlandaise de protection des données, et que des données sont traitées hors de l'Europe, notamment aux États-Unis. L'entreprise utilisatrice reste responsable de ce que ses salariés saisissent et doit encadrer cet usage."
  - question: "Une entreprise doit-elle former ses salariés à l'IA ?"
    answer: "Elle doit au moins prendre des mesures en ce sens. L'article 4 du règlement européen sur l'IA (AI Act) s'applique depuis le 2 février 2025 : les fournisseurs et les déployeurs de systèmes d'IA, ce qui inclut une entreprise qui fait utiliser un outil d'IA à son personnel, doivent prendre des mesures pour favoriser la maîtrise de l'IA par leur personnel. Depuis sa modification en juillet 2026, le texte précise qu'il n'oblige pas à garantir un niveau précis pour chaque personne. La CNIL recommande aussi de former et de sensibiliser les utilisateurs avant de leur ouvrir l'accès."
readingTime: true
---

> **En bref :**
> 1. Selon la CNIL, aucune donnée personnelle ni information confidentielle ne doit être saisie dans un service d'IA générative grand public, et les comptes créés avec des adresses personnelles sont à éviter.
> 2. Selon OpenAI (pages consultées le 30 novembre 2026), les conversations des comptes Free, Plus et Pro peuvent servir à entraîner les modèles par défaut, alors que les données de ChatGPT Business, Enterprise, Edu et de l'API en sont exclues par défaut.
> 3. Pour les utilisateurs européens des services grand public, le responsable de traitement est OpenAI Ireland Limited, et des données sont traitées hors de l'Europe, notamment aux États-Unis.
> 4. La CNIL recommande une charte interne, la formation des utilisateurs, l'association du DPO et une analyse d'impact si nécessaire. Depuis le 2 février 2025, l'AI Act impose aussi des mesures en faveur de la maîtrise de l'IA par le personnel.

## Pourquoi utiliser ChatGPT au travail pose une question de RGPD

Utiliser **ChatGPT en entreprise** revient à envoyer du texte, des fichiers ou des images à un service en ligne opéré par OpenAI. Dès que ce contenu contient le nom d'un client, l'e-mail d'un candidat ou les chiffres d'un salarié, il s'agit d'un traitement de **données personnelles** au sens du **RGPD**, et l'entreprise en porte la responsabilité.

Le risque ne vient pas seulement de l'outil. Il vient surtout de ce que les salariés y copient : un contrat à résumer, un tableau de paie à reformater, une réclamation client à traiter. Sans règle claire, ces informations quittent l'entreprise sans que personne ne l'ait décidé.

ChatGPT est un logiciel SaaS : il fonctionne sur les serveurs de l'éditeur, pas sur ceux de l'entreprise. Les points de vigilance propres à ce modèle sont présentés dans l'article [qu'est-ce qu'un logiciel SaaS]({{< relref "logiciel-saas-definition.md" >}}).

### Ce que dit la CNIL sur l'IA générative

La CNIL a publié le 18 juillet 2024 des [questions-réponses sur l'utilisation d'un système d'IA générative](https://www.cnil.fr/fr/les-questions-reponses-de-la-cnil-sur-lutilisation-dun-systeme-dia-generative), résumées dans un article intitulé [« Comment déployer une IA générative ? »](https://www.cnil.fr/fr/comment-deployer-une-ia-generative-la-cnil-apporte-de-premieres-precisions). Ces pages servent de référence pour les organisations qui veulent encadrer leurs usages.

Leur principe de départ : partir d'un besoin concret et mesurer les risques. Un assistant qui aide à rédiger un texte présente moins de risques qu'un outil qui aide à prendre des décisions sur des clients ou des candidats.

## Quelles données ne jamais saisir dans ChatGPT

Pour un service d'IA générative grand public, la CNIL recommande de ne jamais partager d'informations confidentielles, qu'il s'agisse de **données personnelles** ou de secrets d'affaires. Elle conseille aussi d'éviter les comptes créés avec des adresses personnelles.

Concrètement, une charte interne peut interdire la saisie des éléments suivants :

- **Données d'identification** : noms, adresses, numéros de téléphone, e-mails de clients, de prospects ou de salariés.
- **Données RH** : bulletins de paie, évaluations, arrêts maladie, candidatures et CV.
- **Données sensibles au sens du RGPD** : santé, opinions politiques, convictions religieuses, appartenance syndicale.
- **Secrets d'affaires** : contrats, offres commerciales, chiffres financiers non publiés, code source propriétaire.
- **Accès et sécurité** : mots de passe, clés d'API, configurations de serveurs.

La règle la plus simple consiste à anonymiser avant de saisir : remplacer les noms par des rôles (« le client », « le salarié A ») et retirer les identifiants. Le texte obtenu reste exploitable pour une reformulation ou un résumé.

### Les comptes et mots de passe, un risque à part

Un compte ChatGPT contient l'historique de toutes les conversations. Un mot de passe réutilisé ou volé par hameçonnage donne donc accès à tout ce qui y a été saisi. Les réflexes à adopter sont détaillés dans le guide pour [reconnaître et éviter le phishing en entreprise]({{< relref "reconnaitre-eviter-phishing-entreprise.md" >}}), et un [gestionnaire de mots de passe en entreprise]({{< relref "meilleur-gestionnaire-mots-de-passe.md" >}}) aide à attribuer un mot de passe unique à chaque outil.

## Comptes personnels ou offres professionnelles : ce qui change pour les données

OpenAI distingue les espaces personnels (Free, Plus, Pro) des offres destinées aux organisations (Business, Enterprise, Edu) et de l'API. Les informations ci-dessous viennent des pages d'OpenAI consultées le 30 novembre 2026 : sa [page d'aide sur les contrôles des données](https://help.openai.com/en/articles/8983130-how-does-chatgpt-use-my-data), sa [page sur les données des entreprises](https://openai.com/business-data/) et sa [politique de confidentialité pour l'Europe](https://openai.com/policies/eu-privacy-policy/) (mise à jour le 24 août 2026).

| Point vérifié | Comptes personnels (Free, Plus, Pro) | ChatGPT Business | ChatGPT Enterprise et Edu |
|---|---|---|---|
| Utilisation des conversations pour l'entraînement | Activée par défaut, désactivable | Exclue par défaut | Exclue par défaut |
| Avenant sur le traitement des données (DPA) | Non mentionné | OpenAI indique accompagner la signature d'un DPA, sans préciser les offres concernées | Idem |
| Stockage des données en Europe | Non proposé | Non listé parmi les offres éligibles | Proposé aux clients éligibles |
| Chiffrement indiqué par OpenAI | Non détaillé sur la page d'aide | AES-256 au repos, TLS 1.2 ou plus en transit | AES-256 au repos, TLS 1.2 ou plus en transit |
| Visibilité des conversations | Utilisateur seul | Chaque membre a son historique, les autres membres ne le voient pas automatiquement | Non détaillé dans les pages consultées |

OpenAI cite aussi pour ses offres professionnelles les certifications SOC 2 Type 2 et ISO/IEC 27001, 27017, 27018 et 27701. Ces informations évoluent : les pages de l'éditeur font foi au moment de la souscription.

### Désactiver l'entraînement sur un compte personnel

Sur un compte Free, Plus ou Pro, la page d'aide d'OpenAI indique que le partage des données est activé par défaut. Il se désactive dans les paramètres, rubrique des contrôles des données, avec le réglage nommé « Improve the model for everyone » sur cette page d'aide.

Deux précisions comptent. D'abord, désactiver ce réglage ne supprime pas les conversations déjà enregistrées. Ensuite, un avis donné avec le pouce vers le haut ou vers le bas peut entraîner l'utilisation de toute la conversation concernée pour l'entraînement.

Les discussions temporaires ne servent pas à améliorer les modèles. Elles peuvent être conservées jusqu'à 30 jours pour des raisons de sécurité, puis sont supprimées.

### Où sont traitées les données des utilisateurs européens

La politique de confidentialité européenne d'OpenAI désigne OpenAI Ireland Limited, à Dublin, comme responsable de traitement pour les utilisateurs de l'Espace économique européen et de la Suisse. L'autorité de contrôle chef de file est la Commission irlandaise de protection des données.

La même page précise que des données sont traitées sur des serveurs situés hors de l'Espace économique européen, notamment aux États-Unis, avec comme garanties des décisions d'adéquation de la Commission européenne ou des clauses contractuelles types. La CNIL rappelle que l'entreprise utilisatrice doit encadrer ces transferts lorsque les données peuvent sortir de l'Union européenne.

## Rédiger une charte interne d'utilisation de l'IA générative

La CNIL recommande d'encadrer l'utilisation de l'**IA générative** par des politiques ou chartes internes qui listent clairement les usages autorisés et les usages interdits. C'est la mesure la plus efficace pour une PME, car elle s'adresse directement aux personnes qui saisissent les données.

| Rubrique de la charte | Contenu à prévoir |
|---|---|
| Outils autorisés | Liste des services et des offres validés (par exemple un espace ChatGPT Business de l'entreprise), interdiction des comptes personnels pour un usage professionnel |
| Usages autorisés | Reformulation, traduction, synthèse de documents publics, aide à la rédaction, brouillons de code non sensible |
| Usages interdits | Décisions sur des personnes (recrutement, notation, sanction), saisie de données personnelles ou confidentielles |
| Vérification | Relecture humaine obligatoire, contrôle des faits et des sources, pas de copie telle quelle |
| Transparence | Mention de l'usage de l'IA quand un contenu est publié ou envoyé à un client, si l'entreprise le décide |
| Contact | Personne à prévenir en cas d'erreur ou de saisie accidentelle (DPO, référent informatique) |

La CNIL suggère aussi de préparer des modèles de requêtes (« prompts types ») pour les usages courants. Ils évitent que chacun improvise et y glisse des informations inutiles.

### Vérifier systématiquement les réponses

La CNIL demande de vérifier l'exactitude des réponses, les risques de plagiat et les biais, et de ne jamais reproduire telles quelles les productions de l'IA. Elle met aussi en garde contre le biais d'automatisation, c'est-à-dire la tendance à faire confiance à la machine sans contrôler.

## Les obligations RGPD et AI Act à vérifier avant le déploiement

Le **RGPD** s'applique dès que des données personnelles passent par l'outil. Plusieurs principes du règlement sont directement concernés.

- **Minimisation (article 5)** : ne traiter que les données nécessaires à la finalité. Pour un assistant de rédaction, cela signifie souvent aucune donnée personnelle.
- **Contrat avec le fournisseur (article 28)** : lorsque le fournisseur agit comme sous-traitant, un contrat doit encadrer le traitement. La CNIL mentionne ce contrat de sous-traitance pour les déploiements dans le cloud.
- **Analyse d'impact (article 35)** : la CNIL recommande, le cas échéant, de réaliser une analyse d'impact relative à la protection des données (AIPD), notamment pour les usages à risque.
- **Transferts hors de l'Union européenne (chapitre V)** : ils doivent reposer sur une garantie prévue par le règlement.

### Associer le DPO et le responsable de la sécurité

La CNIL recommande d'associer le délégué à la protection des données (DPO), en lien avec le responsable de la sécurité des systèmes d'information. Elle conseille aussi de prévoir un point de contact pour signaler les problèmes et des contrôles réguliers. Les mesures de sécurité de base restent valables, comme le rappellent les [bonnes pratiques de cybersécurité pour une PME]({{< relref "cybersecurite-bonnes-pratiques-pme.md" >}}).

### Former les salariés : ce que demande l'AI Act

Le règlement européen sur l'intelligence artificielle (AI Act, règlement 2024/1689) est entré en vigueur le 1er août 2024. Son article 4 s'applique depuis le 2 février 2025 et a été modifié en juillet 2026. Dans la [version en vigueur](https://ai-act-service-desk.ec.europa.eu/fr/ai-act/article-4), consultée le 28 décembre 2026, les fournisseurs et les déployeurs de systèmes d'IA prennent des mesures pour favoriser le développement de la maîtrise de l'IA par leur personnel. Ils ne sont pas tenus de garantir un niveau précis pour chaque personne.

Une entreprise qui met ChatGPT à disposition de ses équipes doit donc prendre des mesures en ce sens. La plus directe consiste à les former à son fonctionnement et à ses limites. La CNIL va dans le même sens et évoque par exemple des formations obligatoires avant l'ouverture de l'accès.

## La méthode en 7 étapes pour déployer ChatGPT dans une PME

1. **Lister les besoins réels** : rédaction, traduction, synthèse, support. Écarter d'emblée les usages qui touchent à des décisions sur des personnes.
2. **Choisir l'offre** en fonction des données traitées : un espace professionnel dont les données sont exclues de l'entraînement par défaut, plutôt que des comptes personnels.
3. **Lire et signer les documents contractuels** du fournisseur, dont l'avenant sur le traitement des données, et vérifier où sont stockées les données.
4. **Rédiger la charte interne** avec les usages autorisés, les usages interdits et les données à ne jamais saisir.
5. **Former les utilisateurs** avant de leur ouvrir l'accès, conformément à l'article 4 de l'AI Act.
6. **Associer le DPO** et réaliser une analyse d'impact si l'usage le justifie.
7. **Contrôler régulièrement** les usages et mettre à jour la charte quand l'outil ou ses conditions changent.

Une fois ce cadre posé, ChatGPT peut s'intégrer à d'autres outils pour [automatiser les tâches répétitives]({{< relref "automatiser-taches-repetitives.md" >}}). Les mêmes règles s'appliquent alors aux données qui transitent par ces automatisations, comme le montre le comparatif [Zapier, Make ou n8n]({{< relref "zapier-make-ou-n8n.md" >}}).

## Questions fréquentes

<details>
<summary>Comment utiliser ChatGPT au travail en respectant le RGPD ?</summary>

Il faut d'abord ne saisir aucune donnée personnelle ni information confidentielle dans un compte ChatGPT grand public. Ensuite, l'entreprise choisit une offre adaptée : selon OpenAI (pages consultées le 30 novembre 2026), les données de ChatGPT Business, Enterprise, Edu et de l'API ne servent pas à entraîner les modèles par défaut, alors que le partage est activé par défaut sur les comptes personnels Free, Plus et Pro. La CNIL recommande enfin une charte interne listant les usages autorisés et interdits, la formation des utilisateurs, l'association du DPO et, le cas échéant, une analyse d'impact.

</details>

<details>
<summary>Peut-on mettre des données personnelles dans ChatGPT ?</summary>

Sur un service grand public, la CNIL recommande de ne jamais partager d'informations confidentielles, comme des données personnelles ou des secrets d'affaires. Avec une offre professionnelle encadrée par un contrat, l'usage de données personnelles reste soumis au RGPD : il faut une finalité précise, une base légale, la minimisation des données et un contrat avec le fournisseur. La règle la plus sûre reste d'anonymiser ou de retirer les noms et identifiants avant de saisir un texte.

</details>

<details>
<summary>Comment empêcher ChatGPT d'utiliser ses conversations pour entraîner ses modèles ?</summary>

Sur un compte personnel, le réglage « Improve the model for everyone » (intitulé de la page d'aide d'OpenAI) se désactive dans les paramètres, rubrique des contrôles des données. Les discussions temporaires ne servent pas à l'entraînement et peuvent être conservées jusqu'à 30 jours pour des raisons de sécurité. Selon OpenAI, les données des offres ChatGPT Business, Enterprise et Edu sont exclues de l'entraînement par défaut.

</details>

<details>
<summary>ChatGPT est-il conforme au RGPD ?</summary>

La conformité ne dépend pas seulement de l'outil, mais de l'usage qu'en fait l'entreprise. OpenAI indique que, pour les utilisateurs de l'Espace économique européen, le responsable de traitement des services grand public est OpenAI Ireland Limited, sous le contrôle de l'autorité irlandaise de protection des données, et que des données sont traitées hors de l'Europe, notamment aux États-Unis. L'entreprise utilisatrice reste responsable de ce que ses salariés saisissent et doit encadrer cet usage.

</details>

<details>
<summary>Une entreprise doit-elle former ses salariés à l'IA ?</summary>

Elle doit au moins prendre des mesures en ce sens. L'article 4 du règlement européen sur l'IA (AI Act) s'applique depuis le 2 février 2025 : les fournisseurs et les déployeurs de systèmes d'IA, ce qui inclut une entreprise qui fait utiliser un outil d'IA à son personnel, doivent prendre des mesures pour favoriser la maîtrise de l'IA par leur personnel. Depuis sa modification en juillet 2026, le texte précise qu'il n'oblige pas à garantir un niveau précis pour chaque personne. La CNIL recommande aussi de former et de sensibiliser les utilisateurs avant de leur ouvrir l'accès.

</details>
