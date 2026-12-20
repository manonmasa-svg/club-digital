---
title: "Comment sauvegarder les données de son entreprise ?"
translationKey: "business-data-backup"
date: 2026-12-21T08:00:00+01:00
lastmod: 2026-12-21T08:00:00+01:00
description: "Sauvegarde des données d'entreprise : règle 3-2-1, fréquence, cloud ou disque externe, tests de restauration et plan en 7 étapes."
categories: ["Cybersécurité"]
tags: ["sauvegarde", "données d'entreprise", "règle 3-2-1", "rançongiciel", "ANSSI", "PME"]
author: "thomas-durand"
image: "/images/blog/sauvegarde-donnees-entreprise.jpg"
imageAlt: "Disque dur ouvert vu de face, avec son plateau métallique et sa tête de lecture, sur fond blanc"
imageCredit: "Photo : William Warby, Unsplash (recadrée)"
faq:
  - question: "Comment sauvegarder les données de son entreprise ?"
    answer: "L'ANSSI recommande d'identifier les données essentielles à l'activité, de fixer une fréquence adaptée au volume produit, de combiner une sauvegarde en ligne et une sauvegarde déconnectée, puis de tester régulièrement la restauration. Le repère est la règle 3-2-1 : 3 copies, sur 2 supports différents, dont 1 hors ligne. La CNIL conseille aussi de garder au moins une sauvegarde sur un site géographiquement distinct."
  - question: "Qu'est-ce que la règle 3-2-1 ?"
    answer: "C'est une règle de sauvegarde qui consiste à disposer de 3 copies des données, stockées sur 2 supports différents, dont 1 hors ligne. La CNIL la présente comme l'état de l'art en matière de sauvegarde, et l'ANSSI la recommande aux TPE et PME."
  - question: "À quelle fréquence faut-il sauvegarder ses données ?"
    answer: "La fréquence dépend du volume de données produites. L'ANSSI donne deux exemples : une entreprise artisanale peut choisir une sauvegarde mensuelle de ses factures et de son fichier client, une entreprise de services une sauvegarde hebdomadaire, voire quotidienne. La CNIL évoque des sauvegardes incrémentales quotidiennes et des sauvegardes complètes à intervalles réguliers."
  - question: "Le cloud suffit-il pour sauvegarder les données d'une entreprise ?"
    answer: "Non, pas à lui seul. Selon l'ANSSI, les sauvegardes en ligne sont pratiques mais exposées aux attaques comme les rançongiciels, parce qu'elles sont connectées au réseau. Il faut les compléter par une sauvegarde déconnectée, par exemple un disque dur externe débranché après chaque copie. Certains services cloud offrent des garanties de déconnexion, à souscrire explicitement et à vérifier."
  - question: "Que faire si les données sont chiffrées par un rançongiciel ?"
    answer: "L'ANSSI conseille de déconnecter d'abord l'équipement ou le réseau d'Internet, de ne pas éteindre ni modifier les machines touchées, de ne jamais payer la rançon et de porter plainte. La plateforme Cybermalveillance.gouv.fr oriente vers des conseils et des professionnels. La restauration se fait ensuite à partir d'une sauvegarde intacte. En cas de fuite de données personnelles, une déclaration à la CNIL est obligatoire."
readingTime: true
---

> **En bref :**
> 1. La **sauvegarde des données d'entreprise** repose sur la règle 3-2-1, recommandée par l'ANSSI et la CNIL : 3 copies, sur 2 supports différents, dont 1 hors ligne.
> 2. La fréquence dépend de l'activité : l'ANSSI cite une sauvegarde mensuelle pour une entreprise artisanale, hebdomadaire ou quotidienne pour une entreprise de services dont l'activité passe par le numérique.
> 3. Une sauvegarde dans le cloud ne suffit pas : connectée au réseau, elle peut être atteinte par un rançongiciel. Elle se complète par une copie déconnectée, conservée dans un autre lieu.
> 4. Une sauvegarde jamais testée n'est pas une garantie. La restauration se vérifie régulièrement, avant d'en avoir besoin.

## Pourquoi la sauvegarde des données d'entreprise est indispensable

La **sauvegarde des données d'entreprise** consiste à conserver des copies récentes des fichiers, des bases de données et des réglages nécessaires à l'activité, pour pouvoir les restaurer après un incident.

Les causes de perte sont variées : panne de disque, vol d'un ordinateur, suppression par erreur, incendie, dégât des eaux ou attaque informatique. Dans tous ces cas, la question est la même : existe-t-il une copie utilisable, et combien de temps faut-il pour repartir ?

Les rançongiciels ont rendu le sujet plus urgent. Ces logiciels malveillants chiffrent les fichiers d'une entreprise et réclament une rançon. Le guide de l'ANSSI [La cybersécurité pour les TPE/PME en 13 questions](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf) (version 2.5, novembre 2024) rappelle que, dans cette situation, seule l'existence de sauvegardes intègres permet de redémarrer rapidement.

La sauvegarde est une mesure parmi d'autres. Les gestes de base qui réduisent le risque d'attaque sont présentés dans [Cybersécurité : les bonnes pratiques pour une TPE ou une PME]({{< relref "cybersecurite-bonnes-pratiques-pme.md" >}}).

### Sauvegarde, synchronisation, archivage : trois choses différentes

| Méthode | Ce qu'elle fait | Ce qu'elle ne fait pas |
|---|---|---|
| Sauvegarde | Conserve des copies datées, restaurables après un incident | Ne sert pas à travailler au quotidien |
| Synchronisation | Garde le même dossier à jour sur plusieurs appareils | Ne protège pas d'une erreur : une suppression se propage partout, sauf si un historique des versions est activé |
| Archivage | Conserve des documents figés pour des raisons légales ou historiques | Ne permet pas de relancer l'activité |

Un dossier partagé dans le cloud est donc un outil de travail, pas une sauvegarde à lui seul.

## La règle 3-2-1, le repère de l'ANSSI et de la CNIL

La règle 3-2-1 tient en une phrase : 3 copies, sur 2 supports différents, dont 1 hors ligne. La CNIL la qualifie d'état de l'art en matière de sauvegarde dans sa fiche [Sécurité : Sauvegarder](https://www.cnil.fr/fr/securite-sauvegarder), datée du 14 mars 2024.

| Élément | Ce que cela signifie | Exemple pour une PME |
|---|---|---|
| 3 copies | Les données existent en trois exemplaires | Le serveur de fichiers, une sauvegarde en ligne, un disque externe |
| 2 supports | Deux technologies ou emplacements différents | Un service cloud et un disque dur |
| 1 hors ligne | Une copie déconnectée du réseau | Le disque externe, débranché après chaque copie |

La CNIL ajoute une précaution : stocker au moins une sauvegarde sur un site géographiquement distinct. Un disque rangé à côté du serveur disparaît avec lui en cas d'incendie ou de cambriolage.

### Pourquoi la copie hors ligne est décisive

Un rançongiciel cherche tout ce qui est accessible depuis le réseau, y compris les sauvegardes. L'ANSSI précise qu'un attaquant peut accéder à une sauvegarde connectée, voler son contenu ou la chiffrer pour la rendre inutilisable.

Un disque dur externe joue ce rôle à condition d'être débranché dès la fin de la copie. Il reste exposé au vol, à la casse et à la panne : c'est pourquoi il ne remplace pas les autres copies.

## Quelles données sauvegarder en priorité

Tout sauvegarder n'est ni toujours possible, ni toujours utile. Cybermalveillance.gouv.fr propose une question simple dans ses [10 bonnes pratiques de sauvegarde](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/sauvegardes) (mises à jour le 14 septembre 2026) : quelles données ne pourraient pas être récupérées ailleurs en cas de perte ?

| Type de données | Exemples |
|---|---|
| Données métier | Fichier client, devis, factures, contrats, savoir-faire |
| Données de gestion | Comptabilité, paie, dossiers du personnel |
| Données techniques | Configuration des postes, du réseau et des outils de production |
| Logiciels | Sources d'installation, licences, fichiers de configuration |
| Site web | Fichiers, base de données, accès au nom de domaine |

Les données techniques sont souvent oubliées. Retrouver un fichier comptable ne sert à rien si le logiciel qui l'ouvre, sa licence et ses réglages ont disparu.

### Le cas des logiciels en ligne

Une partie des données se trouve aujourd'hui chez des éditeurs : CRM, facturation, messagerie, paie. L'éditeur sauvegarde son service, mais cela ne couvre pas toujours une suppression par un salarié, un compte piraté ou une fin de contrat. Le fonctionnement de ces outils est expliqué dans [Qu'est-ce qu'un logiciel SaaS ?]({{< relref "logiciel-saas-definition.md" >}}).

Trois vérifications s'imposent pour chaque outil : la durée pendant laquelle une donnée supprimée reste récupérable, la possibilité d'exporter ses données, et leur format. Un export régulier des données les plus importantes complète la sauvegarde. Pour un site web, les sauvegardes incluses font partie des critères comparés dans [Quel est le meilleur hébergeur web pour une entreprise ?]({{< relref "meilleur-hebergeur-web.md" >}}).

## À quelle fréquence sauvegarder

La bonne question est la suivante : combien de jours de travail l'entreprise peut-elle accepter de perdre ? La réponse donne l'intervalle maximal entre deux sauvegardes.

| Situation | Fréquence citée par les sources officielles |
|---|---|
| Entreprise artisanale, factures et fichier client | Mensuelle (exemple de l'ANSSI) |
| Entreprise de services qui travaille surtout en numérique | Hebdomadaire, voire quotidienne (exemple de l'ANSSI) |
| Données techniques | Mensuelle (exemple de l'ANSSI) |
| Organisme qui traite des données personnelles | Incrémentale quotidienne et complète à intervalles réguliers (CNIL) |

Ces fréquences sont des points de départ. Une boutique en ligne ou un cabinet qui modifie ses dossiers toute la journée a intérêt à sauvegarder au moins une fois par jour.

### Complète, incrémentale ou différentielle

- **Complète** : copie de toutes les données. Simple à restaurer, mais longue et volumineuse.
- **Incrémentale** : copie de ce qui a changé depuis la dernière sauvegarde. Rapide et légère, mais la restauration a besoin de toute la chaîne.
- **Différentielle** : copie de ce qui a changé depuis la dernière sauvegarde complète. Un compromis entre les deux.

La plupart des logiciels de sauvegarde planifient ces copies automatiquement. Une sauvegarde qui dépend de la mémoire d'une personne finit par être oubliée.

## Cloud, disque externe ou serveur : quel support choisir

| Support | Avantage | Limite |
|---|---|---|
| Service de sauvegarde en ligne | Automatique, hors des locaux | Connecté au réseau, dépend du débit et du fournisseur |
| Disque dur externe | Peu coûteux, déconnectable | Manipulation manuelle, risque de vol ou de panne |
| Serveur de stockage en réseau (NAS) | Rapide, centralisé | Connecté au réseau et situé dans les locaux |

L'ANSSI conseille de combiner des sauvegardes en ligne et des sauvegardes déconnectées. Pour une petite entreprise, l'association d'un service en ligne et de deux disques externes utilisés en alternance, dont un conservé hors des locaux, respecte la règle 3-2-1.

Certains services cloud proposent une copie isolée, équivalente à une déconnexion. Selon l'ANSSI, cette garantie doit être souscrite explicitement et son efficacité vérifiée.

### Chiffrer les sauvegardes

Une sauvegarde contient les mêmes informations sensibles que l'original. L'ANSSI recommande de chiffrer les données avant de les sauvegarder, y compris dans le cloud, et de définir qui détient les clés. Une clé perdue rend la sauvegarde inutilisable : elle se conserve à part, par exemple dans un coffre-fort numérique, une fonction présentée dans [Quel est le meilleur gestionnaire de mots de passe en entreprise ?]({{< relref "meilleur-gestionnaire-mots-de-passe.md" >}}).

Le RGPD s'applique aussi aux copies. La CNIL demande de protéger les sauvegardes au même niveau que les serveurs, et d'encadrer par contrat un prestataire qui les héberge.

## Mettre en place la sauvegarde en 7 étapes

1. **Faire l'inventaire** des appareils, des logiciels en ligne et des données essentielles à l'activité.
2. **Fixer la perte acceptable** pour chaque type de données, en heures ou en jours.
3. **Choisir deux supports**, dont un déconnecté, et un lieu de stockage hors des locaux.
4. **Automatiser** la sauvegarde en ligne et inscrire à l'agenda la copie sur disque externe.
5. **Chiffrer** les copies et conserver les clés à part.
6. **Désigner une personne responsable** et une remplaçante, avec une procédure écrite.
7. **Tester la restauration** régulièrement, et noter la date et le résultat.

### Comment tester une restauration

Un test simple consiste à restaurer quelques fichiers choisis au hasard sur un autre ordinateur, puis à les ouvrir. Un test plus complet consiste à remettre en route un logiciel entier, par exemple la facturation, et à mesurer le temps nécessaire.

La CNIL cite parmi les erreurs à éviter le fait de découvrir qu'une sauvegarde est inexploitable le jour où elle devient nécessaire.

## Que faire en cas d'attaque ou de perte de données

Le guide de l'ANSSI donne les premiers réflexes en cas de cyberattaque.

1. **Déconnecter** l'équipement ou le réseau d'Internet.
2. **Ne pas éteindre ni modifier** les machines touchées, utiles aux enquêteurs.
3. **Ne jamais payer** la rançon.
4. **Noter** chaque action avec l'heure, la date et l'auteur.
5. **Se faire aider** via la plateforme Cybermalveillance.gouv.fr et porter plainte.
6. **Déclarer** l'incident à la CNIL en cas de fuite de données personnelles.

La restauration vient ensuite, sur des machines saines et à partir d'une copie antérieure à l'attaque. Beaucoup d'attaques commencent par un e-mail piégé : les signes d'alerte sont détaillés dans [Comment reconnaître et éviter le phishing en entreprise ?]({{< relref "reconnaitre-eviter-phishing-entreprise.md" >}}).

### Les erreurs à éviter

- **Laisser le disque de sauvegarde branché** en permanence.
- **Garder toutes les copies au même endroit** que les données d'origine.
- **Confondre synchronisation et sauvegarde.**
- **Oublier les logiciels en ligne** et les réglages techniques.
- **Ne jamais tester** la restauration.

## Questions fréquentes

<details>
<summary>Comment sauvegarder les données de son entreprise ?</summary>

L'ANSSI recommande d'identifier les données essentielles à l'activité, de fixer une fréquence adaptée au volume produit, de combiner une sauvegarde en ligne et une sauvegarde déconnectée, puis de tester régulièrement la restauration. Le repère est la règle 3-2-1 : 3 copies, sur 2 supports différents, dont 1 hors ligne. La CNIL conseille aussi de garder au moins une sauvegarde sur un site géographiquement distinct.

</details>

<details>
<summary>Qu'est-ce que la règle 3-2-1 ?</summary>

C'est une règle de sauvegarde qui consiste à disposer de 3 copies des données, stockées sur 2 supports différents, dont 1 hors ligne. La CNIL la présente comme l'état de l'art en matière de sauvegarde, et l'ANSSI la recommande aux TPE et PME.

</details>

<details>
<summary>À quelle fréquence faut-il sauvegarder ses données ?</summary>

La fréquence dépend du volume de données produites. L'ANSSI donne deux exemples : une entreprise artisanale peut choisir une sauvegarde mensuelle de ses factures et de son fichier client, une entreprise de services une sauvegarde hebdomadaire, voire quotidienne. La CNIL évoque des sauvegardes incrémentales quotidiennes et des sauvegardes complètes à intervalles réguliers.

</details>

<details>
<summary>Le cloud suffit-il pour sauvegarder les données d'une entreprise ?</summary>

Non, pas à lui seul. Selon l'ANSSI, les sauvegardes en ligne sont pratiques mais exposées aux attaques comme les rançongiciels, parce qu'elles sont connectées au réseau. Il faut les compléter par une sauvegarde déconnectée, par exemple un disque dur externe débranché après chaque copie. Certains services cloud offrent des garanties de déconnexion, à souscrire explicitement et à vérifier.

</details>

<details>
<summary>Que faire si les données sont chiffrées par un rançongiciel ?</summary>

L'ANSSI conseille de déconnecter d'abord l'équipement ou le réseau d'Internet, de ne pas éteindre ni modifier les machines touchées, de ne jamais payer la rançon et de porter plainte. La plateforme Cybermalveillance.gouv.fr oriente vers des conseils et des professionnels. La restauration se fait ensuite à partir d'une sauvegarde intacte. En cas de fuite de données personnelles, une déclaration à la CNIL est obligatoire.

</details>
