---
layout: essay
type: essay
title: "Final Project Idea"
# All dates must be YYYY-MM-DD format!
date: 2026-11-05
published: true
labels:
  - Software Engineering
  - Nextjs
---

Authors: Kenneth Chun, Brian Joseph, Caden Sato, Walker Sun

# Idea 1

## Overview
The University of Hawai‘i at Mānoa hosts numerous events weekly, including club meetings, academic workshops, guest lectures, cultural events, and research projects. Currently, information regarding these events is distributed across multiple departmental websites, social media pages, email lists, and physical bulletin boards.

## Approach
Mānoa Happenings is a event aggregation application designed for the UH Mānoa community. It provides a single platform where clubs, academic departments, research groups, or students can post events. For students, the application filters and displays events based on their individual preferences, ensuring they only see opportunities relevant events.

## Mockup page ideas
Landing Page: A standard homepage introducing the application. It prioritizes appearances with pictures and a short explanation about the website and then displaying buttons that take the user to other parts of the website such as their profile and a list of every event.

Event Page: A page with a complete list of every event in the database. Filters for events based on major, date, and other variables would exist to narrow down all the events to only ones that are relevant to the user.

User Dashboard: Shows events that the user has tagged themselves as particularly interesting. This data is saved to their account. The user dashboard would also include two tabs showing events that they created and upcoming events that they are participating in.

Event Details: Each event would be clickable to expand and display more details about the event. The event thumbnail would only show a picture and a brief description, and the event details will show more specific information to the event.

Create Event: This page would be within the user dashboard and require the user to be logged in to access. This page would show a template to the user to create an event post that would then be displayed on the Events Page. Events would be able to be deleted from this page as well once they are completed.

## Use case ideas
Use Case 1 (Personalized Discovery): A logged-in user navigates to their dashboard. The system reads the user's saved profile preferences and dynamically filters the event feed to display relevant upcoming events, automatically hiding unrelated content.

Use Case 2 (Peer Event Creation): A user decides to host an event. They access the event creation form, input the required details (title, time, location, category), and submit the form. The system validates the input, adds the event to the database, and immediately surfaces it on the dashboards of other users whose profile tags match the event's category.

Use Case 3 (Unified Feed Aggregation): The system processes a mixed database of events posted by both individual students and university staff. When a user views their feed, the application aggregates these diverse event types into a single, unified list, prioritizing them based on the user's individual preference.

## Beyond the basics
Allow the user to add their email to their account to let the website send email reminders about what events are upcoming or new events that include their interested tags.

Send invites to users when a new event is created. Such as when a club starts a new event, all members are notified through the website to let them know the relevant details.

# Idea 2

## Overview
The Problem
Students at UH Mānoa often have a hard time finding reliable study materials for their specific classes. General note-sharing websites are full of ads, require paid subscriptions, or contain notes that do not match what our local professors actually teach. 

The Solution
NoteShare Mānoa is a simple, free website built specifically for UH students. Users must register with a valid @hawaii.edu email address. This keeps the site safe and focused on our campus. Students can upload, search, and rate class notes, study guides, and project examples. The site organizes all materials by course number, semester, and professor name so students can find exactly what they need.

## Mockup Page Ideas
Home Page: A clean page built with Bootstrap 5 that explains what the site does. It features a large button to "Sign in with UH Email".

Course Search Page: A page with a search bar and filters. Users can type in a class (like "ICS 314") and filter the results by semester or professor. The results show a list of available notes with their average user rating.

Note Viewing Page: A page where users can read or download a specific document. On the side, there are buttons to upvote or downvote the note, leave a comment, and save it to their personal account.

User Profile Page: A page that shows the notes a student has uploaded, the notes they have saved, and the classes they are currently taking.

## Use Case Ideas

Catching Up on Missed Work: Alex misses a week of ICS 314. Alex logs in, searches for "ICS 314", filters by the current semester, and downloads the highest-rated notes to see what was covered in class.

Sharing Helpful Materials: Maria does well on her MATH 241 midterm. She uploads her study guide as a PDF, tags it with the correct professor's name, and earns points when other students find it helpful and upvote it.

Personalized Experience ("Special Sauce"): John logs into the site. Because he previously selected "ICS 314" and "MATH 241" as his current classes in his profile settings, the home page automatically shows him new notes uploaded for those specific classes. The site changes based on his individual saved data.

## Beyond the Basics
If we have extra time, we plan to add these features:

Searchable Handwritten Notes: Use a tool to read text from images of handwritten notes so users can search for specific words inside them.

Upload Rewards: A simple points system that gives users a higher rank or a badge when their uploaded notes receive many upvotes, encouraging people to share good materials.

Collaborative Study Guides: Allow multiple students to edit a single text document together before finals week.

Accessibility Tools: Add a button to read text notes out loud for students who prefer listening or have visual difficulties.
