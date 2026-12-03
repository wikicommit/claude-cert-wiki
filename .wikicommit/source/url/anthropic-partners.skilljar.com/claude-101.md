---
source:
  type: url
  url: 'https://anthropic-partners.skilljar.com/claude-101'
  hash: sha256:d483aea5d8999b60de5c127b51340f278b06a43185116e8944deab12d7e7f195
  license:
  lang: 'en'

schema:
status: pending
last_generated_at:
extracted_tokens: 1738
generated_pages: []
failed_pages: []
---


## Deferred Reason

Pass 2b type candidate awaiting a person: schema:Course. Motivating entity: "Claude 101" (a named, free Anthropic Partner Academy course on using Claude for everyday work tasks, with a stated curriculum covering projects, artifacts, skills, connectors, enterprise search and research, and a certificate of completion). schema:Course's description/provider/syllabusSections/teaches/coursePrerequisites/educationalCredentialAwarded properties map onto the course's stated purpose, audience, prerequisites and curriculum directly, whereas the installed schema:DefinedTerm would treat a specific named course as an abstract term and schema:HowTo would misread a curriculum as reader-followed steps; schema:EducationalOccupationalCredential's own granularity rule says a preparatory course is not the credential.
