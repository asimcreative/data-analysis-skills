---
name: personal-data-safe-analysis
description: "Analyzes data that contains personal information while keeping people safe: confirming permission and purpose, data minimization, pseudonymizing identifiers with a keyed hash (HMAC), checking quasi-identifiers that re-identify people, suppressing small cells and checking outputs before sharing. Practical guidance, not legal advice. Use when a dataset has names, emails, phone numbers, addresses, health, salary or customer records, when someone asks how to anonymize or pseudonymize data, or before sharing results built on personal data."
license: MIT
---

# Analyze Personal Data Safely: Pseudonymize and Anonymize

Customer lists, HR files, patient records and survey responses are about real people. Analysis can be done on them safely, but only with permission, with the least data needed, and with outputs checked so nobody can be picked out. This skill builds those steps into the work. It is practical guidance, not legal advice: privacy law differs by country and sector, so the user should confirm the rules that apply to them.

## Confirm before touching the data

Ask the user:

- **What is the purpose?** Personal data collected for one purpose may not be usable for another without a further basis or consent. The answer depends on the law where the user and the people in the data are.
- **Are you allowed to use it for this?** Is there a company policy, a data protection officer or a contract with a client that sets rules?
- **Where are you and where are the people?** Rules differ. The EU has the GDPR, the UK has its own version of it, and many other countries and states have their own laws, some with extra rules for particular sectors. Tell the user to check the official regulator's guidance for their location and sector, especially for health, financial, children's or biometric data.
- **Where may the data be processed and stored?** Some data must not leave a system, a country or an approved tool.

If the answers are unclear, stop and tell the user what needs to be settled first. Do not upload personal data to any outside service, tool or website without the user's explicit OK.

## Take only what the question needs

List each column and mark it needed, not needed, or needed in a reduced form.

- Drop names, emails, phone numbers and free-text notes unless the question truly needs them.
- Reduce precision: birth date to age band, full address to region, exact timestamp to date or week, salary to band.
- Filter to the rows in scope, not the whole table.
- Keep the reduced dataset separate and delete working copies when the job ends, after checking with the user how long it should be kept.

## Pseudonymize identifiers properly

You often need to link records without knowing who they are. Replace identifiers with a stable token.

- A plain hash of an email or phone number is not safe: anyone can hash a list of known emails and match them.
- Use a keyed hash, where the secret key is kept apart from the data and is not shared with whoever gets the output.
- Pseudonymized data is still personal data in many legal frameworks, because whoever holds the key can reverse the link. Treat it with care.

```python
import hashlib
import hmac
import os

import pandas as pd

SECRET = os.environ["PSEUDONYM_KEY"].encode()

def pseudonym(value):
    if pd.isna(value):  # keep missing values missing
        return None
    normalized = str(value).strip().lower()
    return hmac.new(SECRET, normalized.encode(), hashlib.sha256).hexdigest()[:16]

df["customer_token"] = df["email"].map(pseudonym)
df = df.drop(columns=["email", "name", "phone"])
```

The key comes from an environment variable so it is not written into code or notebooks. Use a long random key (for example 32 random bytes), and keep the same key for as long as tokens must link across files: a new key gives everyone new tokens. Normalize values first so the same person always gets the same token, and decide the normalization per field (phone numbers need country codes and punctuation handled, not just lower case). Sixteen hex characters is 64 bits, plenty to avoid two people sharing a token in ordinary datasets. Missing values stay missing, so blanks do not all collapse into one fake person.

## Watch for re-identification

Removing names is not enough. Combinations of ordinary fields can point to one person.

- **Quasi-identifiers:** postal code, birth date, gender, job title, employer, rare diagnoses, small towns. Together they can be unique.
- **Check uniqueness:** count how many rows share each combination of the quasi-identifiers you plan to keep. Combinations held by only one or a few people are a risk.
- **Generalize or drop** until every combination is shared by enough people. Agree the minimum group size with the user and their policy.
- **Outliers identify people:** the only employee earning over a certain amount, the only customer in a region.

## Check outputs before they leave

Tables and charts can leak too.

- Suppress or merge cells with small counts. The threshold is a policy choice; ask the user for theirs.
- Watch for differencing: two tables that each look safe can reveal a person when subtracted (total for the team, and total for the team minus one).
- Remove identifying details from quotes and examples.
- Check that screenshots, file names and notebook outputs do not show raw records.

## Handling during the work

- Keep personal data in the approved location. Do not copy it to personal devices, chat tools or public repositories.
- Do not print raw records into logs or shared notebooks; show counts or tokens.
- If you find more sensitive data than expected (health notes, card numbers, passwords), stop and tell the user before continuing.

## Before sharing results

- Confirm with the user that the output may be shared with the intended audience.
- Run the small-cell and re-identification checks on the final tables.
- State in the report what personal data was used, how it was reduced, and how small groups were handled.
- Share or send nothing yourself. Hand the checked output to the user.
