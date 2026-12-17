# Changelog — RecordWeb Protocol (RWP)

All notable changes to this specification are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [0.1.1] – 2026-12-17

Implemented CfC 14 outcomes. See
- [RWP#63](https://github.com/recordweb/rwp/issues/63)


## [0.1.0] – 2026-12-05

Breaking Change: DID method renamed from `did:rwp` to `did:rec`. All hashes and proofs in the examples and Annexes A and B were recalculated.

Implemented CfC 13 outcomes. See
- [RWP#54](https://github.com/recordweb/rwp/issues/54)
- [RWP#55](https://github.com/recordweb/rwp/issues/55)
- [RWP#56](https://github.com/recordweb/rwp/issues/56)
- [RWP#57](https://github.com/recordweb/rwp/issues/57)
- [RWP#59](https://github.com/recordweb/rwp/issues/59)
- [RWP#60](https://github.com/recordweb/rwp/issues/60)

Discussion issue [RWP#56](https://github.com/recordweb/rwp/issues/56) led to #57.

## [0.0.17] – 2026-11-18

Implemented CfC 12 outcomes. See
- [RWP#44](https://github.com/recordweb/rwp/issues/44)
- [RWP#45](https://github.com/recordweb/rwp/issues/45)
- [RWP#46](https://github.com/recordweb/rwp/issues/46)
- [RWP#47](https://github.com/recordweb/rwp/issues/47)
- [RWP#48](https://github.com/recordweb/rwp/issues/48)
- [RWP#49](https://github.com/recordweb/rwp/issues/49)


## [0.0.16] – 2026-11-09

recordEndpoint as Array, to match published schemas
- [RWP#55](https://github.com/recordweb/rwp/issues/55)


## [0.0.15] – 2026-11-09

Editorial:
- Consistency Part IV
- Root Schemas


## [0.0.14] – 2026-11-06

Editorial:
- Consistency Part III


## [0.0.13] – 2026-11-05

Editorial:
- Consistency Part II


## [0.0.12] – 2026-11-02

Editorial:
- Consistency Part I


## [0.0.11] – 2026-10-30

Implemented CfC 11 outcomes. See
- [RWP#37](https://github.com/recordweb/rwp/issues/37)
- [RWP#39](https://github.com/recordweb/rwp/issues/39)
- [RWP#41](https://github.com/recordweb/rwp/issues/41)
- [RWP#42](https://github.com/recordweb/rwp/issues/42)

Editorial:
- Restructure Chaptures


## [0.0.10] – 2026-10-22

Implemented CfC 10 outcomes. See
Citizen autonomy:
- [RWC#5](https://github.com/recordweb/rwc/issues/5)


## [0.0.9] – 2026-10-06

Implemented CfC 8 outcomes. See 
Optional Service-Block:
- [RWP#28](https://github.com/recordweb/rwp/issues/28)

Editorial:
- Version update, wording, syntax


## [0.0.8] – 2026-10-05

Implemented CfC 6 outcomes. See 
Verifier Model:
- [RWP#1](https://github.com/recordweb/rwp/issues/1)
- [RWP#2](https://github.com/recordweb/rwp/issues/2)
- [RWP#3](https://github.com/recordweb/rwp/issues/3)

Editorial:
- Version update, wording, syntax


## [0.0.7] – 2026-09-15

Implemented CfC 4 outcomes. See 
DID:
- [RWP#23](https://github.com/recordweb/rwp/issues/23)
- [RWP#27](https://github.com/recordweb/rwp/issues/27)

GNR:
- [RWP#24](https://github.com/recordweb/rwp/issues/24)
- [RWP#25](https://github.com/recordweb/rwp/issues/25)
- [RWP#26](https://github.com/recordweb/rwp/issues/26)

SI:
- [RWP#22](https://github.com/recordweb/rwp/issues/22)

Conformance:
- [RWP#17](https://github.com/recordweb/rwp/issues/17)

Editorial:
- Version update


## [0.0.6] – 2026-08-31

- Editorial: Complete restructuring RWP without new normative changes.


## [0.0.5] – 2026-08-24

Implemented CfC 2 outcomes. See 
- [RWP#5](https://github.com/recordweb/rwp/issues/5)
- [RWP#6](https://github.com/recordweb/rwp/issues/6)
- [RWP#12](https://github.com/recordweb/rwp/issues/12)
- [RWP#13](https://github.com/recordweb/rwp/issues/13)
- [RWP#14](https://github.com/recordweb/rwp/issues/14)
- [RWP#15](https://github.com/recordweb/rwp/issues/15)
- [RWP#19](https://github.com/recordweb/rwp/issues/19)
- Editorial: References in bikeshed-syntax


## [0.0.4] – 2026-08-14

- Implemented CfC 1 outcomes. See [RWC#11](https://github.com/recordweb/rwc/issues/11) and [RWP#12](https://github.com/recordweb/rwp/issues/12).
- Editorial: References in bikeshed-syntax


## [0.0.3] – 2026-08-06

Editorial: required standards and references

This version refines the way RWP lists and references external standards, in order to distinguish clearly between technical dependencies and conceptual/contextual frameworks:

- Narrowed Section 2.3 (“Required standards”) to include only those standards that are technically required for RWP conformance (e.g. DID Core, JSON Canonicalization Scheme, Ed25519, JSON Schema). Conceptual and contextual standards such as ISO 15489, ISO 14721 (OAIS), and national frameworks (e.g. eCH-0164) are no longer listed as “required”.
- Cleaned up the RWP bibliography.

These changes simplify the dependency landscape for implementers: RWP now lists only its true technical requirements, while keeping conceptual relationships to archival and records management standards in the descriptive sections and in RWC.


## [0.0.2] – 2026-08-04

Editorial alignment between RWC and RWP:

- RWC §11.3: aligned metadata field names to camelCase (`accessPolicy`, `deletionRegime`)
- RWP §9.5: corrected pseudocode return types and restored missing bracket
- RWP §14.1: removed duplicate chapter reference in Level 2 conformance list
- Both documents: added explicit `Version: 0.0.2` in Bikeshed metadata


## [0.0.1] — 2026-06-26

### Added
- Initial draft version: all 14 chapters and Annexes A–C
- Chapter 2: Record Identity (DID), `did:rwp` method specification
- Chapter 3: Record Structure, snapshot definition, minimum metadata set
- Chapter 4: Payload and Formats, multi-representation, archival-grade formats
- Chapter 5: Record Types and Schemas, SchemaRecord, core Record types
- Chapter 6: States and Transitions, finalisation requirements
- Chapter 7: Version Graph (DAG), branches, merges, cross-Record merges
- Chapter 8: Case Specification, hard/soft links, Merkle root calculation
- Chapter 9: Integrity and Hashing Procedures, SHA-256, RFC 8785, Ed25519
- Chapter 10: Optional Ledger Anchoring (Hyperledger Fabric)
- Chapter 11: Access Control Delegation Framework
- Chapter 12: Federation, DNS-analogous namespace model
- Chapter 13: Payload Deletion, DeletionRecord protocol
- Chapter 14: Conformance Requirements (Level 1 and Level 2)
- Annex A: Normative JSON Schemas (Snapshot, CaseRecord, DeletionRecord)
- Annex B: Reference Implementation Notes (non-normative)
- Annex C: Change Log

### Notes
- Published baseline: https://doi.org/10.5281/zenodo.20475345
- Not yet approved for production implementations
