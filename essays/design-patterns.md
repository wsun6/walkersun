---
layout: essay
type: essay
title: "Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-3
published: true
labels:
  - Software Engineering
  - Learning
---

Design patterns are solutions commonly reused in software engineering that provide guidelines and outline patterns in problems. It is similar to having a blueprint for something instead of starting from the ground up every time something needs to be designed. For example, building a house requires the construction of many different aspects, and would be a mountain of a task to design a new house every time one needs to be built. By using design patterns, the foundation, plumbing, electricity, and structure of the house are all predetermined through previous experience. Solutions and discoveries in the past can be reused to save time and effort when moving forward with new projects. These aren't limited to technical problems either, as issues with teamwork are also applicable. Disagreements between team members can be resolved with an established process, and workflows can be ironed out before work starts. These design patterns pop up everywhere and can make the design process progress smoother.

In the context of the final project, design patterns are used constantly throughout the structure of the website. The final project is a website that UH Manoa students can use to share notes and other study materials between each other. The website contains multiple features that have some overlap in structure, leading to some patterns between them popping up. For example, each post is displayed using a note card structure shown below, which contains important information that the user would want to know.
```typescript
<NoteCard
  id={note.id}
  title={note.title}
  author={author}
  course={course}
  semester={note.semester}
  showActions={true}
/>
```
This note card is used on multiple pages and is therefore reused constantly when designing new pages. The same component can be even used differently through the showActions property, which can be changed to display some buttons depending on the circumstance. The project also uses an imported library, which is one of the most common forms of design patterns. Prisma is used to communicate with the SQL database, and is implemented to save an enormous amount of time and effort. A single client is able to be reused, which helps to centralize the database and reduce unnecessary database connections.

Developing a larger application has taught me that getting code to work is only part of the challenge. Organizing code so that it remains understandable, reusable, and maintainable is equally important. Design patterns provide a foundation for achieving these goals. Whether it is sharing a database client, composing reusable interface components, responding to state changes, or separating application responsibilities, established design principles help developers avoid solving the same problems repeatedly.
