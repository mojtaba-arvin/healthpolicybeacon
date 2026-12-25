# Product scope and boundaries

## Scope statement

HealthPolicyBeacon focuses on monitoring clinical guidance, public-health policy, and pharmaceutical regulation, detecting changes, and linking source evidence to jurisdictions, products, and potential obligations.

The scope below describes capability areas and boundaries to validate. It is not an implementation plan or architecture decision.

## Included capability areas

### Policy and regulatory monitoring

- Monitor relevant published clinical guidance, public-health policy, and pharmaceutical regulatory documents.
- Preserve the source, issuing authority, publication date, and document context.
- Make source coverage and known gaps visible.
- Distinguish current publications from superseded or historical material where evidence permits.

### Change detection and interpretation context

- Identify changes between available document versions.
- Summarize the affected text and retain links to the source material.
- Distinguish textual changes from an interpretation of their operational meaning.
- Preserve publication dates, effective dates, and uncertainty about when a change applies.

### Jurisdiction, product, and obligation relationships

- Link relevant documents and changes to jurisdictions.
- Relate policy or regulatory evidence to affected products or product categories where supported.
- Surface potential obligations for qualified human review.
- Make ambiguous, conflicting, or incomplete applicability information explicit.

### Review and prioritization

- Help users identify changes that may warrant attention.
- Present source evidence and the basis for a relevance indication.
- Support human review and recording of interpretation.
- Avoid treating an automatically detected change as a confirmed legal obligation.

## Explicit exclusions and boundaries

- **Official regulatory determination:** the product does not speak for regulators or authorities.
- **Legal advice:** it does not replace qualified legal or regulatory counsel.
- **Clinical advice:** monitoring clinical guidance does not make the product a clinical decision-support or treatment service.
- **Guaranteed compliance:** source monitoring does not guarantee that an organization meets every applicable requirement.
- **Exhaustive coverage:** no claim of complete source, product, or jurisdiction coverage is made.
- **Autonomous regulatory submissions:** the concept does not authorize filing submissions, changing product labels, or making regulated decisions automatically.
- **Unsupported applicability:** a document change must not be presented as an obligation for a product or organization without sufficient evidence and review.

## Evidence and quality requirements to validate

- Source authority, authenticity, publication date, and update frequency.
- Document version history and the ability to distinguish substantive changes from editorial changes.
- Jurisdiction and product applicability evidence.
- Publication date versus effective date.
- Handling of conflicting sources, ambiguous obligations, and missing documents.
- Traceability from a summary or interpretation to the relevant source text.
- Human review and correction of misclassified or irrelevant changes.

These are requirements to investigate, not claims that a particular evidence standard or review process has already been implemented.

## Open boundaries

The initial jurisdictions, document types, product categories, source coverage, primary user, obligation taxonomy, review workflow, and commercial model remain unresolved. They should be narrowed through direct discovery rather than assumed in product documentation.
