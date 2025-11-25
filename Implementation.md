**Implementation Summary:**

1. **Data Loading:**

Reads CSV, JSON, and XML using independent loader classes with validation.\
Handles:Missing fields, Incorrect formatting ,Empty categories

2. **GamePlay Logic:**

 Supports 1–4 players.\
&#x20;Automatically cycles turns.\
&#x20;Validates numeric categories and dollar values.\
&#x20;Tracks:Correct answers,Incorrect answers,Final scores

3. **Process Mining Logic:**

Every action is logged:Question selected, Player buzz-in, Correct/incorrect, Score updates ,Game end\
Format: CSV\
Columns include timestamps, event type, and player ID

4. **Report Generation:**

Three formats are supported:

- TXT (basic text)

- PDF (iText)

- Docx (Apache POI)

All show:Player scores,Turn By Turn History,Winner,Session duration


