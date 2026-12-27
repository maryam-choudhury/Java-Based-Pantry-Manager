# Mindful Consumption | Java-Based Pantry Manager

**CS 335: Software Engineering | Spring 2025**

**Java Development · Object-Oriented Programming · Software Architecture · Recommendation Algorithms · Agile/Scrum**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Eclipse IDE](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=flat-square&logo=eclipseide&logoColor=white)
![Java Swing](https://img.shields.io/badge/Java_Swing-GUI-ED8B00?style=flat-square)
![jsoup](https://img.shields.io/badge/jsoup-Web_Scraping-4CAF50?style=flat-square)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS_Selectors-1572B6?style=flat-square&logo=css3&logoColor=white)
![CSV](https://img.shields.io/badge/CSV-Data_Persistence-217346?style=flat-square)
![UML](https://img.shields.io/badge/UML-System_Design-7952B3?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat-square&logo=confluence&logoColor=white)
![Agile](https://img.shields.io/badge/Agile-Scrum-0052CC?style=flat-square)

## Overview

Mindful Consumption is a Java-based pantry management application that I developed in collaboration with two teammates as part of my CS 335 Software Engineering course.

The application helps users manage food inventory, reduce food waste, and discover recipes based on available ingredients, dietary preferences, allergies, and preferred ingredient substitutions.

My primary contributions involved **UML and software architecture design, recommendation algorithm development, web scraping, allergen and substitution logic, data persistence, and application integration.** Throughout the semester, I also worked across four software engineering roles: Software Designer, Programmer, Tester, and Scrum Master.

This independent portfolio repository consolidates documentation of my contributions across the two original collaborative repositories and contains a snapshot of our final application.

**[Final Project Presentation](https://github.com/maryam-choudhury/Java-Based-Pantry-Manager/blob/main/CS335Capstone-newmain/CS335%20Final%20Presentation%202025.pdf) | [Original Capstone Repository](https://github.com/maryam-choudhury/CS335Capstone) | [Earlier Development History](https://github.com/maryam-choudhury/MindfulConsumption/commits/week5)**

## Table of Contents

- [Technical Skills & Technologies](#technical-skills--technologies)
- [Individual Contributions](#individual-contributions)
- [Purpose](#purpose)
- [Application Features](#application-features)
- [Technical Implementation](#technical-implementation)
  - [Recipe Recommendation & Personalization](#recipe-recommendation--personalization)
  - [Web Scraping](#web-scraping)
  - [Allergen Detection & Substitutions](#allergen-detection--substitutions)
  - [Software Architecture & Data Persistence](#software-architecture--data-persistence)
- [Repository History](#repository-history)
- [Repository Index](#repository-index)
- [Running the Application](#running-the-application)
- [Final Project Presentation](#final-project-presentation)
- [Acknowledgements](#acknowledgements)

## Technical Skills & Technologies

The following reflects the technologies and skills I applied and developed through individual implementation, technical research, testing, and collaborative development.

| Technical Area | Skills & Technologies |
| --- | --- |
| **Programming & OOP** | Java, encapsulation, abstraction, object composition, constructor overloading, method overriding, generics |
| **Software Engineering & Architecture** | UML class diagrams, requirements analysis, domain modeling, modular design, software development life cycle (SDLC), feature integration, refactoring |
| **Algorithms & Data Structures** | Rule-based recommendation systems, fuzzy substring matching, numerical scoring, sorting, filtering, duplicate detection, arrays, ArrayList, HashMap, HashSet, nested collections |
| **Functional Programming Concepts** | Lambda expressions, custom comparators, predicate-based filtering, collection operations |
| **Web Scraping & Data Integration** | jsoup, HTTP requests, HTML parsing, DOM traversal, CSS selectors, URL extraction, structured data extraction |
| **Data Processing & Persistence** | CSV parsing, serialization and deserialization, file-based storage, object reconstruction, delimiter-based parsing, string manipulation, data synchronization |
| **Java Standard Libraries** | Java Collections Framework, Java I/O, BufferedReader, FileReader, FileWriter, PrintWriter, LocalDate, DateTimeFormatter |
| **User Interface Development** | Java Swing, JOptionPane, graphical dialogs, dropdown menus, command-line interfaces, menu-driven navigation, input validation |
| **Software Testing & Debugging** | Manual functional testing, feature integration testing, exception handling, regression troubleshooting, bug resolution |
| **Development Tools & Version Control** | Eclipse IDE, JDK, external JAR dependencies, Java Build Path, Git, GitHub, collaborative repository management |
| **Agile & Project Management** | Scrum, sprint planning, product backlogs, task delegation, technical leadership, Atlassian Confluence |
| **Product Design & Personalization** | Market research, feature prioritization, scope management, user-centered design, configurable recommendation systems, accessibility considerations |

## Individual Contributions

### Software Architecture & Design

- Designed the initial UML class diagram, establishing class relationships, application structure, data requirements, and anticipated functionality.
- Created a preliminary product backlog and translated team discussions into structured development tasks.
- Helped define the application's scope and establish its core functionality.

### Recommendation Algorithm Development

- Developed a personalized recipe recommendation algorithm that calculates ingredient match percentages against a user's pantry inventory.
- Implemented configurable match thresholds, fuzzy ingredient matching, recipe filtering, and descending-order ranking using Java collections and lambda expressions.
- Integrated recipe recommendations with the application's notification system.

### Web Scraping & External Data Integration

- Developed category-based recipe retrieval from Budget Bytes using jsoup, HTTP requests, HTML parsing, and CSS selectors.
- Integrated dietary preference-based recipe retrieval for vegan, vegetarian, and unrestricted preferences.
- Converted externally retrieved recipe data into structured Java objects and addressed scraping performance through selector adjustments and retrieval limits.

### Allergen Detection & Ingredient Substitutions

- Designed and implemented rule-based allergen filtering and customizable ingredient substitution functionality.
- Developed an allergen expansion mechanism using maps, sets, and nested collections to associate broad allergy categories with specific ingredients.
- Implemented reusable fuzzy matching functions, user-controlled filtering, allergen warnings, and inline substitution annotations.

### Data Persistence & Application Integration

- Extended CSV serialization and deserialization to preserve user preferences, recipe match thresholds, allergies, and ingredient substitutions between sessions.
- Developed delimiter-based parsing for reconstructing nested Java collections from flat CSV files.
- Troubleshot issues involving data restoration, notification formatting, duplicate notifications, and substitution-related application crashes.

### Agile Development & Technical Collaboration

- Rotated through Software Designer, Programmer, Tester, and Scrum Master responsibilities.
- Facilitated sprint planning, task delegation, meeting documentation, and development coordination using Confluence.
- Reviewed collaborative implementations, helped resolve technical blockers, and contributed to the final project presentation.

## Purpose

### Application Objective

We developed Mindful Consumption to help users make better use of their existing food inventory while accommodating individual dietary needs.

The application combines pantry management, meal planning, expiration reminders, and personalized recipe recommendations to address food waste and simplify everyday food management.

### Academic Objective

The project provided practical experience developing a complete Java application within a collaborative Agile/Scrum environment.

Throughout the semester, we rotated through software design, programming, testing, and Scrum Master roles to gain experience across the software development life cycle.

## Application Features

| Feature | Description |
| --- | --- |
| **User Profiles** | Username-based registration, profile lookup, and restoration of saved preferences. |
| **Pantry Management** | Track food items, quantities, categories, and expiration dates. |
| **Recipe Recommendations** | Recommend and rank recipes based on available pantry ingredients. |
| **Configurable Match Thresholds** | Customize the minimum ingredient match percentage required for recommendations. |
| **Web Scraping** | Retrieve recipe titles, ingredients, and instructions from Budget Bytes. |
| **Dietary Preferences** | Select recipe sources based on vegan, vegetarian, or general preferences. |
| **Allergen Filtering** | Identify potential allergens and optionally exclude matching recipes from displayed recommendations. |
| **Ingredient Substitutions** | Store preferred ingredient alternatives and display corresponding annotations. |
| **Notifications** | Generate expiration reminders and recipe match notifications. |
| **Shopping List** | Add, remove, and manage shopping list items. |
| **Persistent Storage** | Preserve user profiles, pantry inventories, settings, notifications, and shopping lists through CSV files. |
| **User Interface** | Combine command-line menus with Java Swing dialogs and dropdowns. |

## Technical Implementation

### Recipe Recommendation & Personalization

The recommendation algorithm compares recipe ingredients against the user's pantry inventory and calculates a match percentage.

**Match Percentage = (Matching Ingredients / Total Recipe Ingredients) × 100**

Users can select a minimum match threshold of 10%, 30%, 50%, 60%, 80%, or 100%, with 60% as the default.

Recipes meeting the selected threshold are filtered according to allergen preferences and ranked by ingredient match percentage.

```mermaid
flowchart TD
    A[User Profile] --> B[Dietary Preferences]
    A --> C[Pantry Inventory]
    A --> D[Allergies and Substitutions]
    B --> E[Recipe Retrieval]
    E --> F[Ingredient Matching]
    C --> F
    F --> G[Calculate Match Percentage]
    G --> H[Apply Match Threshold]
    D --> I[Allergen Filtering]
    H --> I
    I --> J[Rank Recommendations]
    J --> K[Personalized Recipe View]
```

To accommodate variations in ingredient descriptions, I implemented case-insensitive, bidirectional substring matching. This allows an inventory entry such as `onion` to match an externally retrieved ingredient description such as `1 medium yellow onion, diced`.

### Web Scraping

The application uses jsoup to retrieve and parse HTML documents from Budget Bytes.

| CSS Selector | Extracted Data |
| --- | --- |
| `div.archive-post-listing article a` | Recipe URLs |
| `h1.entry-title` | Recipe titles |
| `li.wprm-recipe-ingredient` | Ingredients |
| `div.wprm-recipe-instruction-text` | Preparation instructions |

Extracted data is converted into Java `Recipe` objects and incorporated into the recommendation workflow.

### Allergen Detection & Substitutions

Allergen categories are expanded into related ingredient terms using Java maps and sets. The application then uses fuzzy matching to identify potential allergens within recipe ingredient descriptions.

Ingredient substitutions are represented through a nested collection:

```java
Map<String, List<String>> substitutions;
```

Users can define ingredient alternatives, which are displayed alongside matching ingredients when viewing recipes.

### Software Architecture & Data Persistence

The application follows an object-oriented architecture with dedicated Java classes for user profiles, pantry inventories, food items, recipes, notifications, and persistent storage.

I designed the initial UML class diagram during the planning stages of the project, establishing class relationships, data requirements, and anticipated functionality.

#### Application File Architecture

The following diagram illustrates how the primary Java source files interact within the implemented application.

```mermaid
flowchart TD
    D["Driver.java<br/>Application Entry Point"]

    U["User.java<br/>User Profiles and Preferences"]
    P["Pantry.java<br/>Inventory and Ingredient Matching"]
    F["FoodItem.java<br/>Food Attributes and Expiration Dates"]
    R["recipes.java<br/>Recipe Retrieval and HTML Parsing"]
    RM["RecipeMatch.java<br/>Recipe Match Scores"]
    N["Notifications.java<br/>Notification Messages"]
    C["CSV.java<br/>Data Persistence"]
    B["Budget Bytes<br/>External Recipe Source"]

    D -->|Manages Profiles| U
    D -->|Loads Recipes| R
    D -->|Ranks Recommendations| RM
    D -->|Saves and Loads Data| C
    U -->|Contains| P
    U -->|Stores| N
    P -->|Contains| F
    P -->|Generates Expiration Alerts| N
    RM -->|References| R
    R -->|Retrieves HTML via jsoup| B
    C -->|Reconstructs User State| U
```

`Driver.java` coordinates the application's workflows, while the remaining classes handle domain-specific functionality, external data retrieval, and persistent storage.

The repository also contains `Scrape.java`, an earlier standalone scraping implementation retained for reference and manual testing. Recipe scraping was subsequently integrated into `recipes.java`.

#### Data Persistence Workflow

The application uses CSV-based storage to maintain user information and application state across sessions.

I extended the persistence functionality to accommodate additional user-specific data structures, including dietary preferences, recommendation thresholds, allergies, and ingredient substitutions.

```mermaid
flowchart TD
    A["Persistent CSV Files"] --> B["Read Files Using Java I/O"]
    B --> C["Parse CSV Fields"]
    C --> D["Reconstruct Java Objects and Collections"]
    D --> E["Application Session"]
    E --> F["Update User Preferences and Application State"]
    F --> G["Serialize Objects and Nested Collections"]
    G --> H["Write Updated Data to CSV"]
    H --> A
```

The persistence layer uses Java's standard file I/O libraries, including `BufferedReader`, `FileReader`, `FileWriter`, and `PrintWriter`, alongside try-with-resources and exception handling.

#### Persistent Data Structure

```mermaid
flowchart LR
    U["User Profile"]

    U --> P["Profile and Preferences"]
    U --> I["Pantry Inventory"]
    U --> N["Notifications"]
    U --> S["Shopping List"]

    P <-->|Load / Save| A["users.csv"]
    I <-->|Load / Save| B["pantry.csv"]
    N <-->|Load / Save| C["notifications.csv"]
    S <-->|Load / Save| D["shoppinglist.csv"]
```

Each CSV file stores different components of the user's application state, which are reconstructed and associated with the corresponding user profile during application startup.

#### Serialization of Nested Collections

One of the technical challenges I addressed was representing nested Java collections within flat CSV files.

Ingredient substitutions, for example, are represented in memory using:

```java
Map<String, List<String>> substitutions;
```

To preserve these associations between sessions, I implemented delimiter-based serialization.

```text
milk:oat milk|soy milk;butter:olive oil|plant-based butter;
```

The application uses semicolons to separate ingredient entries, colons to distinguish ingredients from their alternatives, and vertical bars to separate individual substitutions.

During deserialization, these values are parsed and reconstructed into a Java map.

```mermaid
flowchart TD
    A["Java Map of Ingredients and Substitution Lists"]
    B["Serialize Using Delimiters"]
    C["Store in users.csv"]
    D["Read Saved CSV Field"]
    E["Parse Ingredient Keys and Substitution Values"]
    F["Reconstruct Map and Lists"]

    A --> B --> C --> D --> E --> F
```

This implementation provided practical experience with data modeling, nested collections, serialization, deserialization, string processing, Java file I/O, and persistent application state management.

## Repository History

Development of this project took place across two collaborative repositories that I originally created and maintained during the semester.

| Repository | Purpose |
| --- | --- |
| [MindfulConsumption](https://github.com/maryam-choudhury/MindfulConsumption) | Initial development repository containing earlier implementations and collaborative contributions. |
| [CS335Capstone](https://github.com/maryam-choudhury/CS335Capstone) | Subsequent development repository containing the final integrated application. |
| [Java-Based-Pantry-Manager](https://github.com/maryam-choudhury/Java-Based-Pantry-Manager) | Independent portfolio repository highlighting my contributions across both stages of development. |

We initially developed the application within MindfulConsumption. After encountering repository configuration issues, we transitioned to CS335Capstone to continue collaborative development.

Since both original repositories were already maintained under my GitHub account, I created this independent portfolio repository rather than a conventional fork. It uses a snapshot of the final CS335Capstone codebase, with expanded documentation consolidating my contributions throughout the semester.

The original repositories remain unchanged and preserve the historical commit attribution and collaborative development process.

```mermaid
flowchart LR
    A["MindfulConsumption<br/>Initial Development"]
    B["CS335Capstone<br/>Final Application"]
    C["Java-Based-Pantry-Manager<br/>Portfolio Repository"]
    A -->|Repository Migration| B
    B -->|Codebase Snapshot| C
```

Historical contributions can be reviewed through the [earlier development commits](https://github.com/maryam-choudhury/MindfulConsumption/commits/week5) and the [final collaborative repository](https://github.com/maryam-choudhury/CS335Capstone).

## Repository Index

The following index covers the application's individual and collaborative implementations.

### Java Source Files

| File | Description |
| --- | --- |
| `Driver.java` | Application entry point, menu navigation, recommendation algorithms, allergen filtering, substitution logic, and settings. |
| `User.java` | User profiles, dietary preferences, match thresholds, allergies, substitutions, and user-specific application state. |
| `Pantry.java` | Pantry inventory management, fuzzy ingredient matching, and expiration notifications. |
| `FoodItem.java` | Food item attributes, date processing, expiration logic, and CSV-compatible representation. |
| `recipes.java` | Recipe class, web scraping, HTML parsing, category-based retrieval, and recipe data extraction. |
| `RecipeMatch.java` | Recipe objects and corresponding ingredient match percentages. |
| `Notifications.java` | Notification messages, object equality, hash codes, and string representation. |
| `CSV.java` | Data persistence, CSV parsing, serialization, and Java object reconstruction. |
| `Scrape.java` | Earlier standalone scraping implementation retained for reference and manual testing. |

### Key Methods Associated With My Contributions

| Source File | Relevant Methods |
| --- | --- |
| `Driver.java` | `viewSuggestedRecipes()`, `viewAllRecipes()`, `viewRecipeDetails()`, `fuzzyMatch()`, `expandAllergens()`, `updateAllergies()`, `updateSubstitutions()`, `updateDietaryPreferences()` |
| `Pantry.java` | `hasIngredient()` |
| `recipes.java` | `loadScrapedRecipes()`, `scrapeRecipe()` |
| `CSV.java` | `loadUsersFromCSV()`, `exportUsersToCSV()` |

### Data Files & Documentation

| File | Description |
| --- | --- |
| `users.csv` | User profiles and personalization settings. |
| `pantry.csv` | Persistent pantry inventory data. |
| `notifications.csv` | User notification messages. |
| `shoppinglist.csv` | Persistent shopping list entries. |
| [README.md](./README.md) | Technical overview, individual contributions, and repository documentation. |
| [CS335 Final Presentation 2025.pdf](https://github.com/maryam-choudhury/Java-Based-Pantry-Manager/blob/main/CS335Capstone-newmain/CS335%20Final%20Presentation%202025.pdf) | Final project presentation, technical implementation, screenshots, and application demonstrations. |

Some application data files may need to be initialized locally during setup.

## Running the Application

### Requirements

- Java Development Kit (JDK 11 or later)
- Eclipse IDE or a compatible Java development environment
- [jsoup Java library](https://jsoup.org/download)
- Internet connection for web scraping
- Desktop environment supporting Java Swing

### Setup

1. Clone or download this repository.
2. Import the Java project into Eclipse.
3. Configure the jsoup JAR within the project's Java Build Path, if needed.
4. Ensure the required CSV files are available in the application's working directory.
5. Run `Driver.java` as a Java application.

This application is preserved as an academic software engineering project. External website scraping, data file initialization, and certain application workflows may require additional configuration or refinement.

The allergen matching functionality is experimental and should not be relied upon for medical or food safety decisions.

## Final Project Presentation

The final presentation provides a visual overview of the application, including its purpose, market research, core functionality, software implementation, and feature demonstrations.

It includes screenshots of the recommendation system, configurable match thresholds, allergen warnings, ingredient substitutions, pantry management, and Java Swing components.

**[View Final Project Presentation (PDF)](https://github.com/maryam-choudhury/Java-Based-Pantry-Manager/blob/main/CS335Capstone-newmain/CS335%20Final%20Presentation%202025.pdf)**

## Acknowledgements

This project was completed in collaboration with my teammates as part of the CS 335 Software Engineering course in Spring 2025.

The application reflects our collaborative work across software design, development, testing, and Agile project management. This independent portfolio repository highlights my individual contributions and the technical experience I gained throughout the project.

For additional information regarding the original team project, collaborative development process, historical commits, and individual team member contributions, please refer to the original repositories:

- [MindfulConsumption | Initial Development Repository](https://github.com/maryam-choudhury/MindfulConsumption)
- [CS335Capstone | Final Collaborative Repository](https://github.com/maryam-choudhury/CS335Capstone)
