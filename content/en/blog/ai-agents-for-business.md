---
title: "What is an AI agent and how do businesses use it?"
translationKey: "ai-agent-business"
date: 2026-12-28T14:00:00+01:00
lastmod: 2026-12-28T14:00:00+01:00
description: "AI agents for business: definition, difference from a chatbot, practical uses, security and GDPR risks, and a 7-step method to get started."
categories: ["AI and Automation"]
tags: ["AI agent", "agentic AI", "automation", "cybersecurity", "GDPR"]
author: "thomas-durand"
image: "/images/blog/agent-ia-entreprise.jpg"
imageAlt: "Two colleagues looking at a laptop screen together in an open-plan office"
imageCredit: "Photo: Vitaly Gariev, Unsplash (cropped)"
faq:
  - question: "What is an AI agent and how do businesses use it?"
    answer: "An AI agent is software, often built around a generative AI model, that can act on other tools: read a database, edit a record, send a message. Businesses use it to carry out the steps of a task from a stated goal, such as sorting customer requests, drafting replies or matching documents. According to the CNIL, the French data protection authority, its level of autonomy varies. ANSSI, the French cybersecurity agency, recommends sorting its actions into three categories: autonomous execution, mandatory human approval and forbidden action."
  - question: "What is the difference between an AI agent and a chatbot?"
    answer: "A chatbot or conversational assistant answers a question with text, which the user then acts on. An AI agent can also carry out actions in the applications it is connected to. This ability to act explains both its appeal and its risks: a mistake no longer produces just a bad answer, it can change or delete data."
  - question: "Are AI agents GDPR compliant?"
    answer: "No agent is compliant by nature, because compliance depends on how it is used. The note published on 20 July 2026 by the CNIL and the French AI and Digital Council states that agentic AI remains fully subject to the GDPR: defined purpose, data limited to what is necessary, retention periods and individual rights. Article 22 also governs fully automated decisions that have a legal effect or significantly affect a person."
  - question: "What are the risks of AI agents for a business?"
    answer: "CERT-FR, the French government's cyber incident response team, lists sensitive data leaks, excessive access rights, passwords shared with the agent and destructive actions. An agent can also be manipulated by a booby-trapped text hidden in an email or a document, known as prompt injection. The main safeguards are rights limited to what is strictly needed, human approval of critical actions, an action log and an emergency stop."
  - question: "Which task should a business start with?"
    answer: "A good first task is frequent, reversible, easy to check and free of sensitive data: sorting incoming requests, preparing meeting notes or suggesting draft replies. The agent proposes and a person approves. ANSSI advises extending autonomy only after checking that security measures and incident procedures work."
readingTime: true
---

> **Key takeaways:**
> 1. An **AI agent** does more than answer: it can act on applications, databases or a workstation, with a level of autonomy that varies, according to the CNIL, the French data protection authority.
> 2. In 2025, 18% of French businesses with 10 or more employees reported using at least one AI technology, up from 6% in 2023, according to Insee, the French statistics office. This figure covers AI in general, not agents alone.
> 3. ANSSI, the French cybersecurity agency, recommends placing each action of an agent in one of three categories: autonomous execution, mandatory human approval or forbidden action.
> 4. The best starting point is a frequent, reversible task without sensitive data, where the agent proposes and a person approves.

**AI agents for business** are presented by many software vendors as the step after the conversational assistant. Yet the term covers very different realities, from a simple answering bot to a system able to change data without human input. This article explains what an AI agent is, what it can do and which limits to set before giving it access to company tools. The official sources cited were consulted on 28 December 2026.

## AI agent: definition and how it works

There is no single, universal definition of an AI agent. The CNIL offers one in its [glossary entry on agentic AI](https://www.cnil.fr/fr/definition/ia-agentique) (in French): **AI agents** often consist of a generative AI model able to act on a defined environment and change its state, with varying levels of autonomy. That environment can be an application, a database or a workstation.

**Agentic AI** refers to a set of systems based on the coordination of several agents. An orchestrator agent receives the request in plain language, then shares the work between specialised agents.

### The four components of an AI agent

An AI agent generally combines four elements:

- **An AI model**, which interprets the request and chooses the next step.
- **Tools and connectors**, which give access to email, the CRM, the calendar or a business application.
- **A memory**, which keeps the context of the task and sometimes past exchanges.
- **Rules and rights**, which set what the agent can do alone, with approval or not at all.

This last element matters most to a business. Two agents built on the same model carry very different risks if one reads a database and the other can change it.

## AI agent, assistant or automation: the differences

Three families of tools are often confused. The difference comes down to two questions: who decides the steps, and can the tool act?

| Criterion | Classic automation | AI assistant | AI agent |
|---|---|---|---|
| Who sets the steps | A person, in advance | The user, message by message | The agent, from a goal |
| Ability to act | Yes, following fixed rules | Limited, it mainly produces content | Yes, in connected tools |
| Predictable result | Yes, with identical data | Variable | Variable |
| Suited to | Stable, repetitive tasks | Writing, summaries, research | Tasks with changing steps |
| Main risk | Poorly designed rule | Wrong answer | Unwanted action |

In practice the boundaries blur, because assistants and automation platforms now include agent features. The commercial name therefore matters less than the list of actions actually allowed.

### When classic automation is enough

An AI agent is not always the right answer. When the steps are known and do not change, choosing to [automate repetitive tasks]({{< relref "automate-repetitive-tasks.md" >}}) with fixed rules remains more predictable and easier to control. The [Zapier vs Make vs n8n]({{< relref "zapier-vs-make-vs-n8n.md" >}}) comparison covers three tools of this kind.

An agent becomes useful when the task requires interpreting content or choosing between several paths, for example when a customer request is written freely.

## How businesses use AI agents

Public statistics measure the use of AI in general, without isolating agents. They still give an idea of the areas involved. According to the [Insee survey published on 21 July 2026](https://www.insee.fr/fr/statistiques/9025878) (in French), 18% of businesses with 10 or more employees in France reported using at least one AI technology in 2025, up from 10% in 2024.

The gap by company size is wide:

- **10 to 49 employees**: 15% of businesses
- **50 to 249 employees**: 31%
- **250 employees or more**: 58%

Among businesses using AI, 73% say they want to optimise costs, which includes saving time and automating repetitive tasks. In addition, 80% rely on ready-to-use commercial software or systems.

### Examples of uses by department

The following examples illustrate possible tasks, with a cautious split of roles between the agent and the team.

| Department | What the agent can prepare | What a person still approves |
|---|---|---|
| Customer support | Sorting requests, draft replies, searching the help centre | Refund, goodwill gesture, sensitive case |
| Sales | Summary before a meeting, suggested record update | Sending a quote, granting a discount |
| Accounting | Matching documents, flagging anomalies | Payment, approving an entry |
| IT | Qualifying an incident, finding a procedure | Changing access rights, production release |
| Administration | Meeting notes, filing documents | External distribution, deleting files |

Customer support is one of the areas where these features are already on offer. Our comparison of [customer support software]({{< relref "best-customer-support-software.md" >}}) shows that billing differs from one vendor to another: per resolution, per session or through credits. This pricing model is worth checking before any commitment.

## AI agent risks according to ANSSI and CERT-FR

An assistant that gets it wrong produces a poor text. An agent that gets it wrong can send a message, change a database or delete files. ANSSI sums up the problem in its guide on [securing an agentic AI system](https://messervices.cyber.gouv.fr/documents-guides/anssi_essentiels_ia-agentique_v1.0.pdf) (in French), dated October 2026: an agent can make mistakes, be manipulated or dangerously combine operations that are each allowed.

### Prompt injection, a weakness specific to these tools

**Prompt injection** means hiding instructions in content the agent will read, such as an email, a web page or a document. The agent may then follow them as if they came from the user. CERT-FR, the French government's cyber incident response team, notes that defensive wording in the instructions reduces the risk, but that this protection can be bypassed.

The consequence is practical: security must not rest on a simple instruction such as "do not delete anything". It must rest on technical rights that make the action impossible.

### Agents installed on workstations

In a [bulletin dated 13 April 2026](https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016) (in French), CERT-FR is very cautious about autonomous assistants that take control of a computer. It considers these products insufficiently proven and recommends limiting them to isolated test environments, without sensitive data.

The bulletin lists several risks:

- sensitive data leaking to external resources outside the company's control;
- excessive access rights to email, calendars or business applications;
- usernames and passwords shared with the agent;
- destructive actions on data or applications.

An employee installing such a tool without approval from the IT team is therefore a real issue. [Small business cybersecurity best practices]({{< relref "small-business-cybersecurity-best-practices.md" >}}) apply here too, access management in particular.

## GDPR and the AI Act: the rules that apply to AI agents

### What the CNIL points out

On 20 July 2026, the CNIL and the French AI and Digital Council published an [exploratory note on agentic AI](https://www.cnil.fr/fr/ia-agentique-cnil-cianum-note) (in French). It states that these systems remain fully subject to the GDPR, while pointing out practical difficulties.

Three points directly concern businesses:

- **Data minimisation**: an agent connected to an entire mailbox can read far more information than the task requires.
- **Retention**: data deleted from a folder may remain in the agent's memory.
- **Automated decisions**: Article 22 of the GDPR governs decisions based solely on automated processing when they have a legal effect or significantly affect a person.

On this last point, the note specifies that purely formal human approval is not enough. The person must be able to genuinely influence the decision. The precautions described in the article on [using ChatGPT at work under the GDPR]({{< relref "chatgpt-at-work-gdpr.md" >}}) also apply to an agent.

### What the AI Act provides at the end of 2026

The EU AI Act was amended in July 2026. According to the [European Commission timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act), the main dates are as follows:

| Date | What applies |
|---|---|
| 2 February 2025 | Prohibitions and AI literacy (Article 4) |
| 2 August 2026 | Transparency rules (Article 50) and start of enforcement |
| 2 December 2027 | Rules for high-risk systems listed in Annex III |
| 2 August 2028 | Rules for high-risk AI embedded in regulated products |

In its amended version, Article 4 asks businesses deploying AI to take measures to support the AI literacy of their staff, without guaranteeing a specific level for each individual. Article 50 requires providers to design their systems so that people are informed they are interacting with an AI, unless this is obvious.

Annex III covers uses linked to recruitment and the management of workers, among others. An agent that screens job applications therefore calls for a legal review before any deployment.

## How to deploy an AI agent in a business: a 7-step method

The approach below draws on ANSSI's principles, adapted to a small or medium-sized organisation.

1. **Choose a specific task.** It should be frequent, reversible and easy to check. "Sort the requests received through the form" works better than "manage customer service".
2. **Check that an agent is needed.** If the steps are always the same, classic automation is enough.
3. **List the data and access rights.** Only the access strictly needed for the task is opened, with an account dedicated to the agent rather than an employee's account.
4. **Classify the actions.** Each action goes into one category: autonomous, subject to approval or forbidden.
5. **Test safely.** Trials use dummy data, with normal cases and trick cases.
6. **Start in proposal mode.** The agent prepares, a person approves. Errors are recorded over several weeks.
7. **Monitor and extend gradually.** An action log and an emergency stop are in place from the start. ANSSI advises reviewing the agent's mission at least once a year.

### Classifying actions: a customer support example

ANSSI recommends human approval for critical actions, access to sensitive data, changes to rights and production releases. Applied to a support agent, the classification could look like this:

| Category | Examples of actions |
|---|---|
| Autonomous execution | Tag a request, find a help article, prepare a draft |
| Mandatory approval | Send a sensitive reply, grant a refund, change a contract |
| Forbidden action | Delete a customer account, export the database, change access rights |

### Questions to ask a vendor

Before subscribing, a few questions help tell a controllable agent from a marketing promise:

- Which actions can the agent carry out, and can they be disabled one by one?
- Can human approval be enforced for certain actions?
- Can the action log be viewed and exported?
- Where is data processed, and is it used to train models?
- How is usage billed, and can a cap be set?
- What happens to data held in memory when the contract ends?

For a business just starting out, a well-governed conversational assistant is often a simpler first step. The comparison of [AI assistants for business]({{< relref "best-ai-assistant-for-business.md" >}}) covers the professional plans.

## Mistakes to avoid with an AI agent

- **Granting full access from the start.** An agent inherits the scope of the rights it is given, and their consequences when something goes wrong.
- **Confusing instructions with controls.** A written instruction can be bypassed, a right that has been removed cannot be regained with a sentence.
- **Approving without reading.** Automatically accepting every proposal defeats the purpose of human control.
- **Forgetting the cost of supervision.** Time spent checking belongs in the assessment, just like the subscription.
- **Naming no owner.** An identified person must be able to stop the agent and answer for its configuration.

## Frequently asked questions

<details>
<summary>What is an AI agent and how do businesses use it?</summary>

An AI agent is software, often built around a generative AI model, that can act on other tools: read a database, edit a record, send a message. Businesses use it to carry out the steps of a task from a stated goal, such as sorting customer requests, drafting replies or matching documents. According to the CNIL, the French data protection authority, its level of autonomy varies. ANSSI, the French cybersecurity agency, recommends sorting its actions into three categories: autonomous execution, mandatory human approval and forbidden action.

</details>

<details>
<summary>What is the difference between an AI agent and a chatbot?</summary>

A chatbot or conversational assistant answers a question with text, which the user then acts on. An AI agent can also carry out actions in the applications it is connected to. This ability to act explains both its appeal and its risks: a mistake no longer produces just a bad answer, it can change or delete data.

</details>

<details>
<summary>Are AI agents GDPR compliant?</summary>

No agent is compliant by nature, because compliance depends on how it is used. The note published on 20 July 2026 by the CNIL and the French AI and Digital Council states that agentic AI remains fully subject to the GDPR: defined purpose, data limited to what is necessary, retention periods and individual rights. Article 22 also governs fully automated decisions that have a legal effect or significantly affect a person.

</details>

<details>
<summary>What are the risks of AI agents for a business?</summary>

CERT-FR, the French government's cyber incident response team, lists sensitive data leaks, excessive access rights, passwords shared with the agent and destructive actions. An agent can also be manipulated by a booby-trapped text hidden in an email or a document, known as prompt injection. The main safeguards are rights limited to what is strictly needed, human approval of critical actions, an action log and an emergency stop.

</details>

<details>
<summary>Which task should a business start with?</summary>

A good first task is frequent, reversible, easy to check and free of sensitive data: sorting incoming requests, preparing meeting notes or suggesting draft replies. The agent proposes and a person approves. ANSSI advises extending autonomy only after checking that security measures and incident procedures work.

</details>
