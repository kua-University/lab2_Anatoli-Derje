# Lab 2 Report: Uncovering Version Control Systems, SDLC Tools, and Agile Methodologies

Course: Software Engineering  
Group Members: Anatoli Dereje (@anatolidereje696-lang), Anawar Abdela (@anawarabdela49-sudo)  
Organization: kua-University  
Date: December 29, 2026  

---

## 1. Overview
In this lab, our group independently completed hands-on exercises covering Git and GitHub version control, SDLC modeling tools (UML diagrams and code linters), and Agile Scrum sprint planning. Below is a concise summary of the technical challenges we encountered across the three topics and how we resolved them.

---

## 2. Challenges Encountered & Solutions

### Topic 1: Version Control Systems (Git & GitHub)
* Challenges: Setting up the remote origin URL accurately from Git Bash (fatal: 'origin' does not appear to be a git repository), resolving command typos (checkout vs. chechout) that temporarily placed commits onto main instead of the feature branch, and handling Windows line-ending warnings (LF will be replaced by CRLF).
* Solutions: We verified remote links using git remote -v, created and pushed feature-add-content properly, merged the Pull Request on GitHub, and synchronized the local main branch using git pull origin main.

### Topic 2: SDLC Tools (UML Diagrams & Code Linters)
* Challenges: Navigating Draw.io's interface modes to locate diagramming tools, ensuring accurate UML notation (actors vs. use cases, class visibility/multiplicity between User and Task, and decision branches in the login activity flow), and identifying formatting/naming violations in the unlinted JavaScript snippet (sayhello).
* Solutions: We used PlantUML inside Draw.io to generate standardized Use Case, Class, and Activity diagrams cleanly, exported them as PNGs, and refactored the JavaScript function to follow camelCase naming (sayHello), proper indentation, spacing, and semicolon rules.

### Topic 3: Agile Methodologies (Mock Agile Sprint)
* Challenges: Writing User Stories strictly from an end-user perspective (*"As a [user], I want [goal], so that [benefit]"*) rather than technical implementation steps, prioritizing features objectively, and breaking larger stories into realistic time-estimated tasks.
* Solutions: We applied the MoSCoW prioritization method to separate core MVP features (authentication, product listing, cart, checkout) from secondary enhancements, split signup into UI, validation, database, and testing tasks with hourly estimates, and tracked them across Backlog, Todo, In Progress, and Done.

---

## 3. Conclusion
Completing all three exercises reinforced how version control, visual system modeling, automated code quality checks, and iterative Agile planning work together in modern collaborative software engineering.
