# Project memory

## Product intent & audience

- Run Dse Paper Studio (by Kyle Bbg): generates mock HKDSE English Language Paper 1 Question-Answer Books as A4 pages (vite-react, StackBlitz-hosted).
- Papers model the real DSE structure: Part A (compulsory) plus optional Parts B1 ("EASY SECTION") / B2 ("DIFFICULT SECTION"); questions include MC and True/False/Not Given grids.
- Has a Teacher Answer Key Mode that highlights correct answers (used to drive answer-marker styling).
- Audience: teachers/students producing realistic, print-ready HKDSE practice papers.

## Brand personality & voice

- Authenticity to the real HKDSE exam paper is the core goal — layout, typography, and wording mimic the official Q&A book.
- Formal, exam-register copy (e.g., "Answers written in the margins will not be marked.", paper codes like "2024-DSE-ENG LANG 1-A-1").

## Visual design & UX direction

- **Page 1 header** (above main question frame): 3-column grid — left: bold sans-serif (Arial/Helvetica) exam title lines ("HKDSE {year} / ENGLISH LANGUAGE / PAPER 1 PART A / QUESTION-ANSWER BOOK"); center: thin black bordered square with large bold Part letter and centered subtitle inside (COMPULSORY / EASY SECTION / DIFFICULT SECTION); right column intentionally empty. No candidate-number boxes, barcodes, or instruction line.
- **Main frame (every Q&A page):** question content wrapped in a 1px solid black rectangle. Instruction line + total marks (e.g., "(42 marks)") at top of frame on page 1.
- **Outside-frame margin text:** vertical text reading upward, vertically centered, on left and right margins; horizontal warning below bottom-left of frame — all "Answers written in the margins will not be marked."
- **Footer:** paper code bottom-left, page number centered, at very bottom of page.
- **Question styling:** Times New Roman/serif for questions and instructions inside the frame; MC (A/B/C/D) and T/F/NG answer grids use hollow circles (○) instead of square checkboxes; Teacher Answer Key Mode fills/highlights the correct circle in red.
- **Print:** @media print rules keep frame and margin texts accurate at A4 with no cut-offs; pagination capacities tuned for the added frame/margin chrome (long papers may spill to an extra page; live page count in status bar reflects this).

## Decisions, constraints & rationale

- Strictly replicate official HKDSE Paper 1 visuals minus candidate numbers/barcodes (explicitly excluded).
- Frame + external margin warnings chosen over prior layout to match authentic paper chrome; obsolete margin/footer-warning CSS rules and unused page class removed.
- Circle markers chosen for exam authenticity; red-filled circle is the answer-key visual convention.

## Open questions & assumptions

- Exam year/title lines are templated (assistant output showed 2026 vs request's 2024) — confirm year is parameterized from paper data.
- Exact marks/instruction text per paper assumed to come from paper configuration, not hardcoded.
- Pagination behavior on very long papers may need further tuning as content grows.