**Design Patterns Used:**

**Strategy:**  

1.  TXTReportGenerator(Concrete Strategy)

2. PDFReportGenerator(Concrete Strategy)

3. DocxReportGenerator(Concrete Strategy)

4. ReportGenerator(Strategy Interface)

5. FileParserStrategy(Interface)

6. CSVFileParser

7. JSONFileParser

8. XMLFileParser

9. FileParserContext

**Facade:**

1. ReportExecutor

**Factory:**

1. PlayerFactory

2. PlayerInitFactory

3. ParserFactory

4. RandomFileFactory

**State:**

1. GameEngine

2. GameOverState

3. GameState(Interface)

4. PlayerTurnState

5. SelectQuestionsState

6. UpdateScoreState

7. CheckAnswerState

8. AskQuestionState

9. AcceptAnswerState
