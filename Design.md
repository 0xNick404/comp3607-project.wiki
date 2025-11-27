# Design Patterns

## Facade

#### Usage



#### Justification



## Factory

#### Usage



#### Justification



## Observer

#### Usage



#### Justification



## State

#### Usage

Gameplay Logic (GameState.java, GameEngine.java, PlayerTurnState.java, SelectQuestionState.java, AskQuestionState.java, AcceptAnswerState.java, CheckAnswerState.java, UpdateScoreState.java, GameOverState.java)

#### Justification



## Strategy

#### Usage

File Parsing (FileParserStrategy.java, FileParserContext.java, CSVFileParser.java, JSONFileParser.java, XMLFileParser.java)

#### Justification

The game supports multiple file formats (CSV, JSON and XML), with each format requiring a different parsing algorithm, but the output (a list of Question objects) is the same. The strategy design pattern allows the program to swap between CSV, JSON or XML parsing strategies based on the selected file, without modifying game logic. Each file format parser (CSVFileParser, JSONFileParser, XMLFileParser) contains only the logic relevant to that format, improving readability and testability. The parser is chosen at runtime depending on the file extension, which is the Strategy pattern's intent.


# SOLID Principles

## Single Responsibility Principle

A class should have only one reason to change.

## Open/Closed Principle

Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.

## Liskov's Substitution Principle

Derived or child classes must be substitutable for their base or parent classes

## Interface Segregation Principle

Do not force any client to implement an interface which is irrelevant to them.

## Dependency Inversion Principle

High-level modules should not depend on low-level modules. Both should depend on abstractions.