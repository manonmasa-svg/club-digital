---
title: "How do you send B2B cold emails and comply with the GDPR?"
translationKey: "b2b-cold-email-gdpr"
date: 2026-12-14T08:00:00+01:00
lastmod: 2026-12-14T08:00:00+01:00
description: "B2B cold email and GDPR in France: CNIL rules, prospect lists, mandatory information, sender settings and a step-by-step method."
categories: ["CRM and Marketing"]
tags: ["cold email", "B2B", "GDPR", "CNIL", "sales prospecting", "deliverability"]
author: "thomas-durand"
image: "/images/blog/prospection-email-b2b.jpg"
imageAlt: "Open laptop on a wooden desk next to a smartphone, a cup of coffee and a pair of glasses"
imageCredit: "Photo: Salah Ait Mokhtar, Unsplash (cropped)"
faq:
  - question: "How do you send B2B cold emails and comply with the GDPR?"
    answer: "In France, according to the CNIL, cold emailing professionals is allowed without prior consent if the message relates to the person's job, if they are informed about how their data is used and if they can object simply and free of charge. Every message must identify the sender and offer a simple way to refuse further emails. Prospect data can be kept for three years from collection or from the last contact initiated by the prospect."
  - question: "Do you need consent to send a cold email to a professional?"
    answer: "In principle, not in France. The CNIL states that prospecting between professionals can rely on legitimate interest when the message relates to the recipient's profession. They must be informed and able to object. For consumers, prior consent is the rule, unless they are already customers and the offer covers similar products or services. Rules vary in other European countries."
  - question: "How long can you keep a prospect's data?"
    answer: "The CNIL recommends a maximum of three years from collection or from the last contact initiated by the prospect, such as a click on a link in an email. After that, the company can ask whether they want to keep receiving messages. Information used to honour an objection should be kept for at least three years."
  - question: "Can you email a generic address such as contact@ or info@?"
    answer: "Yes. The CNIL specifies that generic business addresses, such as info@, contact@ or orders@ followed by the company name, are not subject to the information and objection principles, because they relate to legal entities rather than individuals."
  - question: "How do you keep cold emails out of spam?"
    answer: "Google's sender guidelines require SPF or DKIM authentication, a TLS connection and a spam rate below 0.10%, never reaching 0.30%. Above 5,000 messages a day to Gmail accounts, senders need SPF, DKIM and DMARC, plus one-click unsubscribe for marketing messages."
readingTime: true
---

> **Key takeaways:**
> 1. According to the CNIL, the French data protection authority (page dated 10 June 2026), **B2B cold email** is allowed without prior consent if the message relates to the recipient's job, if they are informed and if they can object simply and free of charge.
> 2. When data comes from a third party or the internet, the person must be informed at first contact and within one month at the latest, including the source of the data. A prospect can be kept for three years from collection or from their last contact.
> 3. Every message must identify the sender and let the recipient refuse further emails. Generic addresses such as contact@ or info@ are not covered by these rules.
> 4. On the technical side, Google requires SPF or DKIM from all senders, a spam rate below 0.10%, and SPF, DKIM and DMARC above 5,000 messages a day to Gmail.

## B2B cold email: what the GDPR allows in France

**B2B cold email** means writing to a professional who is not yet a customer to offer a product or service. It almost always involves personal data: an address such as firstname.lastname@company.com identifies a person, so the GDPR applies.

Contrary to a common belief, the practice is not banned. The CNIL sets out two regimes depending on the recipient, on its page about [commercial prospecting by email](https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique-sms-mms-et-automate-dappel) (in French), dated 10 June 2026 and consulted on 13 December 2026.

| Recipient | Rule according to the CNIL |
|---|---|
| Professional (B2B) | No prior consent, if the person is informed and can object, and if the message relates to their profession |
| Consumer (B2C) | Prior consent that is freely given, specific, informed and unambiguous, with no pre-ticked box |
| Existing consumer customer | No new consent for similar products or services from the same company, with information and the right to object |
| Generic address (info@, contact@, orders@) | Not subject to these principles |

### The link with the recipient's job is the key condition

Prospecting between professionals can rely on the company's legitimate interest, provided the message relates to the profession of the person contacted.

Offering payroll software to a human resources manager meets this condition. Offering a holiday or a personal investment to the same work address does not: the message then targets the private individual, and consent is required again.

### A French framework, to be checked for other countries

These are the rules applied in France. The regime for business cold email varies from one European country to another, so an international campaign needs a country-by-country check.

## Building a compliant prospect list

Compliance starts with the list. Three sources are the most common, each with its own precautions.

| Source of the list | Point to watch |
|---|---|
| Contacts collected directly (trade show, form, business card) | Inform the person at the time of collection |
| Data found online (websites, directories, social networks) | Check the site's terms of use, inform at first contact, state the source |
| Purchased or rented list | Check the origin of the data and the rights granted, inform people within one month |

### Data found online is not free to use

Public data is still personal data. On an [April 2020 page about reusing data accessible online](https://www.cnil.fr/fr/la-reutilisation-des-donnees-publiquement-accessibles-en-ligne-des-fins-de-demarchage-commercial) (in French), the CNIL points out that scraping is not allowed when a site's terms of use prohibit it for commercial purposes.

The same page requires consent for electronic prospecting based on public data. Its examples concern private individuals, such as people posting classified ads. For professionals, the June 2026 page refers to information and the right to object. If in doubt, advice from a data protection officer or a lawyer is recommended.

Prospecting tools often come with their own contact database. The company sending the messages remains responsible for how it uses that data. The main tools and their databases are covered in the comparison [What is the best sales prospecting tool?]({{< relref "best-sales-prospecting-tool.md" >}}).

### How long to keep a prospect

The CNIL recommends keeping prospect data for [three years from collection or from the last contact initiated by the prospect](https://www.cnil.fr/fr/questions-reponses-sur-les-referentiels-relatifs-la-gestion-des-activites-commerciales-et-des) (in French), such as a click on a link in an email. This period comes from a reference framework: a company may depart from it if it can justify its choice.

People who have objected must stay on a suppression list. The CNIL recommends keeping this information for at least three years, solely to honour the objection.

These dates are easier to track in a CRM than in a spreadsheet. The role of this tool is explained in the guide [CRM: definition, features and business uses]({{< relref "what-is-a-crm.md" >}}).

## What a cold email must contain

According to the CNIL, every message must include two elements: the identity of the organisation sending it and a simple way to refuse further messages.

When the data was not collected from the person directly, the information must be more complete. It is provided as soon as possible, notably at first contact, and within one month at the latest.

| Information to provide | Example |
|---|---|
| Identity and contact details of the organisation | Company name, address, contact |
| Purpose | Commercial prospecting |
| Legal basis | Legitimate interest |
| Categories of data and source | Name, job title, work email, found on the company's website |
| Retention period | Three years after the last contact |
| Rights of the person | Objection, access, erasure, complaint to the CNIL |

In practice, the email contains a short sentence with the source of the data and the way to object, then a link to a privacy policy that covers the rest.

### An example of a cold email

> **Subject:** Payroll for your Nantes team
>
> Hello [First name],
>
> Your company is hiring for three positions this month. [Company] helps small businesses in your sector prepare payroll without re-entering absences.
>
> Would you be available for a 15-minute call next week?
>
> [Name, job title, company, address]
>
> Your work address was found on your company's website. To stop receiving messages, simply reply "stop" or click here. [Privacy policy]

This example is fictional. It shows the four useful elements: a specific reason for writing, a link with the recipient's job, a simple request, and the required information.

## Setting up the domain to stay out of spam

A compliant message that is poorly authenticated will not arrive. [Google's sender guidelines](https://support.google.com/a/answer/81126?hl=en), consulted on 13 December 2026 in their French version, set requirements for all emails sent to Gmail since 1 February 2024.

| Google requirement | All senders | More than 5,000 messages a day to Gmail |
|---|---|---|
| Authentication | SPF or DKIM | SPF, DKIM and DMARC |
| TLS connection | Yes | Yes |
| Spam rate | Below 0.10%, never reaching 0.30% | Below 0.10%, never reaching 0.30% |
| One-click unsubscribe | Not required | Required for marketing messages |

These settings are made in the domain name's DNS zone. Their role and setup are covered in the guide [How do you create a professional email address?]({{< relref "create-professional-email-address.md" >}}).

Three habits also limit the risk: sending small volumes, increasing gradually, and removing bounced addresses after each campaign. Some companies use a secondary domain for prospecting, to protect the reputation of their main domain.

### Prospecting tool or email marketing tool

The two families of tools have different uses. A prospecting tool sends individual sequences to cold contacts. An email marketing tool sends newsletters to subscribers, and its terms of use sometimes prohibit lists without consent: this should be checked before sending. The options are compared in [What is the best email marketing tool for a small business?]({{< relref "best-email-marketing-tool-small-business.md" >}}).

## A 7-step method for B2B cold email

1. **Define the target**: sector, company size, recipient's role. The more precise the target, the clearer the link with the person's job.
2. **Build a short list** and record the source and collection date of each contact.
3. **Document the legitimate interest**: objective, data used, safeguards for the people contacted.
4. **Configure the domain** with SPF, DKIM and DMARC before the first email.
5. **Write a short, personalised message** with the sender's identity, the source of the data and a way to object.
6. **Follow up in moderation** and stop as soon as the person replies or objects.
7. **Update the list**: objections in the suppression list, replies in the CRM, removal of contacts that are too old.

For step 7, CRMs suited to small organisations are compared in [What is the best CRM for a small business?]({{< relref "best-crm-small-business.md" >}}).

An AI assistant can help write the messages, but pasting a prospect list into it means sending personal data to a third party. The precautions to take are described in [How to use ChatGPT at work and comply with GDPR?]({{< relref "chatgpt-at-work-gdpr.md" >}}).

### Mistakes to avoid

- **Buying a list without checking its origin.** On a [December 2022 page about the sale of customer files](https://www.cnil.fr/fr/vente-de-fichiers-clients-la-cnil-rappelle-les-regles) (in French), the CNIL points out that the buyer must inform people, state the source and be able to prove their consent to electronic prospecting.
- **Hiding the way to object** or asking people to log in to unsubscribe.
- **Contacting someone who has said no**, for lack of a suppression list shared between sales reps.
- **Writing to a work address with a personal offer** unrelated to the person's role.

## Frequently asked questions

<details>
<summary>How do you send B2B cold emails and comply with the GDPR?</summary>

In France, according to the CNIL, cold emailing professionals is allowed without prior consent if the message relates to the person's job, if they are informed about how their data is used and if they can object simply and free of charge. Every message must identify the sender and offer a simple way to refuse further emails. Prospect data can be kept for three years from collection or from the last contact initiated by the prospect.

</details>

<details>
<summary>Do you need consent to send a cold email to a professional?</summary>

In principle, not in France. The CNIL states that prospecting between professionals can rely on legitimate interest when the message relates to the recipient's profession. They must be informed and able to object. For consumers, prior consent is the rule, unless they are already customers and the offer covers similar products or services. Rules vary in other European countries.

</details>

<details>
<summary>How long can you keep a prospect's data?</summary>

The CNIL recommends a maximum of three years from collection or from the last contact initiated by the prospect, such as a click on a link in an email. After that, the company can ask whether they want to keep receiving messages. Information used to honour an objection should be kept for at least three years.

</details>

<details>
<summary>Can you email a generic address such as contact@ or info@?</summary>

Yes. The CNIL specifies that generic business addresses, such as info@, contact@ or orders@ followed by the company name, are not subject to the information and objection principles, because they relate to legal entities rather than individuals.

</details>

<details>
<summary>How do you keep cold emails out of spam?</summary>

Google's sender guidelines require SPF or DKIM authentication, a TLS connection and a spam rate below 0.10%, never reaching 0.30%. Above 5,000 messages a day to Gmail accounts, senders need SPF, DKIM and DMARC, plus one-click unsubscribe for marketing messages.

</details>
