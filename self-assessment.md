---
layout: default
title: Professional Self-Assessment
---

# Professional Self-Assessment

When I started the Computer Science program at SNHU, I was already writing code for a living, but most of what I knew came from figuring things out on the job. The program filled in the parts I had skipped. It gave me the theory behind the tools I was already using, and it pushed me to prove my decisions with tests, measurements, and documentation instead of instinct. Building this ePortfolio in the capstone pulled all of that together. It showed me that my strengths lean toward back-end engineering and secure design, and it confirmed the direction I want to take after graduation, which is a software engineering role with a focus on security.

## Collaborating in a Team Environment

A lot of my teamwork experience comes from outside the classroom. I handle the technical side of SERPreme, a web design and SEO business I run with my wife. She works directly with clients, and I turn what she hears from them into working websites and tools, so we are constantly trading requirements, feedback, and fixes. In my current role doing contract IT support for a Massachusetts state agency, I work alongside other technicians and staff, sharing tickets and handing off issues so nothing gets lost.

In the capstone I tried to work the way a team would expect. Every enhancement was built on its own branch, merged through a pull request, and tagged so the original version stays intact next to the enhanced one. Each repository has a README that explains how to set up and run the project. My code review followed the same idea, walking through existing code the way I would in a real team review and pointing out bugs and risks before changing anything.

## Communicating with Stakeholders

Tech support has taught me more about communication than any class. Most of the people I help are not technical, and they do not care why something broke. They want to know if it is fixed and what to do next. Explaining problems in plain terms without talking down to anyone is something I do every day. The same goes for SERPreme clients, who are small business owners that need a website that works but have no interest in how it is built.

The program gave me practice on the written side. My narratives for each enhancement explain technical decisions for both developers and non-technical readers, and my recorded code review walks through each artifact in a way someone could follow without opening the code.

## Data Structures and Algorithms

CS 300 had me build a course planner around a binary search tree, which was my first real look at how the choice of data structure changes the cost of every operation. CS 370 took that in a different direction with machine learning. I trained a deep Q-learning agent to find a path through a maze and saw how settings like the learning rate decided whether a model learned anything at all.

My CS 330 enhancement is where this came together. The original collision detection checked every circle against every brick, which is O(n × m). I replaced that with a uniform grid so each circle only checks the bricks near it. With 5,000 circles, the grid version ran about 13 times faster with 32 bricks and about 66 times faster with 512 bricks. More than the speedup itself, I learned to back up a performance claim with Big-O analysis and real benchmarks instead of assuming one approach is better.

## Software Engineering and Databases

CS 465 was my first time building a full stack application from end to end, with an Express and MongoDB back end, a REST API, and an Angular admin app. It taught me to think about each layer separately and about the contract between them. It also taught me not to trust a guide blindly. The course materials targeted an older version of Angular than the one I was running, so I had to read the current documentation and adapt.

For my software design enhancement, I rebuilt my CS 320 contact, task, and appointment services as a layered Spring Boot REST API with input validation, consistent error responses, and 49 automated tests. For databases, I enhanced my CS 340 Grazioso Salvare dashboard with compound and unique indexes, schema validation, an atomic counter for record numbers, and aggregation pipelines that do the heavy lifting inside MongoDB instead of in Python. Running explain() before and after showed the main dashboard queries going from scanning all 10,000 documents to examining fewer than 20 each.

## Security

Security is the area I most want to grow in, and it showed up across the program. In CS 305 I ran an OWASP dependency check on a Spring Boot project and found 186 known vulnerabilities across 10 outdated libraries, including one on CISA's Known Exploited Vulnerabilities list. That assignment changed how I look at every pom.xml and package file I touch. The same course had me find and fix an expression injection flaw where raw user input went straight into a parser.

I carried that mindset into all three enhancements. The CS 320 API uses JWT authentication, BCrypt password hashing, and role-based access, and it returns a 404 when a user requests someone else's record so it never confirms that the record exists. The CS 340 dashboard no longer has hardcoded credentials, runs with MongoDB authorization turned on and three least-privilege users, and refuses updates or deletes that would hit every record by accident.

## How the Artifacts Fit Together

The three artifacts in this portfolio come from different courses and different languages, but together they show the range of work I want to do as an engineer. The CS 320 enhancement shows how I design and secure a service. The CS 330 enhancement shows how I analyze an algorithm and prove an improvement with measurements. The CS 340 enhancement shows how I design a database around the way it is actually used while keeping it locked down. Java, C++, and Python each show up once, which reflects that I can work in whatever a project needs.

Each artifact on the [home page](./) includes the original code, the enhanced code, and a narrative explaining what I changed and why. The code review video walks through all three in their original state, so you can see where each one started.
