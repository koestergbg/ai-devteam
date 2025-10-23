# Write RFC Workflow

Request for Comments (RFC) documents are used to propose
significant changes to architecture, protocols or processes.  An RFC
allows the team to discuss and refine ideas before implementation.

## When to write an RFC

Write an RFC when:

- Introducing a new technology, framework or paradigm.
- Designing a major feature or API change.
- Changing data models, storage or communication protocols.
- Modifying build/deployment strategies or CI/CD pipelines.
- Establishing new standards or deprecating old ones.

## Structure

1. **Title & Authors:** Provide a clear, descriptive title and list
   authors.
2. **Status:** Draft, Under Review, Accepted, Rejected, Superseded.
3. **Context:** Describe the current state, background and
   limitations.  Reference related RFCs, ADRs and issues.
4. **Problem statement:** Clearly articulate the problem the RFC
   addresses.  Explain why the change is necessary and what users
   will gain.
5. **Proposal:** Describe the proposed solution in detail.  Include
   diagrams, API signatures, data schemas and algorithms.  Explain
   how it integrates with existing systems.
6. **Alternatives considered:** List other options and explain why
   they were not chosen.
7. **Impact:** Discuss the implications on code, tests, tools,
   security, privacy and UX.  Estimate effort and migration work.
8. **Risks & mitigations:** Identify risks (technical, operational
   or compliance) and propose mitigations.  Refer to ASVS controls
   and GDPR guidelines as needed【387186532486183†L170-L296】【101869937832406†L78-L104】.
9. **Timeline & rollout:** Outline the phases of implementation and
   deployment.  Include deprecation and migration strategies.
10. **Open questions:** List unresolved issues and invite feedback.

## Process

1. Draft the RFC in a collaborative document (Markdown file under
   `/docs/rfc` or equivalent).
2. Share the draft with the team via a pull request or internal
   doc.  Set a review deadline.
3. Host a discussion meeting if needed to clarify complex topics.
4. Collect feedback from stakeholders (Dev, QA, Security, Privacy,
   UX, DevOps, Product).
5. Revise the RFC based on feedback.  Mark the RFC as **Accepted**
   when consensus is reached, or **Rejected** with reasons.
6. Once accepted, link the RFC in relevant work items and update
   documentation.
7. Review and retire the RFC when the proposal is fully implemented.