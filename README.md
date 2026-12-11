# School Result Processing System (Windows Tkinter Apps)

## Programs
1. `Student_Entry.py` — Program 1: add, update, delete and view student marks. Saves `input.csv`.
2. `Result_Processing.py` — Program 2: validates input, calculates total and percentage, separates pass/fail, and generates a merit list.

## Requirements
- Windows 10/11
- Python 3.10 or newer
- Tkinter (included with standard Windows Python installer)

No third-party Python packages are required.

## Run
Open Command Prompt in this folder:

```bash
python Student_Entry.py
```

Enter student details and marks, then click **Add Student**. The application saves `input.csv`.

Then run:

```bash
python Result_Processing.py
```

Choose `input.csv` if needed, set the minimum pass mark (default 33 out of 100 per subject), and click **Process Results**.

Generated files are saved in `Output/`:
- `passed.csv`
- `fail.csv`
- `meritlist.csv`
- `invalid_records.csv`

A processing history is appended to `Logs/processing_log.txt`.

## Input CSV format
The supplied `input.csv` uses these exact headers:

`Roll_No,Student_Name,Class,Section,Hindi,English,Maths,Science`

The current version uses four subjects, each out of 100. To change subjects or maximum marks, update `SUBJECTS` and the corresponding form/validation logic in both programs.

## Result rules
- A student passes only if every listed subject mark is at least the configured passing mark.
- A student failing one or more subjects goes to `fail.csv`.
- Invalid records (missing/non-numeric marks, marks outside 0–100, blank identity fields, duplicate roll number) go to `invalid_records.csv`, not pass/fail.
- Merit list contains passed students only.
- Merit ranking uses percentage descending. Equal percentages share the same rank (competition ranking: 1, 1, 3).

## DFD (Level 0 / Context Diagram)
```mermaid
flowchart LR
    S[School Staff / Operator] -->|Student details and marks| P((School Result Processing System))
    P -->|Student marks file| D1[(input.csv)]
    D1 -->|Student marks| P
    P -->|Passed records| D2[(passed.csv)]
    P -->|Failed records| D3[(fail.csv)]
    P -->|Ranked passed students| D4[(meritlist.csv)]
    P -->|Invalid row report and log| D5[(invalid_records.csv / processing log)]
    S -->|Run processing| P
    P -->|Summary and preview| S
```

## DFD (Level 1)
```mermaid
flowchart TB
    A[Operator] -->|Enter / edit / delete student| P1((1.0 Student Marks Entry))
    P1 -->|Save records| D1[(input.csv)]
    A -->|Start processing and pass mark| P2((2.0 Validate Input))
    D1 -->|Raw student rows| P2
    P2 -->|Invalid rows| D4[(invalid_records.csv)]
    P2 -->|Valid rows| P3((3.0 Calculate Total and Percentage))
    P3 -->|Calculated records| P4((4.0 Decide Pass / Fail))
    P4 -->|Passed records| D2[(passed.csv)]
    P4 -->|Failed records| D3[(fail.csv)]
    D2 -->|Passed student data| P5((5.0 Rank Merit List))
    P5 -->|Ranked records| D5[(meritlist.csv)]
    P2 --> P6((6.0 Write Processing Log))
    P3 --> P6
    P4 --> P6
    P5 --> P6
    P6 --> D6[(processing_log.txt)]
```

## ER Diagram
The project is CSV-based, so these are logical entities and relationships (not database tables). A student has multiple subject marks; each subject mark belongs to one student and one subject. Each processed result belongs to one student and one processing run.

```mermaid
erDiagram
    STUDENT ||--|{ MARK : has
    SUBJECT ||--o{ MARK : defines
    STUDENT ||--o{ RESULT : receives
    PROCESSING_RUN ||--o{ RESULT : produces
    STUDENT ||--o| MERIT_ENTRY : may_receive
    PROCESSING_RUN ||--o{ MERIT_ENTRY : ranks

    STUDENT {
        string Roll_No PK
        string Student_Name
        string Class
        string Section
    }
    SUBJECT {
        int Subject_ID PK
        string Subject_Name
        float Maximum_Marks
        float Passing_Marks
    }
    MARK {
        string Roll_No FK
        int Subject_ID FK
        float Marks_Obtained
    }
    PROCESSING_RUN {
        int Run_ID PK
        datetime Processed_At
        float Passing_Mark
        string Input_File
    }
    RESULT {
        string Roll_No FK
        int Run_ID FK
        float Total
        float Maximum
        float Percentage
        string Result_Status
        string Failed_Subjects
    }
    MERIT_ENTRY {
        string Roll_No FK
        int Run_ID FK
        int Rank
        float Percentage
    }
```

## Important note
The ER diagram models the logical data even though the first implementation stores records in CSV files. `invalid_records.csv` is also generated so rejected input rows are visible rather than silently discarded.
