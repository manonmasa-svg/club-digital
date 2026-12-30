---
title: "Comment activer la double authentification en entreprise ?"
translationKey: "two-factor-authentication"
date: 2026-12-31T08:00:00+01:00
lastmod: 2026-12-31T08:00:00+01:00
description: "Double authentification en entreprise : méthodes à choisir, étapes de déploiement, réglages Microsoft 365 et Google, règles de la CNIL."
categories: ["Cybersécurité"]
tags: ["double authentification", "authentification multifacteur", "MFA", "mots de passe", "sécurité", "RGPD"]
author: "thomas-durand"
image: "/images/blog/double-authentification-entreprise.jpg"
imageAlt: "Salariée consultant son téléphone devant un ordinateur portable, à son bureau"
imageCredit: "Photo : Vitaly Gariev, Unsplash (recadrée)"
faq:
  - question: "Comment activer la double authentification en entreprise ?"
    answer: "Il faut commencer par la messagerie, les comptes administrateurs et les accès à distance, que la CNIL cite parmi les usages prioritaires. L'entreprise choisit ensuite une méthode, de préférence une application ou une clé de sécurité plutôt que le SMS, puis prévient l'équipe et prévoit une solution de secours. Dans Microsoft 365, les paramètres de sécurité par défaut l'imposent sans coût supplémentaire. Dans Google Workspace, l'administrateur l'autorise, suit les inscriptions, puis la rend obligatoire."
  - question: "Quelle est la différence entre 2FA et MFA ?"
    answer: "La 2FA, ou authentification à deux facteurs, demande exactement deux preuves d'identité. La MFA, ou authentification multifacteur, en demande au moins deux. En pratique, les deux termes désignent souvent la même chose, comme les expressions double authentification et validation en deux étapes."
  - question: "Le code reçu par SMS est-il suffisant ?"
    answer: "C'est mieux que le mot de passe seul, mais ce n'est pas la méthode à privilégier. L'ANSSI recommande de ne pas utiliser le SMS pour recevoir un facteur d'authentification, car il peut être intercepté ou détourné par un transfert de carte SIM. La CNIL précise que le SMS associé à un autre facteur reste plus sûr qu'une authentification simple."
  - question: "La double authentification est-elle obligatoire en entreprise ?"
    answer: "Le RGPD ne l'impose pas systématiquement. La CNIL la recommande pour les données sensibles, l'administration des systèmes, les connexions depuis l'extérieur et la messagerie professionnelle. Certains éditeurs l'exigent aussi : Google l'applique par exemple aux comptes administrateurs de Google Workspace."
  - question: "Peut-on utiliser le téléphone personnel des salariés ?"
    answer: "C'est possible sous conditions. La CNIL conseille de privilégier une application de codes, qui évite à l'employeur de collecter le numéro personnel, plutôt que le SMS. L'entreprise doit aussi respecter le droit du travail et tenir compte des risques d'un appareil qu'elle ne maîtrise pas. Fournir une clé de sécurité est une autre solution."
readingTime: true
---

> **En bref :**
> 1. La double authentification ajoute une seconde preuve d'identité au mot de passe : un code, une notification ou une clé physique. Un mot de passe volé ne suffit alors plus pour se connecter.
> 2. La CNIL la recommande pour la messagerie professionnelle, les accès depuis l'extérieur et l'administration des systèmes. Ce sont les trois priorités d'une PME.
> 3. Une application de codes ou une clé de sécurité est préférable au SMS, que l'ANSSI recommande de ne pas utiliser.
> 4. Microsoft 365 et Google Workspace permettent de l'imposer à toute l'équipe depuis l'administration, après une phase d'information et la mise en place d'une solution de secours.

## Qu'est-ce que la double authentification

La **double authentification** consiste à demander deux preuves d'identité différentes avant d'ouvrir un compte. Elle porte plusieurs noms : 2FA, validation en deux étapes ou **authentification multifacteur** (MFA) lorsque deux facteurs ou plus sont utilisés.

Ces preuves appartiennent à trois familles :

- **Ce que l'utilisateur sait** : un mot de passe ou un code PIN.
- **Ce qu'il possède** : un téléphone, une clé de sécurité, une carte à puce.
- **Ce qu'il est** : une empreinte digitale ou un visage.

Les deux preuves doivent venir de familles différentes. Un mot de passe suivi d'une question secrète ne constitue pas une vraie double authentification, car les deux reposent sur la mémoire.

### Contre quels risques elle protège

Le principal intérêt est de neutraliser un mot de passe volé, deviné ou réutilisé sur plusieurs sites. Microsoft affirme dans sa documentation que l'authentification multifacteur peut bloquer [plus de 99,2 % des attaques visant l'identité](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults). Ce chiffre vient de l'éditeur lui-même.

Elle ne règle pas tout. Un faux site peut demander le mot de passe puis le code, et les utiliser aussitôt. Savoir [reconnaître le phishing]({{< relref "reconnaitre-eviter-phishing-entreprise.md" >}}) reste donc indispensable.

## Quelle méthode de double authentification choisir

Toutes les méthodes n'offrent pas le même niveau de protection. Le tableau suivant les classe de la plus solide à la plus fragile.

| Méthode | Fonctionnement | Avantage | Limite |
|---|---|---|---|
| Clé de sécurité (FIDO2) | Clé physique branchée ou approchée de l'appareil | Protège contre les faux sites, sans code à recopier | Achat d'une clé par personne, plus une de secours |
| Application de codes (TOTP) | Code temporaire affiché sur le téléphone | Gratuite dans de nombreux cas, fonctionne sans réseau | Le code peut être saisi sur un faux site |
| Notification à valider | Demande d'accord sur le téléphone | Rapide | Risque d'accepter par erreur ou par lassitude |
| Code par SMS | Code reçu sur le numéro de téléphone | Simple à comprendre | Interception ou détournement de la carte SIM |

Pour la plupart des PME, une application de codes ou de notifications constitue un bon point de départ. Les clés de sécurité sont à réserver en priorité aux administrateurs et aux personnes qui gèrent l'argent.

### Pourquoi éviter le SMS quand c'est possible

L'ANSSI recommande de [ne pas utiliser le SMS](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-authentification_multifacteur_et_mots_de_passe.pdf) pour recevoir un facteur d'authentification. Son guide de 2021 évoque deux failles : l'interception des messages et le transfert de carte SIM, où un escroc se fait passer pour la victime auprès de l'opérateur.

La CNIL se montre un peu plus nuancée dans sa [recommandation de 2025](https://www.cnil.fr/fr/recommandation-mfa). Elle rappelle que le SMS est déconseillé, mais note qu'associé à un autre facteur, il reste plus sûr qu'un mot de passe seul.

La conclusion pratique est simple : si un service ne propose que le SMS, mieux vaut l'activer. Si une application est disponible, elle est préférable.

## Quels comptes protéger en premier dans une PME

Activer la double authentification partout en une journée est rarement réaliste. L'ordre suivant concentre l'effort là où un piratage ferait le plus de dégâts.

| Priorité | Comptes concernés | Raison |
|---|---|---|
| 1 | Messagerie professionnelle | Elle permet de réinitialiser les autres mots de passe |
| 2 | Comptes administrateurs | Ils donnent accès à tous les utilisateurs et réglages |
| 3 | Accès à distance (VPN, bureau à distance) | Ils ouvrent la porte du réseau depuis l'extérieur |
| 4 | Gestionnaire de mots de passe | Il contient tous les identifiants |
| 5 | Banque, comptabilité, paie, RH | Argent et données personnelles sensibles |
| 6 | Nom de domaine, site web, réseaux sociaux | Image et présence en ligne de l'entreprise |

Les trois premières lignes correspondent à des usages pour lesquels la CNIL recommande explicitement l'authentification multifacteur. Le guide de l'ANSSI [destiné aux TPE et PME](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf) conseille aussi de l'activer dès qu'un fournisseur la propose.

Le quatrième point est souvent oublié. Un [gestionnaire de mots de passe en entreprise]({{< relref "meilleur-gestionnaire-mots-de-passe.md" >}}) concentre tous les accès, il mérite donc une protection renforcée.

## Déployer la double authentification en 6 étapes

1. **Recenser les comptes** utilisés dans l'entreprise, y compris les outils souscrits par une seule personne.
2. **Choisir une méthode principale** et une méthode de secours, identiques pour toute l'équipe si possible.
3. **Informer l'équipe** : raison du changement, date, méthode choisie, personne à contacter en cas de blocage.
4. **Tester avec un petit groupe**, par exemple l'administrateur et deux volontaires de services différents.
5. **Généraliser**, puis suivre la liste des personnes qui n'ont pas encore configuré leur compte.
6. **Rendre la mesure obligatoire** et l'ajouter à la procédure d'arrivée et de départ des salariés.

### Prévoir la perte d'un téléphone

Un téléphone perdu ou cassé peut bloquer un salarié toute une journée. La CNIL demande d'anticiper ce risque, sans que la procédure de remplacement affaiblisse la sécurité.

- **Codes de secours** : à générer dès l'activation et à conserver en lieu sûr, jamais dans la boîte mail protégée.
- **Second appareil ou seconde clé** : à enregistrer à l'avance pour les personnes clés.
- **Deux administrateurs** au minimum, pour qu'une seule perte ne bloque pas toute l'entreprise.
- **Vérification d'identité** : un rappel sur un numéro connu avant toute réinitialisation, car un escroc peut se faire passer pour un salarié.

## Activer la double authentification dans Microsoft 365 et Google Workspace

Ces deux suites hébergent souvent la messagerie, donc le compte à protéger en premier. Les réglages ci-dessous viennent des documentations officielles consultées le 30 décembre 2026.

### Dans Microsoft 365

Microsoft propose des « paramètres de sécurité par défaut », disponibles sans coût supplémentaire. Ils obligent tous les utilisateurs à s'inscrire à l'authentification multifacteur et bloquent les anciens protocoles de connexion.

L'activation se fait dans le centre d'administration Microsoft Entra : Entra ID, Vue d'ensemble, Propriétés, puis gestion des paramètres de sécurité par défaut. Ils sont activés d'office sur les nouveaux espaces.

L'inscription passe par l'application Microsoft Authenticator. Une application d'un autre éditeur peut aussi générer les codes. L'ancien délai de 14 jours accordé aux utilisateurs pour s'inscrire a été supprimé en juillet 2024 : il vaut donc mieux prévenir l'équipe avant d'activer l'option.

### Dans Google Workspace

Google parle de « validation en deux étapes ». Sa [procédure de déploiement](https://knowledge.workspace.google.com/admin/security/deploy-2-step-verification?hl=fr) suit cinq temps : informer, autoriser, demander l'inscription, suivre les inscriptions, puis rendre la mesure obligatoire.

Le réglage se trouve dans la console d'administration, menu Sécurité, Authentification, Validation en deux étapes. Il est possible de l'appliquer à un service ou à un groupe, et de fixer une date de début.

Google impose déjà cette validation aux comptes administrateurs. Avant de la rendre obligatoire pour tous, il faut vérifier dans les rapports que chacun est bien inscrit.

Le choix entre les deux environnements est détaillé dans le comparatif [Microsoft 365 ou Google Workspace]({{< relref "microsoft-365-ou-google-workspace.md" >}}).

## Double authentification et RGPD : ce que dit la CNIL

Le RGPD impose de sécuriser les données personnelles, mais pas d'activer la double authentification partout. La CNIL la recommande selon les risques et précise qu'elle ne doit pas devenir une mesure systématique pour des usages sans enjeu.

### Le téléphone personnel des salariés

Demander un numéro personnel pour envoyer des codes par SMS revient à collecter une donnée supplémentaire. La CNIL conseille de privilégier une application de codes, qui fonctionne sans que l'employeur connaisse ce numéro.

L'entreprise doit également respecter le droit du travail et évaluer les risques liés à un appareil qu'elle ne contrôle pas. Une clé de sécurité fournie par l'employeur évite la question.

### L'empreinte digitale et la reconnaissance faciale

Les données biométriques sont des données sensibles. Pour un usage professionnel, la CNIL demande de justifier ce choix par rapport à des moyens moins intrusifs. Elle recommande aussi que l'empreinte ou le visage de référence reste stocké sur un appareil contrôlé par l'utilisateur.

## Les erreurs à éviter avec la double authentification

- **Accepter une notification non demandée.** Elle signifie souvent que le mot de passe est déjà connu d'un tiers. Il faut refuser, changer le mot de passe et prévenir l'administrateur.
- **Communiquer un code** par téléphone ou par message. Aucun service sérieux ne demande de dicter un code de connexion.
- **Laisser des exceptions** pour la direction ou les anciens comptes, qui sont des cibles privilégiées.
- **Partager un même compte** entre plusieurs personnes, ce qui complique l'usage d'un second facteur et empêche de savoir qui s'est connecté.
- **Négliger le reste** : la double authentification complète les autres [bonnes pratiques de cybersécurité]({{< relref "cybersecurite-bonnes-pratiques-pme.md" >}}), comme les mises à jour et les sauvegardes, mais ne les remplace pas.

Pour limiter les validations par lassitude, la CNIL cite plusieurs parades : afficher le lieu et l'heure de la tentative, limiter le nombre de notifications ou demander de saisir un numéro affiché à l'écran. Microsoft Authenticator utilise ce dernier principe.

## Questions fréquentes

<details>
<summary>Comment activer la double authentification en entreprise ?</summary>

Il faut commencer par la messagerie, les comptes administrateurs et les accès à distance, que la CNIL cite parmi les usages prioritaires. L'entreprise choisit ensuite une méthode, de préférence une application ou une clé de sécurité plutôt que le SMS, puis prévient l'équipe et prévoit une solution de secours. Dans Microsoft 365, les paramètres de sécurité par défaut l'imposent sans coût supplémentaire. Dans Google Workspace, l'administrateur l'autorise, suit les inscriptions, puis la rend obligatoire.

</details>

<details>
<summary>Quelle est la différence entre 2FA et MFA ?</summary>

La 2FA, ou authentification à deux facteurs, demande exactement deux preuves d'identité. La MFA, ou authentification multifacteur, en demande au moins deux. En pratique, les deux termes désignent souvent la même chose, comme les expressions double authentification et validation en deux étapes.

</details>

<details>
<summary>Le code reçu par SMS est-il suffisant ?</summary>

C'est mieux que le mot de passe seul, mais ce n'est pas la méthode à privilégier. L'ANSSI recommande de ne pas utiliser le SMS pour recevoir un facteur d'authentification, car il peut être intercepté ou détourné par un transfert de carte SIM. La CNIL précise que le SMS associé à un autre facteur reste plus sûr qu'une authentification simple.

</details>

<details>
<summary>La double authentification est-elle obligatoire en entreprise ?</summary>

Le RGPD ne l'impose pas systématiquement. La CNIL la recommande pour les données sensibles, l'administration des systèmes, les connexions depuis l'extérieur et la messagerie professionnelle. Certains éditeurs l'exigent aussi : Google l'applique par exemple aux comptes administrateurs de Google Workspace.

</details>

<details>
<summary>Peut-on utiliser le téléphone personnel des salariés ?</summary>

C'est possible sous conditions. La CNIL conseille de privilégier une application de codes, qui évite à l'employeur de collecter le numéro personnel, plutôt que le SMS. L'entreprise doit aussi respecter le droit du travail et tenir compte des risques d'un appareil qu'elle ne maîtrise pas. Fournir une clé de sécurité est une autre solution.

</details>
