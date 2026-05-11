# AI Context Engineering Task Board

An AI-native software engineering project exploring context engineering, memory banks, reusable workflows, and spec-driven development using React, TypeScript, and Vite.

---

# Module 03 — Context Engineering: Memory Banks

This repository was created as part of EPAM Module 03:
"Context Engineering: Memory Banks"

The primary goal of this lab was to understand how structured project context improves AI-assisted software development.

Instead of repeatedly explaining the project to AI tools, we designed a persistent memory system that helps AI understand:

- project architecture
- coding conventions
- workflows
- domain terminology
- development expectations

---

# What We Built

We created a complete memory bank system for the project.

## Memory Bank Structure

```txt
memory-banks/
├── architecture/
│   └── overview.md
├── conventions/
│   └── coding-standards.md
├── domain/
│   └── glossary.md
├── workflows/
│   └── development-process.md
└── README.md

memory-bank-impact.md


What Each Memory Bank Does
1. Architecture Overview
---Documents:

React + Vite + TypeScript stack
folder structure
component architecture
localStorage persistence
Drag & Drop architecture
system design decisions

Purpose:
Helps AI understand how the system is structured.

2. Coding Standards

Defines:

strict TypeScript rules
naming conventions
hooks usage
accessibility requirements
formatting expectations
project consistency rules

Purpose:
Ensures AI-generated code follows team standards.

3. Domain Glossary

Defines project-specific concepts such as:

Task
Column
Board
DnD
Snap-back
useTasks
personas

Purpose:
Prevents AI from misunderstanding project terminology.

4. Development Workflow

Documents:

epic dependency chains
development flow
testing expectations
branching logic
deployment workflow
implementation process

Purpose:
Teaches AI how the team works.

Memory Bank Impact Test

One of the most important parts of the lab was validating the actual impact of memory banks.

We compared AI-generated outputs:

WITHOUT Memory Banks

Problems observed:

generic code
wrong architecture
inconsistent naming
missing accessibility
incorrect persistence logic
poor project alignment
WITH Memory Banks

Improvements observed:

project-aware output
correct architecture
correct naming conventions
proper hooks usage
localStorage integration
accessibility support
workflow alignment
