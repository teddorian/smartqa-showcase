# SmartQA

SmartQA is a TypeScript framework that turns product inputs into a reviewable QA documentation package aligned with ISTQB and IEEE 29119.

## The problem

An LLM can draft test documentation quickly, but the draft is hard to trust: requirements get skipped, scenarios cover only the happy path, and the text sounds confident whether or not it is complete. Speed without verification just moves the work to the reviewer.

SmartQA makes the result checkable. Code checks what the LLM produces before it reaches a client, and coverage of requirements is reported, not assumed.

## How it works

```mermaid
flowchart LR
    A["Inputs<br/>requirements, web pages, API specs"] --> B["AI-assisted generation"]
    B --> C["Deterministic checks"]
    C --> R["My review"]
    R --> D["QA package for the client in Notion"]
```

**Deterministic checks:** code checks the LLM output for structure, test design, traceability and coverage gaps. One check stops the run: if merging requirements from several pages loses or duplicates requirements, the merged document is marked incomplete and the documents built on it are not generated. Every other check reports.

**Review before delivery:** clients receive Notion pages. On those pages the check remarks are removed and listed word for word on an internal Delivery Check page, which I read before sharing anything. Nothing reaches a client without my review.

## What the validator checks

Only checks that exist in code are listed here.

- **Structure:** every test case has the required fields (ID, title, requirement ID, priority, preconditions, steps, expected result), at least two steps and a unique ID. Checklists and Gherkin scenarios are checked for their own structure. Requirement IDs are checked for duplicates and for fields lost when several pages are merged.
- **Negative scenarios:** every checklist section must have negative checks; for document and API inputs, the share of negative test cases is measured against a 30% target; on web pages, every required field needs an acceptance criterion for an empty submission.
- **Test design:** boundary values are compared with the field limits found in the input; the quality report is checked for missing test design techniques; recovery, validation-bypass and security scenarios are expected where the page has forms or changes data.
- **Traceability:** every test case must point to an existing requirement. The traceability matrix is built by code from those references, not written by the model, and references to requirements that do not exist are reported.
- **Coverage gaps:** requirements with no test case, checklist item or Gherkin scenario are listed as gaps; acceptance criteria that cannot be verified are flagged.

What the checks do not do: decide whether an expected result is right for your product. That still needs a reviewer and, where the input is silent, a question to the client.

## What you get

Requirements, test cases, checklists, Gherkin scenarios, a risk analysis, a test strategy and a test plan, delivered as Notion pages that I share after review, plus the traceability matrix as an HTML page.

The quality report is an internal working document: it feeds test design and my review, and is not part of the delivery.

## My role

I write the specifications, define the rules the AI agent works under, review its plans and validate the results.

AI-assisted — I direct, specify and validate; the code is AI-generated.

## Status

Private, in active development. Live walkthrough on request (screen-share).

## Learn more

- [Approach](docs/approach.md): the principles behind the results
- [Examples](examples/): output fragments from a demo product

## Contact

- LinkedIn: [linkedin.com/in/bogdan-doroshenko-9a578122](https://www.linkedin.com/in/bogdan-doroshenko-9a578122)
- Email: doroshenko.qa@gmail.com

---

Copyright © 2026 Bogdan Doroshenko. All rights reserved. See [NOTICE.md](NOTICE.md).
