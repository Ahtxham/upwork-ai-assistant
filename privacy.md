# Privacy Policy — ProposalAI

**Effective date:** April 11, 2026
**Last updated:** April 11, 2026

ProposalAI ("we," "our," or "the extension") is a Chrome extension that helps freelancers write Upwork proposals using AI. This policy explains what data we collect, how we use it, how it is stored, and who we share it with.

---

## 1. Who We Are

ProposalAI is developed and maintained by Invosquare. For privacy-related questions, contact us at **ahtxham@gmail.com**.

---

## 2. Data We Collect

The extension collects and processes the following categories of data:

### a) Freelancer Profile Data (provided by you)
- Full name, professional title, and bio
- Years of experience and hourly rate
- Location, skills, and specializations
- Notable projects and work style description
- Preferred proposal tone

### b) OpenAI API Key (provided by you)
- Your personal OpenAI API key, entered in the Profile tab and used to make requests to OpenAI's API on your behalf.

### c) Upwork Job Data (scraped from the active tab)
- Job title, description, budget, required skills, job type, experience level, duration, client information, and proposal count from the Upwork job page you are currently viewing.
- The URL and page title of the active Upwork tab.

### d) Chat History
- Up to 50 of your most recent chat messages with the AI assistant, retained locally to maintain conversational context across extension sessions.

### e) No Analytics or Telemetry
We do **not** collect analytics, crash reports, or any behavioral or usage data. No data is ever sent to our servers.

---

## 3. How We Use Your Data

| Data | Purpose |
|---|---|
| Freelancer profile | Personalizes AI-generated proposals and chat responses to match your background and tone |
| OpenAI API key | Authenticates requests to OpenAI on your behalf — sent only to `api.openai.com` |
| Upwork job data | Included in the AI prompt to generate a tailored proposal and fit-score for that job |
| Chat history | Included in follow-up AI requests to maintain conversational context |

We do not use any data for advertising, profiling, or any purpose beyond operating the features described above.

---

## 4. How Data Is Stored

- All data (profile, API key, chat history, job state) is stored exclusively in **Chrome's local extension storage** (`chrome.storage.local`) on your own device.
- Data is **never uploaded to our servers** or any cloud database we operate.
- Data persists until you clear it (via the "Clear Memory" button), uninstall the extension, or manually clear Chrome's extension storage.
- Your OpenAI API key is stored in local storage and transmitted only directly to `api.openai.com` when you trigger an AI action.

---

## 5. Data Shared With Third Parties

The only third party that receives any of your data is **OpenAI**.

When you trigger a proposal generation, AI profile import, or chat message, the extension sends the following directly from your browser to `https://api.openai.com/v1/chat/completions`:

- Your freelancer profile (name, bio, skills, etc.)
- Scraped Upwork job details
- Recent chat history (for conversational context)
- Your OpenAI API key (as a bearer token)

This data is subject to [OpenAI's Privacy Policy](https://openai.com/policies/privacy-policy). We have no control over how OpenAI processes data once received by their servers.

**We do not share your data with any other third party** — no analytics providers, no advertisers, no data brokers, and no other services.

---

## 6. Permissions and Why We Need Them

| Permission | Reason |
|---|---|
| `activeTab` | To read the content of the Upwork job page you are viewing so it can be included in the AI prompt |
| `storage` | To save your profile, API key, and chat history locally on your device |
| `tabs` | To check whether the current tab is an Upwork job page before attempting to scrape it |
| Host: `https://www.upwork.com/*` | To inject the content script that reads job details from Upwork pages |
| Host: `https://api.openai.com/*` | To send AI requests directly from your browser to OpenAI's API |

---

## 7. Children's Privacy

ProposalAI is intended for adult freelancers and is not directed at children under 13. We do not knowingly collect data from children.

---

## 8. Your Rights and Choices

- **Delete chat history:** Use the "Clear Memory" button in the Profile tab.
- **Edit or remove profile data:** Update or clear fields in the Profile tab at any time and save.
- **Remove your API key:** Clear the API key field in the Profile tab and save.
- **Remove all data:** Uninstalling the extension removes all locally stored data from your device.

Because all data is stored locally and we operate no servers, there is no server-side data to request erasure of.

---

## 9. Changes to This Policy

If we make material changes to this policy, we will update the "Last updated" date at the top. Continued use of the extension after a change constitutes acceptance of the revised policy.

---

## 10. Contact

For any privacy questions or concerns:
**Email:** ahtxham@gmail.com
