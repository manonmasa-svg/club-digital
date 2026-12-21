---
title: "Cybersécurité : les bonnes pratiques pour une TPE ou une PME"
translationKey: "small-business-cybersecurity"
date: 2026-10-18
lastmod: 2026-12-21T21:17:00+01:00
description: "Cybersécurité en TPE et PME : authentification à deux facteurs, mises à jour, sauvegardes, sensibilisation et réaction en cas d'incident."
categories: ["Cybersécurité"]
tags: ["cybersécurité", "sauvegarde", "mots de passe", "hameçonnage", "PME"]
author: "thomas-durand"
image: "/images/blog/cybersecurite-bonnes-pratiques-pme.jpg"
imageAlt: "Cadenas à code doré posé sur un clavier d'ordinateur, à côté de cartes bancaires"
imageCredit: "Photo : Towfiqu barbhuiya, Unsplash (recadrée)"
faq:
  - question: "Quelles sont les bonnes pratiques de cybersécurité pour une petite entreprise ?"
    answer: "Les bases consistent à activer l'authentification à deux facteurs, utiliser des mots de passe uniques gérés par un gestionnaire, appliquer les mises à jour, sauvegarder régulièrement les données avec une copie hors ligne et former l'équipe à reconnaître l'hameçonnage."
  - question: "Que faire en cas de cyberattaque ?"
    answer: "Il faut isoler les appareils touchés du réseau, ne pas payer de rançon sans avoir demandé conseil, conserver les traces et se faire accompagner. En France, la plateforme publique cybermalveillance.gouv.fr oriente les entreprises vers des prestataires et des démarches adaptées."
  - question: "Pourquoi l'authentification à deux facteurs est-elle importante ?"
    answer: "Elle ajoute une seconde vérification au mot de passe, par exemple un code sur une application. Un mot de passe volé ne suffit alors plus à accéder au compte."
  - question: "Qu'est-ce que la règle de sauvegarde 3-2-1 ?"
    answer: "C'est une méthode répandue : conserver trois copies des données, sur deux supports différents, dont une copie hors site ou hors ligne. Elle permet de restaurer les données même si l'une des copies est touchée par une panne ou un rançongiciel."
  - question: "Une fuite de données doit-elle être déclarée ?"
    answer: "Quand une violation touche des données personnelles et présente un risque pour les personnes, le RGPD prévoit une notification à l'autorité de contrôle, la CNIL en France, dans les 72 heures après en avoir pris connaissance. Les personnes concernées doivent aussi être informées si le risque est élevé."
readingTime: true
---

> **En bref :**
> 1. L'authentification à deux facteurs protège les comptes même si un mot de passe est volé.
> 2. Les mises à jour corrigent des failles connues et doivent être appliquées rapidement.
> 3. Une sauvegarde régulière, dont une copie hors ligne, permet de repartir après un incident.
> 4. La sensibilisation de l'équipe reste la meilleure défense contre l'hameçonnage.

## Pourquoi la cybersécurité concerne aussi les petites structures

La **cybersécurité** n'est pas réservée aux grands groupes. Les petites entreprises utilisent les mêmes outils en ligne (messagerie, [logiciel de facturation]({{< relref "logiciel-de-facturation-criteres.md" >}}), stockage partagé) et sont exposées aux mêmes attaques courantes : hameçonnage, vol de mots de passe, rançongiciels.

Les attaques les plus fréquentes ne visent d'ailleurs pas une entreprise en particulier. Elles sont envoyées en masse et exploitent les failles les plus simples : un mot de passe réutilisé, un logiciel pas à jour, un collaborateur qui clique sur un lien piégé. Une petite structure, souvent sans service informatique dédié, peut donc être touchée autant qu'une grande. Les conséquences peuvent être lourdes : activité à l'arrêt, données perdues, clients à prévenir.

## Les menaces les plus courantes

- **Hameçonnage (phishing)** : un message imite une banque, un fournisseur ou un collègue pour obtenir des identifiants ou un paiement.
- **Rançongiciel** : un programme chiffre les fichiers et une rançon est demandée pour les débloquer.
- **Vol de compte** : un mot de passe récupéré lors d'une fuite sur un autre site est réutilisé pour se connecter.
- **Fraude au faux fournisseur** : un message annonce un changement de coordonnées bancaires pour détourner un virement.
- **Perte ou vol de matériel** : un ordinateur portable non chiffré expose toutes les données qu'il contient.

## Les mesures de base

| Mesure | Ce qu'elle protège |
|---|---|
| Authentification à deux facteurs | Les comptes en ligne en cas de vol de mot de passe |
| Gestionnaire de mots de passe | Évite la réutilisation d'un même mot de passe |
| Mises à jour régulières | Les appareils et logiciels contre les failles connues |
| Sauvegardes avec copie hors ligne | Les données en cas de panne ou de rançongiciel |
| Comptes administrateurs limités | Le système en cas de compromission d'un poste |

Ces mesures ne demandent pas de budget important. Elles demandent surtout de la régularité : activer la double authentification sur tous les comptes importants (messagerie, banque, outils de gestion), programmer les mises à jour automatiques quand c'est possible et vérifier de temps en temps que les sauvegardes se restaurent bien.

## Organiser les sauvegardes

Une sauvegarde n'est utile que si elle permet de restaurer les données. La règle dite 3-2-1 sert de repère : trois copies des données, sur deux supports différents, dont une copie hors site ou hors ligne. La copie hors ligne est importante car un rançongiciel peut chiffrer aussi les sauvegardes accessibles depuis le réseau.

Quelques questions aident à vérifier le dispositif :

1. Quelles données sont sauvegardées, et lesquelles ne le sont pas ?
2. À quelle fréquence, et combien de versions sont conservées ?
3. Qui sait restaurer une sauvegarde, et en combien de temps ?
4. Le dernier test de restauration date-t-il de moins de quelques mois ?

La méthode complète, du choix des données au test de restauration, est détaillée dans le guide [Comment sauvegarder les données de son entreprise ?]({{< relref "sauvegarde-donnees-entreprise.md" >}}).

## Former et préparer l'équipe

La plupart des attaques commencent par un message trompeur. Apprendre à vérifier l'expéditeur, à se méfier des demandes urgentes et à signaler un doute réduit fortement le risque. Il est aussi utile de savoir à l'avance qui contacter en cas d'incident : la plateforme publique [cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/) accompagne les entreprises victimes.

Une règle simple protège contre la fraude au faux fournisseur : toute demande de changement de coordonnées bancaires se vérifie par un autre canal, par exemple un appel au numéro déjà connu du fournisseur, et jamais au numéro indiqué dans le message suspect.

## Réagir en cas d'incident

Préparer la réaction à l'avance évite les mauvaises décisions dans l'urgence. Les premiers réflexes :

- **Isoler** les appareils touchés en les déconnectant du réseau, sans les éteindre si une analyse est prévue.
- **Changer** les mots de passe des comptes concernés depuis un appareil sain.
- **Conserver les traces** : messages reçus, captures d'écran, journaux.
- **Se faire accompagner** par un prestataire compétent et déposer plainte si nécessaire.
- **Déclarer** les violations de données personnelles : le RGPD prévoit une notification à la CNIL dans les 72 heures quand la violation présente un risque pour les personnes.

## Sécuriser aussi les outils et l'hébergement

Le choix de l'[hébergement web]({{< relref "hebergement-mutualise-vps-cloud.md" >}}) influe sur le niveau de sécurité du site de l'entreprise. Les données du personnel traitées par un [logiciel de paie]({{< relref "logiciel-de-paie-fonctionnalites.md" >}}) méritent également une attention particulière, tout comme les fichiers clients d'un [CRM]({{< relref "crm-definition-usages.md" >}}).

Pour chaque outil en ligne, il est utile de vérifier trois points : la double authentification est-elle disponible, qui a accès à quoi, et comment récupérer ses données en cas de problème chez l'éditeur. L'ANSSI, l'agence nationale de la sécurité des systèmes d'information, publie aussi des guides de bonnes pratiques destinés aux petites structures.

## Questions fréquentes

<details>
<summary>Quelles sont les bonnes pratiques de cybersécurité pour une petite entreprise ?</summary>

Les bases consistent à activer l'authentification à deux facteurs, utiliser des mots de passe uniques gérés par un gestionnaire, appliquer les mises à jour, sauvegarder régulièrement les données avec une copie hors ligne et former l'équipe à reconnaître l'hameçonnage.

</details>

<details>
<summary>Que faire en cas de cyberattaque ?</summary>

Il faut isoler les appareils touchés du réseau, ne pas payer de rançon sans avoir demandé conseil, conserver les traces et se faire accompagner. En France, la plateforme publique cybermalveillance.gouv.fr oriente les entreprises vers des prestataires et des démarches adaptées.

</details>

<details>
<summary>Pourquoi l'authentification à deux facteurs est-elle importante ?</summary>

Elle ajoute une seconde vérification au mot de passe, par exemple un code sur une application. Un mot de passe volé ne suffit alors plus à accéder au compte.

</details>

<details>
<summary>Qu'est-ce que la règle de sauvegarde 3-2-1 ?</summary>

C'est une méthode répandue : conserver trois copies des données, sur deux supports différents, dont une copie hors site ou hors ligne. Elle permet de restaurer les données même si l'une des copies est touchée par une panne ou un rançongiciel.

</details>

<details>
<summary>Une fuite de données doit-elle être déclarée ?</summary>

Quand une violation touche des données personnelles et présente un risque pour les personnes, le RGPD prévoit une notification à l'autorité de contrôle, la CNIL en France, dans les 72 heures après en avoir pris connaissance. Les personnes concernées doivent aussi être informées si le risque est élevé.

</details>
