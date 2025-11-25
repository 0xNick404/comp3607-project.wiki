### Project Overview

This project is a fully featured **Multi-Player Jeopardy Game** implemented in **Java**, supporting **1–4 players** and offering a modular, extensible architecture. Question data is dynamically loaded from **CSV**, **JSON**, and **XML** sources, enabling easy expansion or customization of game content.

A built-in **Process Mining Log** records all player actions and game events, supporting analytics, auditing, and debugging. At the end of each game session, reports can be automatically generated in **TXT**, **PDF**, or **DOCX** formats through a flexible, pluggable **Report Generator** framework.

***


### Design Goals and Architecture

The system is structured to showcase strong **Object-Oriented Design** and the use of industry-standard engineering practices. Major guiding principles include:

- **SOLID Principles**\
  Ensuring high cohesion, loose coupling, and clear separation of responsibilities.

- **Modularity & Extensibility**\
  Each subsystem—game engine, question parsers, log manager, and report generators—is independently interchangeable and easy to extend.

- **Design Patterns**\
  Patterns such as **Strategy**, **Factory**, and **State** **Method** are applied to create flexible behaviors (e.g., loading different file formats or generating different report types).

- **Automated Testing**\
  Comprehensive JUnit test cases validate key components including question parsing, state transitions, scoring logic, log creation, and report output.

***


### Key Features

- **Multi-User Gameplay (1–4 Players)**\
  Fully interactive Jeopardy-style gameplay with buzzing, answering, scoring, and Final Jeopardy mode.

- **Multi-Format Question Loading**\
  Automatically load question banks from:

  - CSV files

  - JSON documents

  - XML datasets

- **Process Mining Log**\
  Every decision, buzz event, question selection, answer result, and score change is recorded for traceability.

- **Report Generation Engine**\
  Export complete game summaries—including rankings, scores, and turn-by-turn history—as:

  - **TXT**

  - **PDF**

  - **DOCX**\
    Thanks to a clean report generator interface, additional formats can be added with minimal effort.

- **Clean, Maintainable Architecture**\
  Components are organized for readability, clear responsibility boundaries, and future growth.

