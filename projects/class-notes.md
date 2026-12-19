---
layout: project
type: project
title: "UH Class Notes"
image: img/vacay/Screenshot 2026-12-18 211117.png
date: 2026-12-18
published: true
labels:
  - Next.js
  - React
  - TypeScript
  - PostgreSQL
  - Prisma
  - Software Engineering
summary: "A collaborative web application that allows University of Hawaii students to share, discover, and manage class notes."
---

## UH Class Notes

### Project Overview

Taking effective notes is an important part of succeeding in college. However, students may miss lectures, struggle to understand certain topics, or benefit from seeing another student's perspective. UH Class Notes was developed to address these challenges by providing a centralized platform where University of Hawaii students can share and discover class notes.

The application organizes notes using a card-based interface that displays information such as the title, course, semester, author, and a preview image. Students can browse available notes and select individual cards to view additional information.

### My Contributions

My primary contribution was developing the note card interface and implementing features for creating, displaying, editing, and deleting notes. I worked on connecting the front end components to the database so that notes could be retrieved and displayed dynamically. I also implemented a personal notes page that allows users to manage their own submissions. To protect user content, editing and deleting notes are restricted to the original author. Additionally, I worked on file upload functionality, allowing students to attach images and documents to their notes.

### Technical Implementation

The application was developed using Next.js, React, and TypeScript. PostgreSQL was used to store user information and notes, while Prisma provided an interface for interacting with the database. Reusable React components were used to maintain consistency across the application. For example, the NoteCard component is shared between the public notes page and the personal notes page, with different permissions and actions depending on where it is displayed.

### Challenges and Lessons Learned

One of the most challenging aspects of this project was integrating file uploads with the database. Changes to the database schema required corresponding updates to Prisma models, server actions, and frontend components. Through debugging these issues, I gained a better understanding of database migrations, authentication, server-side programming, and the relationship between frontend and backend development.

Working on this project also reinforced the importance of reusable components, version control, and communication within a software development team.

### Conclusion

UH Class Notes demonstrates how software engineering can address a practical problem within a university community. Developing this application strengthened my full-stack development skills and gave me valuable experience building a collaborative, database-driven web application.
