# F-Work Document

The team's single source of truth. F-Work follows **Document Driven Development**: documents are approved first, code follows. The documents themselves are written in Vietnamese.

## Reading order

| Step | Document | Audience |
|---|---|---|
| 1 | [Overview and scope](overview/overview.md), based on the [assignment brief](overview/de-bai.md) | Everyone |
| 2 | [Basics before coding](onboarding/kien-thuc-co-ban.md) | Everyone, especially FE |
| 3 | [Use case catalog](use-case/usecase-catalog.md) | Everyone |
| 4 | [Business rules](business/business-rules.md) | Everyone |
| 5 | [State machines](business/state-machine.md) | Everyone |
| 6 | [System tests](system-test/README.md) | Whoever builds or checks a feature |
| 7 | [API conventions](api-contract/quy-uoc-chung.md) | FE and BE, before the first API call |
| 8 | [ERD and data dictionary](database/erd.md) | BE |

## Folder structure

```text
F-Work-document/
├── overview/       Assignment brief, problem, roles, scope, plan
├── onboarding/     What to know before coding
├── business/       Business rules (BR) and state machines
├── use-case/       UC catalog, one file per UC, grouped by flow
├── system-test/    System tests (ST), one file per flow
├── api-contract/   API contract between FE and BE (P1), one file per flow
├── database/       ERD and data dictionary (P1)
├── screen/         Screen list and design links (not written yet)
├── brand/          Logo in SVG and PNG
├── user-guide/     User guide, the only source for the RAG chatbot (UC-25)
└── report/         Analysis report and slides (not written yet)
```

## User guide for the chatbot

- Every `.md` file directly in `user-guide/` is loaded into the chatbot. Do not put notes or a README there.
- Load a file in `user-guide/p2/` only when its feature is live, or the chatbot will explain features that do not exist.
- One `##` heading is one chunk and must make sense on its own. The `#` heading is the source name shown to users.
- When a UC or BR changes, update the matching guide file and load it again.

## ID conventions

| ID | Meaning | Example |
|---|---|---|
| `BR-xxx` | Business Rule: a rule the system must always follow | `BR-007` |
| `UC-xx` | Use Case: one specific thing a user does | `UC-11` |
| `ST-xx-yy` | System Test: test case `yy` of `UC-xx` | `ST-11-02` |
| `AC-x` | Acceptance Criterion within a UC | `UC-11/AC-2` |

Once an ID is in use, **never change its meaning or renumber it**. Mark a dropped rule as "Đã bỏ" (dropped); a new rule takes the next number.

## Feature workflow

1. Read the UC, the BRs it references, and its STs.
2. FE and BE agree on the API in `api-contract/`.
3. Create a GitHub issue with the UC ID in the title.
4. Write the code and run the STs of that UC yourself.
5. Open a PR with the UC ID and the ST results.

If a document is wrong or incomplete, **fix the document first** and get it approved before changing the code. Never let the code silently differ from the documents.
