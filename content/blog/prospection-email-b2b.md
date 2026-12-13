---
title: "Comment prospecter par e-mail en B2B en respectant le RGPD ?"
translationKey: "b2b-cold-email-gdpr"
date: 2026-12-14T08:00:00+01:00
lastmod: 2026-12-14T08:00:00+01:00
description: "Prospection par e-mail B2B et RGPD : règles de la CNIL, fichier de prospects, mentions obligatoires, réglages d'envoi et méthode."
categories: ["CRM et Marketing"]
tags: ["prospection par e-mail", "B2B", "RGPD", "CNIL", "cold email", "délivrabilité"]
author: "thomas-durand"
image: "/images/blog/prospection-email-b2b.jpg"
imageAlt: "Ordinateur portable ouvert sur un bureau en bois, à côté d'un smartphone, d'une tasse de café et de lunettes"
imageCredit: "Photo : Salah Ait Mokhtar, Unsplash (recadrée)"
faq:
  - question: "Comment prospecter par e-mail en B2B en respectant le RGPD ?"
    answer: "Selon la CNIL, la prospection par e-mail auprès de professionnels est possible sans consentement préalable si l'objet du message est en rapport avec la profession de la personne, si elle est informée de l'utilisation de ses données et si elle peut s'opposer simplement et gratuitement. Chaque message doit indiquer l'identité de l'expéditeur et un moyen simple de refuser les suivants. Les données d'un prospect peuvent être conservées trois ans à compter de leur collecte ou du dernier contact venant de lui."
  - question: "Faut-il le consentement pour envoyer un e-mail de prospection à un professionnel ?"
    answer: "En principe non. La CNIL indique que la prospection entre professionnels peut reposer sur l'intérêt légitime lorsque l'objet de la sollicitation est en rapport avec la profession de la personne démarchée. Elle doit être informée et pouvoir s'opposer. Pour un particulier, le consentement préalable est la règle, sauf s'il est déjà client et que l'offre porte sur des produits ou services similaires."
  - question: "Combien de temps peut-on garder les données d'un prospect ?"
    answer: "La CNIL recommande trois ans au maximum à compter de la collecte ou du dernier contact venant du prospect, par exemple un clic sur un lien dans un e-mail. À la fin de ce délai, l'entreprise peut lui demander s'il souhaite continuer à recevoir des sollicitations. Les informations qui servent à respecter une opposition doivent être conservées au moins trois ans."
  - question: "Peut-on écrire à une adresse générique comme contact@ ou info@ ?"
    answer: "Oui. La CNIL précise que les adresses professionnelles génériques, du type info@, contact@ ou commande@ suivies du nom de la société, ne sont pas soumises aux principes d'information et d'opposition, car elles concernent des personnes morales."
  - question: "Comment éviter que les e-mails de prospection arrivent en spam ?"
    answer: "Les consignes de Google pour les expéditeurs demandent de configurer l'authentification SPF ou DKIM, d'utiliser une connexion TLS et de garder un taux de spam inférieur à 0,10 %, sans jamais atteindre 0,30 %. Au-delà de 5 000 messages par jour vers des comptes Gmail, il faut SPF, DKIM et DMARC, ainsi qu'un désabonnement en un clic pour les messages marketing."
readingTime: true
---

> **En bref :**
> 1. Selon la CNIL (page du 10 juin 2026), la **prospection par e-mail en B2B** est possible sans consentement préalable si le message est en rapport avec la profession du destinataire, s'il est informé et s'il peut s'opposer simplement et gratuitement.
> 2. Quand les données viennent d'un tiers ou d'Internet, la personne doit être informée au premier contact et au plus tard sous un mois, avec la source des données. Un prospect peut être conservé trois ans à compter de la collecte ou de son dernier contact.
> 3. Chaque message doit permettre d'identifier l'expéditeur et de refuser les suivants. Les adresses génériques comme contact@ ou info@ ne sont pas concernées par ces règles.
> 4. Côté technique, Google demande SPF ou DKIM à tous les expéditeurs, un taux de spam sous 0,10 %, et SPF, DKIM et DMARC au-delà de 5 000 messages par jour vers Gmail.

## Prospection par e-mail en B2B : ce que le RGPD autorise

La **prospection par e-mail en B2B** consiste à écrire à un professionnel qui n'est pas encore client pour lui proposer un produit ou un service. Elle utilise presque toujours des données personnelles : une adresse du type prenom.nom@societe.fr désigne une personne, et le RGPD s'applique.

Contrairement à une idée répandue, cette pratique n'est pas interdite. La CNIL distingue deux régimes selon le destinataire, dans sa page sur la [prospection commerciale par courrier électronique](https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique-sms-mms-et-automate-dappel), datée du 10 juin 2026 et consultée le 13 décembre 2026.

| Destinataire | Règle selon la CNIL |
|---|---|
| Professionnel (B2B) | Pas de consentement préalable, si la personne est informée et peut s'opposer, et si l'objet est en rapport avec sa profession |
| Particulier (B2C) | Consentement préalable, libre, spécifique, éclairé et univoque, sans case pré-cochée |
| Particulier déjà client | Pas de nouveau consentement pour des produits ou services similaires de la même entreprise, avec information et droit d'opposition |
| Adresse générique (info@, contact@, commande@) | Non soumise à ces principes |

### Le lien avec la profession, condition centrale

La prospection entre professionnels peut reposer sur l'intérêt légitime de l'entreprise, à condition que l'objet de la sollicitation soit en rapport avec la profession de la personne démarchée.

Proposer un logiciel de paie à une responsable des ressources humaines remplit cette condition. Proposer un voyage ou un placement personnel à la même adresse professionnelle ne la remplit pas : le message vise alors la personne privée, et le consentement redevient nécessaire.

### Un cadre français, à vérifier pour les autres pays

Ces règles sont celles appliquées en France. Le régime de la prospection par e-mail entre professionnels varie d'un pays européen à l'autre : une campagne internationale demande une vérification pays par pays.

## Constituer un fichier de prospects conforme

La conformité se joue d'abord dans le fichier. Trois sources reviennent le plus souvent, avec des précautions différentes.

| Source du fichier | Point de vigilance |
|---|---|
| Contacts collectés directement (salon, formulaire, carte de visite) | Informer la personne au moment de la collecte |
| Données trouvées en ligne (sites, annuaires, réseaux sociaux) | Vérifier les conditions d'utilisation du site, informer au premier contact, indiquer la source |
| Fichier acheté ou loué | Vérifier l'origine des données et les droits accordés, informer les personnes sous un mois |

### Les données trouvées en ligne ne sont pas libres d'usage

Une donnée publique reste une donnée personnelle. Dans une [page d'avril 2020 sur la réutilisation des données accessibles en ligne](https://www.cnil.fr/fr/la-reutilisation-des-donnees-publiquement-accessibles-en-ligne-des-fins-de-demarchage-commercial), la CNIL rappelle que l'aspiration n'est pas autorisée quand les conditions d'utilisation du site l'interdisent à des fins commerciales.

Cette même page exige un consentement pour la prospection par message électronique à partir de données publiques. Ses exemples portent sur des particuliers, comme les auteurs d'annonces en ligne. Pour des professionnels, la page de juin 2026 retient l'information et le droit d'opposition. Dans le doute, l'avis d'un délégué à la protection des données ou d'un juriste est recommandé.

Les outils de prospection fournissent souvent leur propre base de contacts. L'entreprise qui envoie les messages reste responsable de l'usage qu'elle en fait. Les principaux outils et leurs bases sont présentés dans le comparatif [Quel est le meilleur outil de prospection ?]({{< relref "meilleur-outil-de-prospection.md" >}}).

### Combien de temps garder un prospect

La CNIL recommande de conserver les données d'un prospect [trois ans à compter de leur collecte ou du dernier contact venant de lui](https://www.cnil.fr/fr/questions-reponses-sur-les-referentiels-relatifs-la-gestion-des-activites-commerciales-et-des), par exemple un clic sur un lien dans un e-mail. Ce délai vient d'un référentiel : une entreprise peut s'en écarter si elle justifie son choix.

Les personnes qui se sont opposées à la prospection doivent rester dans une liste d'exclusion. La CNIL recommande de conserver ces informations au moins trois ans, uniquement pour respecter l'opposition.

Ces dates sont plus simples à suivre dans un CRM que dans un tableur. Le rôle de cet outil est expliqué dans le guide [CRM : définition, fonctions et usages en entreprise]({{< relref "crm-definition-usages.md" >}}).

## Les mentions obligatoires d'un e-mail de prospection

Deux éléments doivent figurer dans chaque message selon la CNIL : l'identité de l'organisation qui l'envoie et un moyen simple de refuser de nouvelles sollicitations.

Quand les données n'ont pas été collectées auprès de la personne, l'information doit être plus complète. Elle est donnée dès que possible, notamment au premier contact, et au plus tard dans un délai d'un mois.

| Information à fournir | Exemple |
|---|---|
| Identité et coordonnées de l'organisme | Nom de la société, adresse, contact |
| Finalité | Prospection commerciale |
| Base légale | Intérêt légitime |
| Catégories de données et source | Nom, fonction, e-mail professionnel, trouvés sur le site de l'entreprise |
| Durée de conservation | Trois ans après le dernier contact |
| Droits de la personne | Opposition, accès, effacement, réclamation auprès de la CNIL |

En pratique, l'e-mail contient une phrase courte avec la source des données et le moyen de s'opposer, puis un lien vers une politique de confidentialité qui détaille le reste.

### Un exemple d'e-mail de prospection

> **Objet :** Paie de votre équipe à Nantes
>
> Bonjour [Prénom],
>
> Votre entreprise recrute trois postes ce mois-ci. [Société] aide les PME de votre secteur à préparer leur paie sans ressaisir les absences.
>
> Seriez-vous disponible pour un échange de 15 minutes la semaine prochaine ?
>
> [Nom, fonction, société, adresse]
>
> Votre adresse professionnelle a été trouvée sur le site de votre entreprise. Pour ne plus recevoir de message, il suffit de répondre « stop » ou de cliquer ici. [Politique de confidentialité]

Cet exemple est fictif. Il montre les quatre éléments utiles : une raison précise d'écrire, un lien avec la fonction du destinataire, une demande simple, et les mentions d'information.

## Régler son domaine pour ne pas finir en spam

Un message conforme mais mal authentifié n'arrive pas. Les [consignes de Google aux expéditeurs](https://support.google.com/a/answer/81126?hl=fr), consultées le 13 décembre 2026, fixent des exigences pour tous les envois vers Gmail depuis le 1er février 2024.

| Exigence de Google | Tous les expéditeurs | Plus de 5 000 messages par jour vers Gmail |
|---|---|---|
| Authentification | SPF ou DKIM | SPF, DKIM et DMARC |
| Connexion TLS | Oui | Oui |
| Taux de spam | Sous 0,10 %, sans atteindre 0,30 % | Sous 0,10 %, sans atteindre 0,30 % |
| Désabonnement en un clic | Non exigé | Exigé pour les messages marketing |

Ces réglages se font dans la zone DNS du nom de domaine. Leur rôle et leur mise en place sont détaillés dans le guide [Comment créer une adresse e-mail professionnelle ?]({{< relref "creer-adresse-email-professionnelle.md" >}}).

Trois habitudes limitent aussi le risque : envoyer de petits volumes, augmenter progressivement, et retirer les adresses en erreur après chaque campagne. Certaines entreprises utilisent un domaine secondaire pour la prospection, afin de protéger la réputation du domaine principal.

### Outil de prospection ou outil d'emailing

Les deux familles d'outils n'ont pas le même usage. Un outil de prospection envoie des séquences individuelles à des contacts froids. Un outil d'emailing envoie des newsletters à des inscrits, et ses conditions d'utilisation interdisent parfois les listes non consenties : ce point est à vérifier avant tout envoi. Les offres sont comparées dans [Quel est le meilleur outil d'emailing pour une PME ?]({{< relref "meilleur-outil-emailing-pme.md" >}}).

## La méthode en 7 étapes pour prospecter par e-mail

1. **Définir la cible** : secteur, taille d'entreprise, fonction du destinataire. Plus la cible est précise, plus le lien avec la profession est évident.
2. **Constituer une liste courte** et noter la source et la date de collecte de chaque contact.
3. **Documenter l'intérêt légitime** : objectif, données utilisées, garanties prévues pour les personnes.
4. **Configurer le domaine** avec SPF, DKIM et DMARC avant le premier envoi.
5. **Rédiger un message court**, personnalisé, avec l'identité de l'expéditeur, la source des données et un moyen de s'opposer.
6. **Relancer avec mesure** et arrêter dès que la personne répond ou s'oppose.
7. **Mettre à jour le fichier** : oppositions dans la liste d'exclusion, réponses dans le CRM, suppression des contacts trop anciens.

Pour l'étape 7, les CRM adaptés aux petites structures sont comparés dans [Quel est le meilleur CRM pour une petite entreprise ?]({{< relref "meilleur-crm-petite-entreprise.md" >}}).

Un assistant d'IA peut aider à rédiger les messages, mais y copier un fichier de prospects revient à transmettre des données personnelles à un tiers. Les précautions à prendre sont décrites dans [Comment utiliser ChatGPT au travail en respectant le RGPD ?]({{< relref "chatgpt-entreprise-rgpd.md" >}}).

### Les erreurs à éviter

- **Acheter un fichier sans vérifier son origine.** Dans une [page de décembre 2022 sur la vente de fichiers clients](https://www.cnil.fr/fr/vente-de-fichiers-clients-la-cnil-rappelle-les-regles), la CNIL rappelle que l'acquéreur doit informer les personnes, citer la source et pouvoir démontrer leur consentement à la prospection électronique.
- **Cacher le moyen de s'opposer** ou demander de se connecter pour se désinscrire.
- **Relancer une personne qui a dit non**, faute de liste d'exclusion partagée entre commerciaux.
- **Écrire à une adresse professionnelle pour une offre personnelle**, sans lien avec la fonction.

## Questions fréquentes

<details>
<summary>Comment prospecter par e-mail en B2B en respectant le RGPD ?</summary>

Selon la CNIL, la prospection par e-mail auprès de professionnels est possible sans consentement préalable si l'objet du message est en rapport avec la profession de la personne, si elle est informée de l'utilisation de ses données et si elle peut s'opposer simplement et gratuitement. Chaque message doit indiquer l'identité de l'expéditeur et un moyen simple de refuser les suivants. Les données d'un prospect peuvent être conservées trois ans à compter de leur collecte ou du dernier contact venant de lui.

</details>

<details>
<summary>Faut-il le consentement pour envoyer un e-mail de prospection à un professionnel ?</summary>

En principe non. La CNIL indique que la prospection entre professionnels peut reposer sur l'intérêt légitime lorsque l'objet de la sollicitation est en rapport avec la profession de la personne démarchée. Elle doit être informée et pouvoir s'opposer. Pour un particulier, le consentement préalable est la règle, sauf s'il est déjà client et que l'offre porte sur des produits ou services similaires.

</details>

<details>
<summary>Combien de temps peut-on garder les données d'un prospect ?</summary>

La CNIL recommande trois ans au maximum à compter de la collecte ou du dernier contact venant du prospect, par exemple un clic sur un lien dans un e-mail. À la fin de ce délai, l'entreprise peut lui demander s'il souhaite continuer à recevoir des sollicitations. Les informations qui servent à respecter une opposition doivent être conservées au moins trois ans.

</details>

<details>
<summary>Peut-on écrire à une adresse générique comme contact@ ou info@ ?</summary>

Oui. La CNIL précise que les adresses professionnelles génériques, du type info@, contact@ ou commande@ suivies du nom de la société, ne sont pas soumises aux principes d'information et d'opposition, car elles concernent des personnes morales.

</details>

<details>
<summary>Comment éviter que les e-mails de prospection arrivent en spam ?</summary>

Les consignes de Google pour les expéditeurs demandent de configurer l'authentification SPF ou DKIM, d'utiliser une connexion TLS et de garder un taux de spam inférieur à 0,10 %, sans jamais atteindre 0,30 %. Au-delà de 5 000 messages par jour vers des comptes Gmail, il faut SPF, DKIM et DMARC, ainsi qu'un désabonnement en un clic pour les messages marketing.

</details>
