---
title: "How to use ChatGPT at work and comply with GDPR?"
translationKey: "chatgpt-at-work-gdpr"
date: 2026-12-01T08:00:00+01:00
lastmod: 2026-12-28T14:10:00+01:00
description: "ChatGPT at work and GDPR: data never to enter, settings, Business plans, internal AI policy and the French CNIL's recommendations."
categories: ["AI and Automation"]
tags: ["ChatGPT", "GDPR", "generative AI", "CNIL", "personal data"]
author: "thomas-durand"
image: "/images/blog/chatgpt-entreprise-rgpd.jpg"
imageAlt: "Smartphone showing the ChatGPT home screen, standing in front of a laptop on a stand"
imageCredit: "Photo: Tim Witzdam, Unsplash (cropped)"
faq:
  - question: "How to use ChatGPT at work and comply with GDPR?"
    answer: "First, never enter personal data or confidential information into a consumer ChatGPT account. Next, choose a suitable plan: according to OpenAI (pages checked on 30 November 2026), data from ChatGPT Business, Enterprise, Edu and the API is not used to train models by default, whereas data sharing is on by default for personal Free, Plus and Pro accounts. Finally, the French data protection authority (CNIL) recommends an internal policy listing allowed and forbidden uses, user training, involving the DPO and, where relevant, a data protection impact assessment."
  - question: "Can you put personal data into ChatGPT?"
    answer: "On a consumer service, the CNIL recommends never sharing confidential information such as personal data or trade secrets. With a business plan covered by a contract, using personal data is still subject to GDPR: it needs a specific purpose, a legal basis, data minimisation and a contract with the provider. The safest rule is to anonymise text or remove names and identifiers before entering it."
  - question: "How do you stop ChatGPT from using your conversations to train its models?"
    answer: "On a personal account, turn off the \"Improve the model for everyone\" setting under Settings, Data controls. Temporary Chats are not used for training and may be kept for up to 30 days for safety purposes. According to OpenAI, data from ChatGPT Business, Enterprise and Edu is excluded from training by default."
  - question: "Is ChatGPT GDPR compliant?"
    answer: "Compliance does not depend on the tool alone but on how the business uses it. OpenAI states that, for users in the European Economic Area, the controller for its consumer services is OpenAI Ireland Limited, supervised by the Irish Data Protection Commission, and that data is processed outside Europe, including in the United States. The business using it remains responsible for what its staff enter and must set rules for that use."
  - question: "Do businesses have to train staff on AI?"
    answer: "It must at least take measures to that end. Article 4 of the EU AI Act has applied since 2 February 2025: providers and deployers of AI systems, which includes a business that has its staff use an AI tool, must take measures to support the AI literacy of their staff. Since it was amended in July 2026, the text specifies that it does not require a guaranteed level for each individual. The CNIL also recommends training and raising awareness among users before giving them access."
readingTime: true
---

> **In short:**
> 1. According to the French data protection authority (CNIL), no personal data or confidential information should be entered into a consumer generative AI service, and accounts created with personal email addresses should be avoided.
> 2. According to OpenAI (pages checked on 30 November 2026), conversations from Free, Plus and Pro accounts may be used to train models by default, while data from ChatGPT Business, Enterprise, Edu and the API is excluded by default.
> 3. For European users of the consumer services, the controller is OpenAI Ireland Limited, and data is processed outside Europe, including in the United States.
> 4. The CNIL recommends an internal policy, user training, involving the DPO and an impact assessment where needed. Since 2 February 2025, the EU AI Act also requires measures to support AI literacy among staff.

## Why using ChatGPT at work raises a GDPR question

Using **ChatGPT at work** means sending text, files or images to an online service run by OpenAI. As soon as that content includes a customer's name, a candidate's email or an employee's figures, it is processing of **personal data** under the **GDPR**, and the business is responsible for it.

The risk does not come only from the tool. It mostly comes from what employees paste into it: a contract to summarise, a payroll table to reformat, a customer complaint to handle. Without clear rules, this information leaves the business without anyone deciding it should.

ChatGPT is SaaS software: it runs on the vendor's servers, not the company's. The points to watch with this model are covered in the article [what is SaaS software]({{< relref "what-is-saas-software.md" >}}).

### What the CNIL says about generative AI

On 18 July 2024, the CNIL published [questions and answers on using a generative AI system](https://www.cnil.fr/fr/les-questions-reponses-de-la-cnil-sur-lutilisation-dun-systeme-dia-generative) (in French), summarised in an article titled ["How to deploy generative AI?"](https://www.cnil.fr/fr/comment-deployer-une-ia-generative-la-cnil-apporte-de-premieres-precisions). These pages are a reference for organisations that want to set rules for their use of these tools.

Their starting principle: begin with a concrete need and assess the risks. An assistant that helps draft text carries less risk than a tool that helps make decisions about customers or candidates.

## What data should never be entered into ChatGPT

For a consumer generative AI service, the CNIL recommends never sharing confidential information, whether **personal data** or trade secrets. It also advises against accounts created with personal email addresses.

In practice, an internal policy can forbid entering the following:

- **Identification data**: names, addresses, phone numbers and emails of customers, prospects or employees.
- **HR data**: payslips, performance reviews, sick leave, applications and CVs.
- **Special category data under GDPR**: health, political opinions, religious beliefs, trade union membership.
- **Trade secrets**: contracts, commercial offers, unpublished financial figures, proprietary source code.
- **Access and security**: passwords, API keys, server configurations.

The simplest rule is to anonymise before entering anything: replace names with roles ("the customer", "employee A") and remove identifiers. The resulting text is still usable for rewording or summarising.

### Accounts and passwords, a separate risk

A ChatGPT account holds the history of every conversation. A reused password, or one stolen through phishing, therefore gives access to everything entered in it. The right habits are explained in the guide on how a business can [spot and avoid phishing]({{< relref "spot-avoid-phishing-business.md" >}}), and a [password manager for business]({{< relref "best-business-password-manager.md" >}}) helps give each tool a unique password.

## Personal accounts or business plans: what changes for data

OpenAI separates personal workspaces (Free, Plus, Pro) from plans for organisations (Business, Enterprise, Edu) and the API. The information below comes from OpenAI pages checked on 30 November 2026: its [help page on data controls](https://help.openai.com/en/articles/8983130-how-does-chatgpt-use-my-data), its [business data page](https://openai.com/business-data/) and its [EU privacy policy](https://openai.com/policies/eu-privacy-policy/) (updated on 24 August 2026).

| Point checked | Personal accounts (Free, Plus, Pro) | ChatGPT Business | ChatGPT Enterprise and Edu |
|---|---|---|---|
| Conversations used for training | On by default, can be turned off | Excluded by default | Excluded by default |
| Data Processing Addendum (DPA) | Not mentioned | OpenAI says it supports customers in signing a DPA, without stating which plans | Same |
| Data stored in Europe | Not offered | Not listed among eligible plans | Offered to eligible customers |
| Encryption stated by OpenAI | Not detailed on the help page | AES-256 at rest, TLS 1.2 or higher in transit | AES-256 at rest, TLS 1.2 or higher in transit |
| Conversation visibility | User only | Each member has their own history, other members do not see it automatically | Not detailed on the pages checked |

For its business plans, OpenAI also lists SOC 2 Type 2 and ISO/IEC 27001, 27017, 27018 and 27701. This information changes over time: the vendor's pages are the reference at the time of purchase.

### Turning off training on a personal account

On a Free, Plus or Pro account, OpenAI's help page states that data sharing is on by default. It can be turned off in Settings, under Data controls, with the setting called "Improve the model for everyone".

Two details matter. First, turning this setting off does not delete conversations already saved. Second, giving a thumbs up or thumbs down may lead to the whole related conversation being used for training.

Temporary Chats are not used to improve the models. They may be kept for up to 30 days for safety purposes and are then deleted.

### Where European users' data is processed

OpenAI's EU privacy policy names OpenAI Ireland Limited, in Dublin, as the controller for users in the European Economic Area and Switzerland. The lead supervisory authority is the Irish Data Protection Commission.

The same page states that data is processed on servers outside the European Economic Area, including in the United States, relying on European Commission adequacy decisions or standard contractual clauses. The CNIL points out that the business using the tool must put safeguards in place when data may leave the European Union.

## Writing an internal policy for generative AI use

The CNIL recommends setting rules for **generative AI** use through internal policies or charters that clearly list allowed and forbidden uses. For a small business, this is the most effective measure, because it speaks directly to the people who enter the data.

| Policy section | What to include |
|---|---|
| Approved tools | List of approved services and plans (for example a company ChatGPT Business workspace), no personal accounts for work use |
| Allowed uses | Rewording, translation, summaries of public documents, drafting help, drafts of non-sensitive code |
| Forbidden uses | Decisions about people (hiring, rating, sanctions), entering personal or confidential data |
| Checking | Mandatory human review, fact and source checks, no copying output as is |
| Transparency | Disclosing AI use when content is published or sent to a customer, if the business decides to |
| Contact | Person to alert in case of an error or accidental data entry (DPO, IT lead) |

The CNIL also suggests preparing prompt templates for common uses. They prevent everyone from improvising and adding unnecessary information.

### Always checking the answers

The CNIL asks users to check answers for accuracy, plagiarism risks and bias, and never to reproduce AI output as is. It also warns about automation bias, the tendency to trust the machine without checking.

## GDPR and AI Act obligations to check before rollout

The **GDPR** applies as soon as personal data passes through the tool. Several principles of the regulation are directly involved.

- **Data minimisation (Article 5)**: only process the data needed for the purpose. For a writing assistant, this often means no personal data at all.
- **Contract with the provider (Article 28)**: when the provider acts as a processor, a contract must govern the processing. The CNIL mentions this processor contract for cloud deployments.
- **Impact assessment (Article 35)**: the CNIL recommends, where relevant, carrying out a data protection impact assessment (DPIA), especially for high-risk uses.
- **Transfers outside the European Union (Chapter V)**: they must rely on a safeguard provided for by the regulation.

### Involving the DPO and the security lead

The CNIL recommends involving the data protection officer (DPO), working with the information security lead. It also advises setting up a contact point to report problems and running regular checks. Basic security measures still apply, as the [cybersecurity best practices for small businesses]({{< relref "small-business-cybersecurity-best-practices.md" >}}) explain.

### Training staff: what the AI Act requires

The EU Artificial Intelligence Act (AI Act, Regulation 2024/1689) entered into force on 1 August 2024. Its Article 4 has applied since 2 February 2025 and was amended in July 2026. Under the [version in force](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4), consulted on 28 December 2026, providers and deployers of AI systems must take measures to support the development of AI literacy among their staff. They are not required to guarantee a specific level for each individual.

A business that gives its teams access to ChatGPT must therefore take measures to that end. The most direct one is to train them on how it works and its limits. The CNIL takes the same view and mentions, for example, mandatory training before access is granted.

## A 7-step method to roll out ChatGPT in a small business

1. **List real needs**: writing, translation, summaries, support. Rule out from the start any use involving decisions about people.
2. **Choose the plan** based on the data involved: a business workspace whose data is excluded from training by default, rather than personal accounts.
3. **Read and sign the provider's contract documents**, including the Data Processing Addendum, and check where data is stored.
4. **Write the internal policy** with allowed uses, forbidden uses and data never to enter.
5. **Train users** before giving them access, in line with Article 4 of the AI Act.
6. **Involve the DPO** and carry out an impact assessment if the use calls for one.
7. **Review usage regularly** and update the policy when the tool or its terms change.

Once this framework is in place, ChatGPT can be connected to other tools to [automate repetitive tasks]({{< relref "automate-repetitive-tasks.md" >}}). The same rules then apply to the data flowing through these automations, as the [Zapier vs Make vs n8n]({{< relref "zapier-vs-make-vs-n8n.md" >}}) comparison shows.

## Frequently asked questions

<details>
<summary>How to use ChatGPT at work and comply with GDPR?</summary>

First, never enter personal data or confidential information into a consumer ChatGPT account. Next, choose a suitable plan: according to OpenAI (pages checked on 30 November 2026), data from ChatGPT Business, Enterprise, Edu and the API is not used to train models by default, whereas data sharing is on by default for personal Free, Plus and Pro accounts. Finally, the French data protection authority (CNIL) recommends an internal policy listing allowed and forbidden uses, user training, involving the DPO and, where relevant, a data protection impact assessment.

</details>

<details>
<summary>Can you put personal data into ChatGPT?</summary>

On a consumer service, the CNIL recommends never sharing confidential information such as personal data or trade secrets. With a business plan covered by a contract, using personal data is still subject to GDPR: it needs a specific purpose, a legal basis, data minimisation and a contract with the provider. The safest rule is to anonymise text or remove names and identifiers before entering it.

</details>

<details>
<summary>How do you stop ChatGPT from using your conversations to train its models?</summary>

On a personal account, turn off the "Improve the model for everyone" setting under Settings, Data controls. Temporary Chats are not used for training and may be kept for up to 30 days for safety purposes. According to OpenAI, data from ChatGPT Business, Enterprise and Edu is excluded from training by default.

</details>

<details>
<summary>Is ChatGPT GDPR compliant?</summary>

Compliance does not depend on the tool alone but on how the business uses it. OpenAI states that, for users in the European Economic Area, the controller for its consumer services is OpenAI Ireland Limited, supervised by the Irish Data Protection Commission, and that data is processed outside Europe, including in the United States. The business using it remains responsible for what its staff enter and must set rules for that use.

</details>

<details>
<summary>Do businesses have to train staff on AI?</summary>

It must at least take measures to that end. Article 4 of the EU AI Act has applied since 2 February 2025: providers and deployers of AI systems, which includes a business that has its staff use an AI tool, must take measures to support the AI literacy of their staff. Since it was amended in July 2026, the text specifies that it does not require a guaranteed level for each individual. The CNIL also recommends training and raising awareness among users before giving them access.

</details>
