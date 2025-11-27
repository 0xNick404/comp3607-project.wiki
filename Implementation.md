# Windows Environment Setup and Execution Instructions

## Requirements

- JDK 21 or newer
- Apache Maven 3.9.11
- Git

## Installation

### JDK 21

First check to see if you have Java installed and the version
```
java -version
```

If you do not have JDK 21 or newer installed you can visit [Oracle](https://www.oracle.com/java/technologies/downloads/) to install

### Apache Maven 3.9.11

First check to see if you have Apache Maven installed and the version
```
mvn -v
```

If you do not have Apache Maven 3.9.11 installed you can visit [Apache Maven](https://maven.apache.org/download.cgi) to install

### Git

First check to see if you have Git installed
```
git --verion
```

If you do not have Git installed you can visit [Git](https://git-scm.com/book/ms/v2/Getting-Started-Installing-Git) to install

## Usage

### 1. Clone the Repository
```
git clone https://github.com/0xNick404/comp3607-project.git
cd comp3607-project
```

### 2. Build the Application
```
mvn clean install
mvn package
mvn site
```

### 3. Run the Game
```
java -jar target/comp3607-jeopardy-1.0-SNAPSHOT.jar
```

- Open Summary Report After the Game

The following commands will open the summary report with your system's default application for the file type:

- **PDF**:
    ```
    start jeopardy_report.pdf
    ```

- **TXT**:
    ```
    start jeopardy_report.txt
    ```

- **DOCX**:
    ```
    start jeopardy_report.docx
    ```

- Open Process Mining Log Report After the Game

The following command will open the process mining log report with your system's default application for the file type (CSV):
  
    start game_event_log.csv

### 4. Run Unit Tests
- Run All Tests
    ```
    mvn test
    ```

- Run Specific Test Classes
    ```
    mvn test -Dtest=class_name
    ```

- Run Specific Test Class Methods
    ```
    mvn test -Dtest="class_name#method_name"
    ```

### 5. Generate JavaDoc Documentation
```
mvn javadoc:javadoc
```

- Open HTML Document
    ```
    start target\site\apidocs\index.html
    ```


# File Format Details

## Game Files:

**CSV**:
```
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Functions,300,"What is the return type of int add(int a, int b)?",int,void,double,none,A
```

**JSON**:
```
[
    {
        "Category": "Functions",
        "Value": 300,
        "Question": "What is the return type of int add(int a, int b)?",
        "Options": {
            "A": "int",
            "B": "void",
            "C": "double",
            "D": "none"
        },
        "CorrectAnswer": "A"
    }
]
```

**XML**:
```
<JeopardyQuestions>
    <QuestionItem>
        <Category>Functions</Category>
        <Value>300</Value>
        <QuestionText>What is the return type of int add(int a, int b)?</QuestionText>
        <Options>
            <OptionA>int</OptionA>
            <OptionB>void</OptionB>
            <OptionC>double</OptionC>
            <OptionD>none</OptionD>
        </Options>
        <CorrectAnswer>A</CorrectAnswer>
    </QuestionItem>
</JeopardyQuestions>
```

## Summary Report Files:

**PDF**:
```
UWI COMP3607 JEOPARDY GAME - FINAL REPORT

Generated: 2025-11-26 12:45:30

  

================================================================================

  

FINAL SCORES

  

RANK   PLAYER NAME                                  SCORE

1      John Doe \*\*\* WINNER! \*\*\*               $2400

2      Sarah                                        $1800

3      Mike                                         $1200

4      Alicia                                       $900

  

================================================================================

  

TURN BY TURN HISTORY

  

TURN   PLAYER        CATEGORY          VALUE       ANSWER       RESULT                 TOTAL

1      John Doe         Functions       $300         A          CORRECT (+300)         300

2      Sarah             Loops          $400         B          WRONG (-400)          -400

3      Mike             Arrays          $200         C          CORRECT (+200)         200

4      John Doe         Functions       $500          D         CORRECT (+500)         800

5      Alicia           Recursion       $300          C          WRONG (-300)          -300

6      Sarah            Strings         $600          A          CORRECT (+600)          200

7      Mike             Pointers        $100          D          WRONG (-100)            100

  

================================================================================

```

**TXT**:
```
UWI COMP3607 JEOPARDY GAME - FINAL REPORT

Generated: 2025-11-26 12:45:30

  

================================================================================

  

FINAL SCORES

  

RANK   PLAYER NAME                                  SCORE

1      John Doe \*\*\* WINNER! \*\*\*               $2400

2      Sarah                                         $1800

3      Mike                                          $1200

4      Alicia                                         $900

  

================================================================================

  

TURN BY TURN HISTORY

  

TURN   PLAYER           CATEGORY              VALUE        ANSWER               RESULT                 TOTAL

1      John Doe          Functions             $300          A                  CORRECT (+300)         300

2      Sarah             Loops                 $400          B                   WRONG (-400)         -400

3      Mike              Arrays                 $200         C                   CORRECT (+200)        200

4      John Doe          Functions              $500         D                   CORRECT (+500)        800

5      Alicia            Recursion              $300         C                   WRONG (-300)         -300

6      Sarah             Strings               $600          A                   CORRECT (+600)        200

7      Mike              Pointers              $100          D                   WRONG (-100)          100

  

=================================================================================

```

**DOCX**:
```
UWI COMP3607 JEOPARDY GAME - FINAL REPORT

Generated: 2025-01-01T14:22:10

  

============================================================

                     FINAL SCORES

============================================================

  

RANK   PLAYER NAME                 SCORE

1      John Doe \*\*\* WINNER! \*\*\*    2400

2      Sarah                       1800

3      Mike                        1200

4      Alicia                      900

  

------------------------------------------------------------

  

============================================================

                 TURN BY TURN HISTORY

============================================================

  

TURN   PLAYER          CATEGORY             VALUE   RESULT            TOTAL

1      John Doe        Functions            $300    CORRECT (+300)    300

2      Sarah          Loops                $400    WRONG (-400)      -400

3      Mike            Arrays               $200    CORRECT (+200)    200

4      John Doe        Functions            $500    CORRECT (+500)    800

5      Alicia           Recursion            $300    WRONG (-300)      -300

6      Sarah           Strings              $600    CORRECT (+600)    200

7      Mike            Pointers             $100    WRONG (-100)      100

  

------------------------------------------------------------

```

## Process Mining Event Log File:

**CSV**:
```
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
```
