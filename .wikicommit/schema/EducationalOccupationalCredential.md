---
wikicommit:
  base: https://schema.org/EducationalOccupationalCredential
  provenance: generate-interactive
  granularity:
    - Create a new page for each named credential a person can earn — a certification, an exam-based qualification, or a badge — when the source states independent facts about it (who it is for, its level, how it is earned). Each level of a tiered credential family (e.g. Foundations and Professional) is its own page, since each has its own exam, audience and requirements
    - A credential named only in a list or a navigation menu, with nothing stated about it beyond its name, is an incidental mention — WikiLink it if it has a page, and do not create one for it
    - "Do not record the exam fee, exam format or passing score in properties even when the source states them — they change between the source's retrieval and the reader's visit. Write them in the body, saying which source stated them and when it was retrieved"
    - Prefer schema:Organization for the body that issues or recognizes the credential, and link it through recognizedBy rather than describing the issuer on the credential's page
    - Boundary — an EducationalOccupationalCredential is the credential itself, something a person is awarded. The course, learning path or study material that prepares for it is not the credential, and neither is the general skill area it covers; use DefinedTerm for a skill or knowledge domain treated as a concept, and HowTo for a preparation procedure the reader follows step by step
title: ""
type: "schema:EducationalOccupationalCredential"
lang: ""
sources: []
tags: []

properties:
  description: ""
  credentialCategory: ""
  educationalLevel: ""
  recognizedBy: []
  competencyRequired: []
  url: ""
---

```text
READER QUESTIONS (EducationalOccupationalCredential)
Readers: someone deciding whether to pursue the credential, or preparing for it and wanting to
know what it involves.
1. What is it — what kind of credential, who issues it, and what it attests?
2. Who is it for — the roles or audience it targets, and who is eligible to take it?
3. Where does it sit in its family — its level, and how it relates to other credentials from the
   same issuer (a table when there are several along the same dimensions)?
4. What does it cover — the knowledge and skills a candidate must demonstrate?
5. How is it earned — the exam, its cost and format, and how to register, as the source states
   them and when?
6. How can a candidate prepare — the official courses, exam guides or other material the source
   points to?
7. What does holding it give — recognition, validity period, or programme benefits the source
   names, including any it says it does not count toward?
```
