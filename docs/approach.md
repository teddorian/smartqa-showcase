# Approach

Four principles explain why SmartQA output can be checked rather than taken on trust.

## Approved requirements before test design

Work runs in two phases. First the inputs are turned into structured requirements, which I review and approve. Test cases and the documents built on them are generated only from an approved requirements document; without one, the second phase does not run. This means the output can be checked against what was agreed, not against a general impression of quality.

## Human review of AI plans

The framework changes only after I have reviewed and approved the plan for the change. The AI writes the code; the decisions about what the framework does stay with me.

## Validation checks

LLM output is checked by code before it is delivered. One failure stops the documents that depend on it: if merging requirements from several pages loses or duplicates requirements, the merged document is marked incomplete and nothing is built on top of it. Other checks report. On the Notion pages a client receives, the remarks are removed and shown word for word to the reviewer on an internal Delivery Check page, so problems are seen before delivery instead of discovered later. Checks catch known failure types; they do not replace human review.

## Coverage is measured, not declared

A requirement without tests shows up in the report as a gap instead of being hidden inside an overall figure. A requirement counted as covered only through test cases it shares with other requirements is listed separately. A claim of full coverage has to be backed by the report.

---

AI-assisted — I direct, specify and validate; the code is AI-generated.

Copyright © 2026 Bogdan Doroshenko. All rights reserved. See [NOTICE.md](../NOTICE.md).
