---
title: "How should a business back up its data?"
translationKey: "business-data-backup"
date: 2026-12-21T08:00:00+01:00
lastmod: 2026-12-21T08:00:00+01:00
description: "Business data backup: the 3-2-1 rule, frequency, cloud or external drive, restore tests and a 7-step plan for small businesses."
categories: ["Cybersecurity"]
tags: ["backup", "business data", "3-2-1 rule", "ransomware", "ANSSI", "small business"]
author: "thomas-durand"
image: "/images/blog/sauvegarde-donnees-entreprise.jpg"
imageAlt: "Open hard drive seen from the front, with its metal platter and read head, on a white background"
imageCredit: "Photo: William Warby, Unsplash (cropped)"
faq:
  - question: "How should a business back up its data?"
    answer: "ANSSI, the French cybersecurity agency, recommends identifying the data that is essential to the business, setting a frequency suited to the volume produced, combining an online backup with a disconnected one, then testing restores regularly. The benchmark is the 3-2-1 rule: 3 copies, on 2 different media, 1 of them offline. The CNIL, the French data protection authority, also advises keeping at least one backup at a geographically separate site."
  - question: "What is the 3-2-1 backup rule?"
    answer: "It is a backup rule that consists of having 3 copies of the data, stored on 2 different media, 1 of them offline. The CNIL describes it as the state of the art for backups, and ANSSI recommends it to small and mid-sized businesses."
  - question: "How often should a business back up its data?"
    answer: "The frequency depends on the volume of data produced. ANSSI gives two examples: a craft business may choose a monthly backup of its invoices and customer file, and a service business a weekly or even daily backup. The CNIL mentions daily incremental backups and full backups at regular intervals."
  - question: "Is the cloud enough to back up business data?"
    answer: "No, not on its own. According to ANSSI, online backups are convenient but exposed to attacks such as ransomware, because they are connected to the network. They should be complemented by a disconnected backup, such as an external hard drive unplugged after each copy. Some cloud services offer disconnection guarantees, which must be explicitly subscribed to and checked."
  - question: "What should you do if ransomware encrypts your data?"
    answer: "ANSSI advises first disconnecting the device or network from the internet, not switching off or altering the affected machines, never paying the ransom and filing a complaint with the police. In France, the Cybermalveillance.gouv.fr platform provides advice and puts victims in touch with professionals. Data is then restored from an intact backup. If personal data has leaked, the CNIL must be notified."
readingTime: true
---

> **Key takeaways:**
> 1. **Business data backup** relies on the 3-2-1 rule, recommended by the French agencies ANSSI and CNIL: 3 copies, on 2 different media, 1 of them offline.
> 2. The frequency depends on the business: ANSSI mentions a monthly backup for a craft business, and a weekly or daily one for a service business that works mainly with digital data.
> 3. A cloud backup is not enough: because it is connected to the network, ransomware can reach it. It should be complemented by a disconnected copy kept at another location.
> 4. A backup that has never been tested guarantees nothing. Restores should be checked regularly, before they are needed.

## Why business data backup is essential

**Business data backup** means keeping recent copies of the files, databases and settings needed to operate, so they can be restored after an incident.

Data can be lost in many ways: disk failure, a stolen laptop, accidental deletion, fire, water damage or a cyberattack. The question is always the same: is there a usable copy, and how long does it take to get going again?

Ransomware has made the subject more urgent. This malicious software encrypts a company's files and demands a ransom. The ANSSI guide [Cybersecurity for small businesses in 13 questions](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf) (in French, version 2.5, November 2024) points out that, in this situation, only intact backups make it possible to restart quickly.

Backup is one measure among others. The basic habits that reduce the risk of an attack are covered in [Cybersecurity best practices for small businesses]({{< relref "small-business-cybersecurity-best-practices.md" >}}).

### Backup, synchronisation, archiving: three different things

| Method | What it does | What it does not do |
|---|---|---|
| Backup | Keeps dated copies that can be restored after an incident | Is not used for daily work |
| Synchronisation | Keeps the same folder up to date on several devices | Does not protect against mistakes: a deletion spreads everywhere, unless version history is enabled |
| Archiving | Keeps fixed documents for legal or historical reasons | Does not help restart the business |

A shared cloud folder is therefore a working tool, not a backup on its own.

## The 3-2-1 rule, the benchmark for ANSSI and the CNIL

The 3-2-1 rule fits in one sentence: 3 copies, on 2 different media, 1 of them offline. The CNIL calls it the state of the art for backups in its fact sheet [Security: backing up](https://www.cnil.fr/fr/securite-sauvegarder) (in French), dated 14 March 2024.

| Element | What it means | Example for a small business |
|---|---|---|
| 3 copies | The data exists in three places | The file server, an online backup, an external drive |
| 2 media | Two different technologies or locations | A cloud service and a hard drive |
| 1 offline | One copy disconnected from the network | The external drive, unplugged after each copy |

The CNIL adds a precaution: store at least one backup at a geographically separate site. A drive kept next to the server disappears with it in a fire or burglary.

### Why the offline copy matters most

Ransomware looks for everything that can be reached from the network, including backups. ANSSI explains that an attacker can access a connected backup, steal its content or encrypt it to make it unusable.

An external hard drive does the job, provided it is unplugged as soon as the copy is finished. It is still exposed to theft, damage and failure, which is why it does not replace the other copies.

## Which data to back up first

Backing up everything is not always possible or useful. Cybermalveillance.gouv.fr, the French public platform for victims of cyberattacks, suggests a simple question in its [10 best practices for backups](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/bonnes-pratiques/sauvegardes) (in French, updated on 14 September 2026): which data could not be recovered elsewhere if it were lost?

| Type of data | Examples |
|---|---|
| Business data | Customer file, quotes, invoices, contracts, know-how |
| Management data | Accounting, payroll, employee records |
| Technical data | Configuration of workstations, network and production tools |
| Software | Installation files, licences, configuration files |
| Website | Files, database, domain name access |

Technical data is often forgotten. Recovering an accounting file is pointless if the software that opens it, its licence and its settings are gone.

### The case of online software

Part of the data now sits with software vendors: CRM, invoicing, email, payroll. The vendor backs up its own service, but this does not always cover a deletion by an employee, a hacked account or the end of a contract. How these tools work is explained in [What is SaaS software?]({{< relref "what-is-saas-software.md" >}}).

Three checks are needed for each tool: how long deleted data can be recovered, whether data can be exported, and in what format. A regular export of the most important data completes the backup. For a website, included backups are among the criteria compared in [What is the best web hosting for a business?]({{< relref "best-web-hosting-business.md" >}}).

## How often to back up

The right question is this: how many days of work can the business afford to lose? The answer gives the maximum interval between two backups.

| Situation | Frequency mentioned by official sources |
|---|---|
| Craft business, invoices and customer file | Monthly (ANSSI example) |
| Service business working mainly with digital data | Weekly or even daily (ANSSI example) |
| Technical data | Monthly (ANSSI example) |
| Organisation processing personal data | Daily incremental and full at regular intervals (CNIL) |

These frequencies are starting points. An online shop or a firm that edits its files all day should back up at least once a day.

### Full, incremental or differential

- **Full**: a copy of all the data. Simple to restore, but slow and large.
- **Incremental**: a copy of what has changed since the last backup. Fast and light, but the restore needs the whole chain.
- **Differential**: a copy of what has changed since the last full backup. A compromise between the two.

Most backup software schedules these copies automatically. A backup that relies on someone's memory ends up being forgotten.

## Cloud, external drive or server: which medium to choose

| Medium | Advantage | Limitation |
|---|---|---|
| Online backup service | Automatic, off-site | Connected to the network, depends on bandwidth and provider |
| External hard drive | Inexpensive, can be disconnected | Manual handling, risk of theft or failure |
| Network storage server (NAS) | Fast, centralised | Connected to the network and located on the premises |

ANSSI advises combining online and disconnected backups. For a small business, an online service plus two external drives used in rotation, one of them kept off the premises, meets the 3-2-1 rule.

Some cloud services offer an isolated copy, equivalent to a disconnection. According to ANSSI, this guarantee must be explicitly subscribed to and its effectiveness checked.

### Encrypting backups

A backup contains the same sensitive information as the original. ANSSI recommends encrypting data before backing it up, including in the cloud, and deciding who holds the keys. A lost key makes the backup unusable: it should be kept separately, for example in a digital vault, a feature covered in [What is the best password manager for business?]({{< relref "best-business-password-manager.md" >}}).

The GDPR also applies to copies. The CNIL asks organisations to protect backups at the same level as their servers, and to have a contract with any provider that hosts them.

## Setting up backups in 7 steps

1. **Take stock** of devices, online software and data essential to the business.
2. **Set the acceptable loss** for each type of data, in hours or days.
3. **Choose two media**, one of them disconnected, and a storage location off the premises.
4. **Automate** the online backup and put the external drive copy in the calendar.
5. **Encrypt** the copies and keep the keys separately.
6. **Appoint a person in charge** and a deputy, with a written procedure.
7. **Test restores** regularly, and record the date and result.

### How to test a restore

A simple test is to restore a few randomly chosen files on another computer, then open them. A more complete test is to get a whole piece of software running again, such as invoicing, and measure how long it takes.

Among the mistakes to avoid, the CNIL mentions finding out that a backup is unusable on the day it is needed.

## What to do after an attack or data loss

The ANSSI guide sets out the first steps after a cyberattack.

1. **Disconnect** the device or network from the internet.
2. **Do not switch off or alter** the affected machines, which are useful to investigators.
3. **Never pay** the ransom.
4. **Record** each action with the time, date and person.
5. **Get help**, in France through the Cybermalveillance.gouv.fr platform, and file a complaint.
6. **Notify** the data protection authority if personal data has leaked.

The restore comes next, on clean machines and from a copy made before the attack. Many attacks start with a malicious email: the warning signs are covered in [How can a business spot and avoid phishing?]({{< relref "spot-avoid-phishing-business.md" >}}).

### Mistakes to avoid

- **Leaving the backup drive plugged in** all the time.
- **Keeping every copy in the same place** as the original data.
- **Confusing synchronisation with backup.**
- **Forgetting online software** and technical settings.
- **Never testing** the restore.

## Frequently asked questions

<details>
<summary>How should a business back up its data?</summary>

ANSSI, the French cybersecurity agency, recommends identifying the data that is essential to the business, setting a frequency suited to the volume produced, combining an online backup with a disconnected one, then testing restores regularly. The benchmark is the 3-2-1 rule: 3 copies, on 2 different media, 1 of them offline. The CNIL, the French data protection authority, also advises keeping at least one backup at a geographically separate site.

</details>

<details>
<summary>What is the 3-2-1 backup rule?</summary>

It is a backup rule that consists of having 3 copies of the data, stored on 2 different media, 1 of them offline. The CNIL describes it as the state of the art for backups, and ANSSI recommends it to small and mid-sized businesses.

</details>

<details>
<summary>How often should a business back up its data?</summary>

The frequency depends on the volume of data produced. ANSSI gives two examples: a craft business may choose a monthly backup of its invoices and customer file, and a service business a weekly or even daily backup. The CNIL mentions daily incremental backups and full backups at regular intervals.

</details>

<details>
<summary>Is the cloud enough to back up business data?</summary>

No, not on its own. According to ANSSI, online backups are convenient but exposed to attacks such as ransomware, because they are connected to the network. They should be complemented by a disconnected backup, such as an external hard drive unplugged after each copy. Some cloud services offer disconnection guarantees, which must be explicitly subscribed to and checked.

</details>

<details>
<summary>What should you do if ransomware encrypts your data?</summary>

ANSSI advises first disconnecting the device or network from the internet, not switching off or altering the affected machines, never paying the ransom and filing a complaint with the police. In France, the Cybermalveillance.gouv.fr platform provides advice and puts victims in touch with professionals. Data is then restored from an intact backup. If personal data has leaked, the CNIL must be notified.

</details>
