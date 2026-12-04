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

In the context of the final project, design patterns are used constantly throughout the structure of the website. The final project is a website that UH Manoa students can use to share notes and other study materials between each other. The website contains multiple features that have some overlap in structure, leading to some patterns between them popping up. For example,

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
