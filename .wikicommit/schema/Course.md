---
wikicommit:
  base: https://schema.org/Course
  provenance: generate-interactive
  granularity:
    - Create a new page for each named course or training programme a learner can take — one with its own title, provider and stated curriculum, learning outcomes, prerequisites or audience. Separate editions of the same material offered for different platforms or audiences (e.g. one course per cloud provider) are each their own page when the source gives each its own title and description
    - A course named only in a list, a navigation menu or a learning-path outline, with nothing stated about it beyond its name, is an incidental mention — WikiLink it if it has a page, and do not create one for it
    - "The individual lessons, modules and quizzes inside a course are not courses: describe them in the course's own page (a summary of its curriculum), and give a concept the course teaches its own page under its own type only when the source states independent facts about that concept, not merely a lesson title naming it"
    - "The course is the subject, not the web page that lists it. A course catalogue or course landing page is a continuously updated resource, so the page describes the course as the source states it at retrieval and says so, rather than treating the listing page as a dated work of its own"
    - Boundary — a Course is a learning offering a person takes. The certification, exam or badge a course prepares for or awards is not the course; use schema:EducationalOccupationalCredential for that and link to it. A skill or knowledge area the course covers is not the course either; use schema:DefinedTerm for it, and schema:HowTo for a procedure the reader follows step by step
title: ""
type: "schema:Course"
lang: ""
sources: []
tags: []

properties:
  description: ""
  provider: ""
  coursePrerequisites: []
  teaches: []
  audience: []
  url: ""
---

```text
READER QUESTIONS (Course)
Readers: someone deciding whether to take the course, or looking up what it covers before or
while studying it.
1. What is this course — who offers it, what it sets out to teach, and in what form (video,
   hands-on exercises, self-paced or scheduled)?
2. Who is it for — the roles or level of learner it targets?
3. What should a learner know or have before starting — prerequisites, accounts, tools?
4. What does it cover — its modules or sections in order, and the main topics of each (a table
   or list when there are several)?
5. What will a learner be able to do afterwards — the stated learning outcomes?
6. How is learning checked, and what does finishing give — quizzes, a final assessment, a
   certificate, or a credential it prepares for?
7. How does it stand among related courses — what it builds on, what follows it, and which
   other courses cover overlapping material?
```
