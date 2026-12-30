---
title: "How do you set up two-factor authentication in a business?"
translationKey: "two-factor-authentication"
date: 2026-12-31T08:00:00+01:00
lastmod: 2026-12-31T08:00:00+01:00
description: "Two-factor authentication for business: methods to choose, rollout steps, Microsoft 365 and Google settings, and GDPR guidance."
categories: ["Cybersecurity"]
tags: ["two-factor authentication", "multi-factor authentication", "MFA", "passwords", "security", "GDPR"]
author: "thomas-durand"
image: "/images/blog/double-authentification-entreprise.jpg"
imageAlt: "Employee checking her phone in front of a laptop at her desk"
imageCredit: "Photo: Vitaly Gariev, Unsplash (cropped)"
faq:
  - question: "How do you set up two-factor authentication in a business?"
    answer: "Start with email, administrator accounts and remote access, which the CNIL, the French data protection authority, lists among the uses that call for it. The business then chooses a method, preferably an app or a security key rather than SMS, informs the team and plans a backup solution. In Microsoft 365, security defaults enforce it at no extra cost. In Google Workspace, the administrator allows it, tracks enrolment, then makes it mandatory."
  - question: "What is the difference between 2FA and MFA?"
    answer: "2FA, or two-factor authentication, asks for exactly two proofs of identity. MFA, or multi-factor authentication, asks for at least two. In practice, both terms often describe the same thing, as does the expression 2-step verification."
  - question: "Is a code sent by SMS enough?"
    answer: "It is better than a password alone, but it is not the preferred method. ANSSI, the French cybersecurity agency, recommends not using SMS to receive an authentication factor, because it can be intercepted or hijacked through a SIM swap. The CNIL notes that SMS combined with another factor remains safer than single-factor authentication."
  - question: "Is two-factor authentication mandatory for businesses?"
    answer: "The GDPR does not require it systematically. The CNIL recommends it for sensitive data, system administration, connections from outside the network and business email. Some vendors also require it: Google, for example, enforces it for Google Workspace administrator accounts."
  - question: "Can employees' personal phones be used?"
    answer: "Yes, under certain conditions. The CNIL advises favouring a code-generating app, which avoids collecting the personal phone number, over SMS. The company must also comply with employment law and consider the risks of a device it does not control. Providing a security key is another solution."
readingTime: true
---

> **Key takeaways:**
> 1. Two-factor authentication adds a second proof of identity to the password: a code, a notification or a physical key. A stolen password is then no longer enough to sign in.
> 2. The CNIL, the French data protection authority, recommends it for business email, access from outside the network and system administration. These are the three priorities for a small business.
> 3. A code-generating app or a security key is preferable to SMS, which the French cybersecurity agency ANSSI recommends not using.
> 4. Microsoft 365 and Google Workspace can enforce it for the whole team from the admin console, after an information phase and with a backup solution in place.

## What two-factor authentication is

**Two-factor authentication** means asking for two different proofs of identity before opening an account. It goes by several names: 2FA, 2-step verification or **multi-factor authentication** (MFA) when two or more factors are used.

These proofs belong to three families:

- **Something the user knows**: a password or PIN.
- **Something the user has**: a phone, a security key, a smart card.
- **Something the user is**: a fingerprint or a face.

The two proofs must come from different families. A password followed by a secret question is not true two-factor authentication, because both rely on memory.

### Which risks it protects against

The main benefit is to neutralise a password that has been stolen, guessed or reused across several sites. Microsoft states in its documentation that multi-factor authentication can block [over 99.2% of identity-based attacks](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults). This figure comes from the vendor itself.

It does not solve everything. A fake site can ask for the password and then the code, and use both immediately. Knowing how to [spot phishing]({{< relref "spot-avoid-phishing-business.md" >}}) therefore remains essential.

## Which two-factor authentication method to choose

Not all methods offer the same level of protection. The table below ranks them from strongest to weakest.

| Method | How it works | Advantage | Limit |
|---|---|---|---|
| Security key (FIDO2) | Physical key plugged in or held near the device | Protects against fake sites, no code to copy | One key to buy per person, plus a spare |
| Code-generating app (TOTP) | Temporary code displayed on the phone | Free in many cases, works without a network | The code can be typed into a fake site |
| Notification to approve | Approval request on the phone | Quick | Risk of approving by mistake or out of fatigue |
| Code by SMS | Code received on the phone number | Easy to understand | Interception or SIM card hijacking |

For most small businesses, an app with codes or notifications is a good starting point. Security keys should go first to administrators and to the people who handle money.

### Why SMS is best avoided when possible

ANSSI recommends [not using SMS](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-authentification_multifacteur_et_mots_de_passe.pdf) (guide in French) to receive an authentication factor. Its 2021 guide describes two weaknesses: message interception and SIM swapping, where a fraudster poses as the victim with the phone operator.

The CNIL is slightly more nuanced in its [2025 recommendation](https://www.cnil.fr/fr/recommandation-mfa) (in French). It points out that SMS is discouraged, but notes that combined with another factor it is still safer than a password alone.

The practical conclusion is simple: if a service only offers SMS, it is better to turn it on. If an app is available, it is preferable.

## Which accounts a small business should protect first

Turning on two-factor authentication everywhere in one day is rarely realistic. The following order focuses effort where a breach would do the most damage.

| Priority | Accounts concerned | Reason |
|---|---|---|
| 1 | Business email | It can be used to reset other passwords |
| 2 | Administrator accounts | They give access to all users and settings |
| 3 | Remote access (VPN, remote desktop) | They open the network from outside |
| 4 | Password manager | It holds every login |
| 5 | Banking, accounting, payroll, HR | Money and sensitive personal data |
| 6 | Domain name, website, social media | The company's image and online presence |

The first three rows match uses for which the CNIL explicitly recommends multi-factor authentication. ANSSI's guide [for small businesses](https://messervices.cyber.gouv.fr/documents-guides/20241212_np_anssi_guide_tpe-pme_v2.pdf) (in French) also advises turning it on whenever a provider offers it.

The fourth point is often forgotten. A [business password manager]({{< relref "best-business-password-manager.md" >}}) holds every login, so it deserves stronger protection.

## Rolling out two-factor authentication in 6 steps

1. **List the accounts** used in the company, including tools that only one person signed up for.
2. **Choose a main method** and a backup method, the same for the whole team if possible.
3. **Inform the team**: reason for the change, date, chosen method, person to contact if locked out.
4. **Test with a small group**, for example the administrator and two volunteers from different departments.
5. **Extend to everyone**, then follow up with people who have not yet set up their account.
6. **Make it mandatory** and add it to the joining and leaving procedures for employees.

### Planning for a lost phone

A lost or broken phone can lock an employee out for a whole day. The CNIL asks organisations to anticipate this risk, without letting the replacement procedure weaken security.

- **Backup codes**: generate them at activation and keep them somewhere safe, never in the mailbox they protect.
- **Second device or second key**: register it in advance for key people.
- **At least two administrators**, so that a single loss does not block the whole company.
- **Identity check**: a call back on a known number before any reset, because a fraudster may pose as an employee.

## Turning on two-factor authentication in Microsoft 365 and Google Workspace

These two suites often host email, and so the account to protect first. The settings below come from the official documentation consulted on 30 December 2026.

### In Microsoft 365

Microsoft offers "security defaults", available at no extra cost. They require all users to register for multi-factor authentication and block older sign-in protocols.

They are turned on in the Microsoft Entra admin center: Entra ID, Overview, Properties, then Manage security defaults. They are enabled automatically on new tenants.

Registration goes through the Microsoft Authenticator app. An app from another vendor can also generate the codes. The former 14-day period given to users to register was removed in July 2024, so it is better to warn the team before turning the option on.

### In Google Workspace

Google calls it "2-Step Verification". Its [deployment procedure](https://knowledge.workspace.google.com/admin/security/deploy-2-step-verification) has five stages: inform, allow, ask users to enrol, track enrolment, then enforce.

The setting is in the admin console, under Security, Authentication, 2-Step Verification. It can be applied to a department or a group, with a chosen start date.

Google already enforces this verification for administrator accounts. Before making it mandatory for everyone, the reports should confirm that each person is enrolled.

The choice between the two environments is covered in the comparison of [Microsoft 365 vs Google Workspace]({{< relref "microsoft-365-vs-google-workspace.md" >}}).

## Two-factor authentication and GDPR: what the CNIL says

The GDPR requires personal data to be secured, but not two-factor authentication everywhere. The CNIL recommends it according to the risks and states that it should not become a systematic measure for uses with little at stake.

### Employees' personal phones

Asking for a personal number to send codes by SMS means collecting additional data. The CNIL advises favouring a code-generating app, which works without the employer knowing that number.

The company must also comply with employment law and assess the risks of a device it does not control. A security key supplied by the employer avoids the question.

### Fingerprints and facial recognition

Biometric data is sensitive data. For professional use, the CNIL asks for this choice to be justified against less intrusive means. It also recommends that the reference fingerprint or face stay stored on a device controlled by the user.

## Mistakes to avoid with two-factor authentication

- **Approving an unexpected notification.** It often means that someone else already knows the password. The right response is to decline, change the password and alert the administrator.
- **Sharing a code** by phone or message. No legitimate service asks anyone to read out a sign-in code.
- **Leaving exceptions** for management or old accounts, which are prime targets.
- **Sharing one account** between several people, which complicates the use of a second factor and makes it impossible to know who signed in.
- **Neglecting the rest**: two-factor authentication complements other [cybersecurity best practices]({{< relref "small-business-cybersecurity-best-practices.md" >}}), such as updates and backups, but does not replace them.

To limit approvals given out of fatigue, the CNIL mentions several safeguards: showing the place and time of the attempt, limiting the number of notifications or asking the user to enter a number displayed on screen. Microsoft Authenticator uses this last principle.

## Frequently asked questions

<details>
<summary>How do you set up two-factor authentication in a business?</summary>

Start with email, administrator accounts and remote access, which the CNIL, the French data protection authority, lists among the uses that call for it. The business then chooses a method, preferably an app or a security key rather than SMS, informs the team and plans a backup solution. In Microsoft 365, security defaults enforce it at no extra cost. In Google Workspace, the administrator allows it, tracks enrolment, then makes it mandatory.

</details>

<details>
<summary>What is the difference between 2FA and MFA?</summary>

2FA, or two-factor authentication, asks for exactly two proofs of identity. MFA, or multi-factor authentication, asks for at least two. In practice, both terms often describe the same thing, as does the expression 2-step verification.

</details>

<details>
<summary>Is a code sent by SMS enough?</summary>

It is better than a password alone, but it is not the preferred method. ANSSI, the French cybersecurity agency, recommends not using SMS to receive an authentication factor, because it can be intercepted or hijacked through a SIM swap. The CNIL notes that SMS combined with another factor remains safer than single-factor authentication.

</details>

<details>
<summary>Is two-factor authentication mandatory for businesses?</summary>

The GDPR does not require it systematically. The CNIL recommends it for sensitive data, system administration, connections from outside the network and business email. Some vendors also require it: Google, for example, enforces it for Google Workspace administrator accounts.

</details>

<details>
<summary>Can employees' personal phones be used?</summary>

Yes, under certain conditions. The CNIL advises favouring a code-generating app, which avoids collecting the personal phone number, over SMS. The company must also comply with employment law and consider the risks of a device it does not control. Providing a security key is another solution.

</details>
