# Design Patterns

## Facade

#### Usage
Report(ReportExecutor)


#### Justification
The Facade pattern is used to make report generation easier and cleaner for the rest of the system. Instead of requiring other classes to know which report generator to create or how each format works, the ReportExecutor provides one simple method that handles everything. This hides the complexity of choosing strategies and managing errors, reduces duplication, and makes the code easier to maintain. Using a Facade keeps the system more organized and ensures that all report generation goes through one straightforward entry point.


## Factory

#### Usage
FileParser(ParserFactory,RandomFileFactory)

Player(PlayerFactory,PlayerInitFactory)




#### Justification
The factories are used to simplify how the system handles different file types. Instead of the rest of the code deciding whether to use a CSV, JSON, or XML parse ,or how to pick a random file,the factories handle all of this in one place. This keeps file-handling code clean, avoids repeating the same logic everywhere, and makes it easy to add new file formats later without changing other parts of the program.

The factories make it easier to create and initialize players by putting all the setup rules in one location. This means the game does not need to worry about how players are built or what starting values they need. If the game adds new player types or changes how players are initialized, those changes only happen in the factory classes, keeping the rest of the system simple and consistent.





## Observer

#### Usage
Logging(EventListener,SimpleEventListener,EventPublisher,SimpleEventPublisher,EventRecord,CSVEventLogger,LogHelper)



#### Justification

The Observer pattern is used so the game can notify multiple parts of the system whenever something happens. The EventPublisher sends updates, and any listener like SimpleEventListener or CSVEventLogger can respond automatically. This means the publisher doesn’t need to know about the listeners, making the system flexible and easy to extend. It also keeps event handling organized and makes logging and tracking easier as the game grows.



## State

#### Usage

Gameplay Logic (GameState.java, GameEngine.java, PlayerTurnState.java, SelectQuestionState.java, AskQuestionState.java, AcceptAnswerState.java, CheckAnswerState.java, UpdateScoreState.java, GameOverState.java)

#### Justification

Without the State pattern, the GameEngine must check the current game phase using numerous if/else statements, making the class harder to read and more prone to errors.

## Strategy

#### Usage

File Parsing (FileParserStrategy.java, FileParserContext.java, CSVFileParser.java, JSONFileParser.java, XMLFileParser.java)

Report( TXTReportGenerator(Concrete Strategy),PDFReportGenerator(Concrete Strategy),DocxReportGenerator(Concrete Strategy),ReportGenerator(Strategy Interface))


#### Justification

The game supports multiple file formats (CSV, JSON and XML), with each format requiring a different parsing algorithm, but the output (a list of Question objects) is the same. The strategy design pattern allows the program to swap between CSV, JSON or XML parsing strategies based on the selected file, without modifying game logic. Each file format parser (CSVFileParser, JSONFileParser, XMLFileParser) contains only the logic relevant to that format, improving readability and testability. The parser is chosen at runtime depending on the file extension, which is the Strategy pattern's intent.

The Strategy pattern is used in the report-generation subsystem to support multiple output formats—TXT, PDF, and DOCX—each implemented as a separate class that defines its own algorithm for generating a report. This pattern is appropriate because it eliminates the need for large conditional blocks, keeps each formatting algorithm isolated, and allows new formats to be added without modifying existing code, thereby satisfying the Open/Closed and Single Responsibility principles. 


# SOLID Principles

## Single Responsibility Principle

A class should have only one reason to change.

The Single Responsibility Principle is followed because each part of the reporting system has one clear job. The ReportGenerator interface only defines the rule for generating a report. The concrete classes like DocxReportGenerator and PDFReportGenerator focus only on creating their specific file types using their required libraries. Meanwhile, the ReportExecutor handles the overall workflow, such as choosing the file path and dealing with errors. This keeps formatting logic separate from execution logic, ensuring each class has only one reason to change.


## Open/Closed Principle

Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.

The implementation of the file parsing follows the Open/Closed Principle because if new file formats are added to the project, only a new parser implementing the strategy interface is needed. No changes to the current parsers will be required.

The State Design pattern used for the gameplay logic also follows the Open/Closed Principle, as adding a new state involves creating a new state class without needing to modify the existing state classes or the main context class.

## Liskov's Substitution Principle

Derived or child classes must be substitutable for their base or parent classes.

## Interface Segregation Principle

Do not force any client to implement an interface which is irrelevant to them.

## Dependency Inversion Principle

High-level modules should not depend on low-level modules. Both should depend on abstractions.