# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | False |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | False |
| Possible hardcoded secret | True |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, EMAIL_HOST_PASSWORD, MAILCHIMP_API_KEY, MAILCHIMP_EMAIL_LIST_ID, SECRET_KEY, STRIPE_PUB_KEY, STRIPE_SECRET_KEY. Values must never be committed.

## Open security work

- No security headers in next.config
- No auth/session code found
- No middleware route guard found
- Possible hardcoded secret (triage)
