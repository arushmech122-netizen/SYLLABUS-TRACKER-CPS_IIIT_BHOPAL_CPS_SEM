# Syllabus Tracker — IIIT Bhopal (CSE-CPS, Sem 2)

A lightweight, serverless, single-file web application to track exam preparation and syllabus progress for **B.Tech Computer Science & Engineering (Cyber Physical Systems) — Semester 2** at **IIIT Bhopal**.

Organized around **dependency-ordered Primary (high-focus) and Secondary (light-focus) syllabus chunks** rather than rigid daily time slots.

---

## Official Courses & Syllabus Coverage (Sem 2)

Based on the IIIT Bhopal CSE (CPS) scheme and exam records:

- **`CSE(CPS)-2001` — Engineering Mathematics - II**
  - Differential equations, multivariable/vector calculus, series & transforms (verify exact module split against the current scheme PDF)
- **`CSE(CPS)-2002` — Discrete Structure**
  - Sets, relations, functions; propositional & first-order logic; algebraic structures & Boolean algebra; counting, recurrence relations & generating functions; graph theory
- **`CSE(CPS)-2003` — Digital Logic and Design**
  - Number systems, Boolean algebra, combinational & sequential circuits, state tables/diagrams, logic families (verify exact module split)
- **`CSE(CPS)-2004` — Data Structure and Algorithms**
  - Complexity analysis, memory management, arrays, stacks, queues, linked lists, trees/BST/AVL, graphs, searching, sorting, hashing & B-trees
- **`CSE(CPS)-2005` — Object Oriented Programming**
  - Classes, inheritance, polymorphism, interfaces/packages, exception handling, collections/generics & I/O (verify language/module sheet for your batch)

---

## Features

- **Priority Color-Coding:** Separates **Primary (high-focus)** chunks from **Secondary (light-focus)** chunks.
- **Dependency-Ordered Chunks:** Tracks prerequisite topics before dependent modules instead of locking you into fixed daily hours.
- **Zero Dependencies / Serverless:** Runs directly in the browser as a single HTML file with Tailwind CSS and vanilla JavaScript.
- **Persistent Progress:** Stores checkmarks locally in the browser via `localStorage`.

---

## Tech Stack

- **HTML5**
- **Tailwind CSS** (CDN)
- **Vanilla JavaScript** (`localStorage`)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
