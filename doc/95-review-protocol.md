# Design Review Protocol

**Abstract**
This protocol owns the iteration process for the design documents in `doc/`. Inputs are a spec revision and five independent domain review passes. Outputs are finding records, dispositions, and a frozen revision.

**Formal Definitions**
```text
Severity     = enum {
    Critical,   // high impact, likely: violates a MUST, breaks a correctness or security
                // claim, or is technically unsound
    High,       // high impact, possible, or medium impact, likely: violates a SHOULD
                // without recorded justification, or a claim is not defensible
    Medium,     // medium impact, possible: a gap or ambiguity that blocks implementation
    Low,        // any impact, unlikely: editorial or clarity
    Info,       // observation, no action required
}
// Likelihood axis (THPCS 52.1): within equal impact, likelihood separates High
// (possible) from Medium (possible but requiring more preconditions) and Low
// (unlikely). The classes above carry the axis inline; this is the documented
// classification rule for design review.

EnfClass     = enum { Panic, Error, Construct, Audit }   // enforcement classes for
                // invariants, shared with 91; every Invariants section annotates
                // its items with one class (doc standards 3.5)

Finding      = struct {
    id:        FindingId,          // R<round>-<reviewer>-<n>, unique forever
    severity:  Severity,
    target:    DocId,
    requirement: String,          // exact standard reference, e.g. "THPCS 17.2"
    evidence:  String,            // quoted spec text or absence
    impact:    String,
    correction: String,           // proposed patch, or a faster and better design where applicable
}

Disposition  = enum {
    Applied,               // patched as proposed
    AppliedRedesign,       // patched with a different, faster or simpler design
    Rejected,              // not applied; requires a recorded technical justification
}

RoundRecord  = struct {
    revision:  String,             // commit hash reviewed
    findings:  Vec<Finding>,
    dispositions: Vec<(FindingId, Disposition)>,
    outcome:   enum { Continue, Frozen },
}
```

**Algorithm**
One round:
1. Five reviewers work independently. Each reviewer reads the four project standards in full and the complete current spec in full. Skimming is prohibited; a reviewer who did not read a document does not review against it.
2. Each reviewer produces findings against the standards: technical unsoundness, requirement violations, undefended claims, and internal inconsistencies. Where a finding concerns performance, the correction may propose a different design that is faster or better; the disposition chooses the strongest option.
3. Findings are recorded verbatim in the round record `round-<n>.md`, maintained by the spec owner outside the repository (the repository carries no review files), under the reviewer's section, unedited except for formatting. The finding identifiers cited inline in `doc/` refer to these records.
4. The spec owner writes a disposition for every finding and patches the spec. Dispositions with Rejected carry a technical justification in the round record.
5. The patched revision is committed and the next round begins against it.

Freeze rule: a round that produces zero Critical and zero High findings ends with `outcome: Frozen`. The next and final round is verification-only: reviewers confirm each previous finding's disposition is real in the text, and no new findings are raised beyond Low or Info.

Verification-round exit rule (R1-R5-24): a verification-round finding above Info, or a disposition found not applied, reopens a full round with `outcome: Continue`; the reopened round follows the normal algorithm. A revision may freeze only with zero open Critical and zero open High findings. An open finding is one whose disposition is Rejected, or Applied with a recorded follow-up. The freeze record lists open Medium and Low findings with owners.

Implementation-phase classification (THPCS 52.1, R1-R5-25): when implementation begins, audit findings use the same severity ladder and likelihood axis, applied to code artifacts; Construct-class obligations map to the verification plan rows (92); enforcement-class violations map to Low or Medium by impact. This extension lives here so the design ladder is not silently reused outside its scope.

Algorithm complexity: not applicable (process document; the round loop is the algorithm and each round is bounded by the document set, O(pages) in review reading).

Invariant enforcement classes for this document: 1, 2, 3, and 5 are Audit (checked by the documentation pipeline and the round records); 4 is Construct, verified by the round record itself (R2-R5-11).

Roles (R2-R5-7): the reviewers as above; the spec owner (the revision committer) writes dispositions, approves exception records per THPCS 52.3 with the approval recorded in the round record, and owns the freeze decision; the standards owner governs the four standards and is outside this protocol's authority.

Reviewer domains and their primary standard surface:
1. R1 Scheduling and execution contexts: THPCS Parts IV and XII; documents 20, 40, and the scheduling portions of 15.
2. R2 Memory and allocation: THPCS Part III and CEP-SMT-01; documents 10, 15, and the memory portions of 50 and 55.
3. R3 ABI, assembly, and target: THPCS Parts V, VI, VII; documents 30, 50, 52, 70, and the ABI table.
4. R4 Security and verification evidence: THPCS Parts VIII and IX, CEP-SMT-01; document 80 and the evidence classes everywhere.
5. R5 Claims, qualification, and documentation: THPCS Part XI, the documentation standard, the product inventory; document 00, 90, and all documents for structure.

**Invariants**
1. Every finding has a unique permanent ID; findings are never renumbered.
2. Every finding receives a disposition before the next round starts; no finding is dropped silently.
3. Reviewer text is recorded verbatim; owner text (dispositions) is attributed to the owner.
4. A revision is only called frozen under the freeze rule; the word frozen never appears otherwise.
5. Each round record states the exact commit hash reviewed.

**Integration Points**
Depends on: all documents in `doc/`, the four standards at the repository root.
Depended on by: the release process (design freeze is a gate for implementation funding of a component).
Signatures at the boundary: none; this protocol operates on documents only.

**Known Limitations**
The protocol reviews design documents; it does not review code, which does not exist yet. Rounds are sequential; there is no partial review of a subset of documents. The protocol has no authority over the standards; a finding that requires changing a standard is recorded as Info with a recommendation to the standards owner. The round records list them and the count grows as rounds add them (R8-R5-9): R1-R4-22 and R1-R5-27 (round 1), R2-R5-14 (round 2), and the round-7 standards findings (R7-R1-22, R7-R1-23, R7-R2-16, R7-R2-17, R7-R3-25, R7-R4-26, R7-R4-27, R7-R5-13).
