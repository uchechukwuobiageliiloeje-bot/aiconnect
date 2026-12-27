# AI Connect Support Desk Playbook

> An independent support-operations portfolio project based on the public AI Connect README and contribution guide. This is not official TensorPass documentation. Confirm current product behavior in the official docs before giving a customer instructions.

## Purpose

Help a support specialist respond consistently to visitors and site owners using AI Connect. The goal is to understand the customer's situation, give only verified next steps, protect sensitive information, and escalate reproducible product issues with enough context for the team to investigate.

## 1. Start with the customer's goal

Ask one clear question at a time:

- Are you visiting a website that uses AI Connect, or are you adding AI Connect to your own website?
- What were you trying to do when the problem occurred?
- What did you expect to happen, and what happened instead?

Avoid assuming that every visitor needs to install AI Wallet. The public README describes free answers for some visitors without AI Wallet or a signed-in account, subject to the site's key and the stated usage limit. Check the current documentation before explaining eligibility or limits.

## 2. Triage by situation

### A. Visitor cannot find or open AI Wallet

1. Ask which device, browser, and operating system they are using.
2. Ask whether they are using a browser extension or the TensorPass mobile app.
3. Confirm the relevant installation route using the official README or current product documentation.
4. Ask for the exact message or screen they see.

Do not tell a customer that an extension is available for a browser unless the current official installation page confirms it.

### B. Wallet is installed, but no AI account is connected

1. Acknowledge the distinction: installing the wallet and connecting an AI account are separate steps.
2. Ask which provider or account type they intended to connect.
3. Ask what happens when they try to connect, including any exact error text.
4. Direct them to the current official connection instructions.
5. If the documented flow fails, collect the safe diagnostic details below and escalate.

Never ask the customer to send a password, one-time code, session cookie, private key, or API key.

### C. Visitor is unsure which AI provider to use

Explain neutrally that the public README lists ChatGPT, Claude, Gemini, Grok, OpenRouter, an API key, and TensorPass's own plan as possible account options. Do not recommend a paid plan or imply that every option is available on every device. Refer to the current official documentation for availability and setup.

### D. The chat does not answer

First establish whether the issue affects one website or multiple AI Connect sites.

Collect:
- Website URL, if safe to share.
- Approximate time and time zone of the failed attempt.
- Browser, version if known, device, and operating system.
- Whether AI Wallet is installed and whether an AI account is connected.
- Exact error text, with personal information removed.
- Steps that reproduce the problem.
- Whether the problem is consistent or intermittent.

For a site owner, ask whether the page has a site key and whether its configured MCP endpoint is expected to be available. The README notes that configuring an MCP address without a working MCP server can cause questions to fail. Do not ask the customer to post a site key publicly.

### E. Site owner is integrating AI Connect

Clarify the framework and the point at which setup stopped. The public README links framework quickstarts and describes site-key setup. Direct the owner to the matching current quickstart rather than guessing at code changes.

For integration reports, collect:
- Framework and relevant version.
- The official quickstart followed.
- Sanitized configuration and exact error.
- Whether the issue occurs locally, in preview, or in production.
- Minimal reproduction steps.

Remove secrets and private customer data before sharing logs or code.

## 3. Safe information handling

**Never request or accept:**
- Passwords or one-time passcodes.
- API keys, access tokens, cookies, or private keys.
- Full payment-card or identity-document details.
- Unredacted logs containing personal or account information.

If a customer shares a secret, do not repeat it. Ask them to revoke or rotate it through the relevant provider's official security process, then continue using redacted diagnostics.

## 4. Escalation checklist

Escalate when the documented flow fails, the issue is reproducible, there may be a security or privacy risk, or the customer is blocked and support cannot safely resolve it.

Include:
1. Short issue summary.
2. Customer type: visitor or site owner.
3. Device, operating system, browser, and version if known.
4. Relevant AI provider or account type, without credentials.
5. Exact reproduction steps.
6. Expected result and actual result.
7. Exact error text or a redacted screenshot.
8. Frequency and approximate time of occurrence.
9. Troubleshooting already attempted.
10. Whether the issue is isolated to one site or appears broader.

For suspected security incidents or exposed credentials, use the team's designated security escalation route. Do not investigate by requesting more secrets.

## 5. Response examples

### Empathetic acknowledgement

"Thanks for explaining what happened. I can help narrow this down. First, are you using AI Connect as a visitor on a website, or are you setting it up on a website you manage?"

### Installed wallet, account not connected

"Thanks, that helps. Installing AI Wallet and connecting an AI account are two separate steps. Which AI provider were you trying to connect, and what message appears when you try? Please do not send passwords, verification codes, or API keys."

### Need more technical detail

"I'd like to pass this to the team with enough detail to investigate. Could you share your browser and device, the steps that led to the error, and the exact error message? Please remove any personal information or secrets first."

### Escalation without overpromising

"Thank you. The steps you've shared are enough for me to prepare an escalation. I can't promise a resolution time, but I'll make sure the report clearly explains what you tried and what happened."

## 6. Support quality checklist

Before sending a reply, check:

- Did I understand whether the person is a visitor or site owner?
- Am I giving a step supported by current official documentation?
- Have I avoided assuming the customer's device, provider, or setup?
- Have I asked only for information needed to diagnose the issue?
- Have I protected credentials and personal information?
- Have I avoided promising a fix or timeline I cannot control?
- Is the next action clear to the customer?

## 7. Public product references

- [AI Connect repository](https://github.com/tensorpass/aiconnect)
- [AI Connect documentation](https://tensorpass.app/docs)
- [AI Wallet for Chrome](https://chromewebstore.google.com/detail/ai-wallet/gkmgamdkmlidbjfmheeghkcjdofdafge)
- [AI Wallet for Firefox](https://addons.mozilla.org/en-US/firefox/addon/ai-wallet/)
- [TensorPass app for iOS](https://apps.apple.com/app/tensorpass/id6840627315)
- [TensorPass app for Android](https://play.google.com/store/apps/details?id=app.tensorpass.aiwallet)

## AI assistance disclosure

Drafted with assistance from GPT-6. This independent portfolio resource should be reviewed and verified by its author against current TensorPass documentation before use with customers.
