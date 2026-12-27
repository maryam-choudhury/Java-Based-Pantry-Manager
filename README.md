# Mindful Consumption | Pantry Manager Application

**CS 335: Software Engineering | Spring 2025**

**Java Application Development · Object-Oriented Programming · Software Architecture · Recommendation Algorithms · Agile/Scrum**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Eclipse IDE](https://img.shields.io/badge/Eclipse_IDE-2C2255?style=flat-square&logo=eclipseide&logoColor=white)
![Java Swing](https://img.shields.io/badge/Java_Swing-GUI-ED8B00?style=flat-square)
![jsoup](https://img.shields.io/badge/jsoup-Web_Scraping-4CAF50?style=flat-square)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS_Selectors-1572B6?style=flat-square&logo=css3&logoColor=white)
![CSV](https://img.shields.io/badge/CSV-Data_Persistence-217346?style=flat-square)
![UML](https://img.shields.io/badge/UML-Software_Architecture-7952B3?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat-square&logo=confluence&logoColor=white)
![Agile](https://img.shields.io/badge/Agile-Scrum-0052CC?style=flat-square)

## Overview

I developed this application in collaboration with two teammates as part of my CS335 Software Engineering course in Spring 2025.

Mindful Consumption is a Java-based pantry management application designed to help users manage their food inventory, reduce food waste, and discover recipes based on the ingredients they already have. The application incorporates personalized dietary preferences, configurable recipe recommendations, allergen detection, ingredient substitutions, expiration notifications, shopping list management, and persistent user data.

My primary contributions involved **software architecture and UML design, recommendation algorithm development, web scraping and recipe integration, allergen and substitution logic, data persistence, debugging, and Agile project leadership.**

Throughout the semester, I worked across four software engineering roles: Software Designer, Programmer, Tester, and Scrum Master.

### About This Repository

Development of this project originally took place across two collaborative repositories that I created and maintained during the semester: `MindfulConsumption` and `CS335Capstone`.

I created this independent portfolio repository to provide a centralized overview of my contributions across both stages of development. It is based on a snapshot of the final `CS335Capstone` codebase and includes expanded documentation of my technical implementations, software design decisions, project responsibilities, and collaborative learning experience.

The original repositories remain available and unchanged, preserving the team's original contribution history.

**[Final Project Presentation](./CS335-Final-Presentation.pdf) | [Original Capstone Repository](https://github.com/maryam-choudhury/CS335Capstone) | [Earlier Development History](https://github.com/maryam-choudhury/MindfulConsumption/commits/week5)**

## Table of Contents

- [Technical Skills & Technologies](#technical-skills--technologies)
- [Individual Contributions](#individual-contributions)
- [Purpose & Project Objectives](#purpose--project-objectives)
- [Application Features](#application-features)
- [Software Architecture](#software-architecture)
- [Technical Implementation](#technical-implementation)
  - [Recipe Recommendation Algorithm](#recipe-recommendation-algorithm)
  - [Web Scraping & External Data Integration](#web-scraping--external-data-integration)
  - [Allergen Detection & Ingredient Substitutions](#allergen-detection--ingredient-substitutions)
  - [Data Persistence & User Management](#data-persistence--user-management)
  - [User Interface & Notifications](#user-interface--notifications)
- [Agile Development & Project Leadership](#agile-development--project-leadership)
- [Testing, Debugging & Problem Solving](#testing-debugging--problem-solving)
- [Repository History](#repository-history)
- [Repository Index](#repository-index)
- [Running the Application](#running-the-application)
- [Final Project Presentation](#final-project-presentation)
- [Future Development](#future-development)
- [Resources & References](#resources--references)
- [Acknowledgements](#acknowledgements)

## Technical Skills & Technologies

The following reflects the technologies and technical concepts I applied through my individual implementations, software design, testing, independent research, and collaboration with my teammates.

| Technical Area | Skills & Technologies |
| --- | --- |
| **Programming Languages** | Java |
| **Object-Oriented Programming (OOP)** | Encapsulation, abstraction, object composition, constructor overloading, method overriding, class relationships, access modifiers |
| **Software Engineering** | Software development life cycle (SDLC), requirements analysis, system design, modular development, feature integration, refactoring, maintainability |
| **Software Architecture** | UML class diagrams, domain modeling, object relationships, separation of concerns, application architecture |
| **Algorithms & Problem Solving** | Rule-based recommendation algorithms, fuzzy substring matching, percentage-based scoring, configurable thresholds, filtering, sorting, duplicate detection |
| **Data Structures** | Arrays, ArrayList, List, HashMap, Map, HashSet, Set, nested collections, generics |
| **Functional Programming Concepts** | Lambda expressions, custom comparators, predicate-based filtering, collection operations |
| **Web Scraping & Data Extraction** | jsoup, HTTP requests, HTML parsing, DOM traversal, CSS selectors, dynamic URL extraction, external data integration |
| **Data Engineering & Persistence** | CSV parsing, data serialization and deserialization, file-based storage, data modeling, object reconstruction, data synchronization |
| **Java File I/O** | BufferedReader, FileReader, FileWriter, PrintWriter, try-with-resources |
| **String Processing** | Case normalization, substring matching, delimiter-based parsing, StringBuilder, regular expression-based splitting |
| **Date & Time Processing** | Java Time API, LocalDate, DateTimeFormatter, date parsing, expiration-based conditional logic |
| **User Interface Development** | Java Swing, JOptionPane, graphical input dialogs, dropdown menus, command-line interfaces, menu-driven navigation |
| **Personalization & User Experience** | User preference management, configurable recommendation systems, dietary filtering, allergen annotations, inclusive application design |
| **Testing & Debugging** | Manual functional testing, feature integration testing, exception handling, input validation, regression troubleshooting, bug resolution |
| **Development Environment** | Eclipse IDE, Java Development Kit (JDK), external JAR dependencies, Java Build Path |
| **Version Control** | Git, GitHub, collaborative repositories, commit history, repository migration |
| **Agile & Scrum** | Sprint planning, backlog development, task prioritization, Scrum Master responsibilities, delegation, iterative development |
| **Project Management & Documentation** | Atlassian Confluence, meeting documentation, technical specifications, action items, project presentations |
| **Product Development** | Market research, feature prioritization, scope management, user-centered design, accessibility considerations |

## Individual Contributions

### Software Architecture & System Design

- Designed the initial UML class diagram, establishing the application's class structure, object relationships, data requirements, and anticipated functionality.
- Translated preliminary team discussions into a structured software architecture and development plan.
- Created a preliminary product backlog to guide feature implementation throughout the semester.
- Contributed to defining the application's scope and transitioning from a general-purpose lifestyle application to a focused pantry management system.

### Algorithm Development & Recommendation Systems

- Developed a personalized recipe recommendation algorithm that compares recipe ingredients against a user's current pantry inventory.
- Implemented percentage-based ingredient matching, configurable recommendation thresholds, and descending-order sorting of recipe matches.
- Developed fuzzy substring matching to accommodate differences between stored pantry item names and ingredient descriptions retrieved from external websites.
- Integrated recipe recommendations with the application's notification system.

### Web Scraping & External Data Integration

- Developed category-based recipe retrieval from Budget Bytes using the jsoup Java library.
- Implemented dietary preference-based selection of vegan, vegetarian, and general recipe sources.
- Worked with HTML documents, CSS selectors, URL extraction, and structured recipe objects to integrate external data into the application.
- Incorporated dynamically retrieved recipes alongside curated and locally defined recipes.
- Addressed scraping performance and integration challenges through selector adjustments and limits on dynamic recipe retrieval.

### Allergen Detection & Ingredient Substitution

- Designed and implemented the application's allergen filtering and ingredient substitution functionality.
- Developed an allergen expansion mechanism that maps broad allergy categories to specific ingredients using Java maps and collections.
- Implemented fuzzy matching to identify potential allergens and applicable substitutions within recipe ingredient descriptions.
- Developed user-controlled filtering, allergen warnings, substitution summaries, and inline ingredient annotations.
- Integrated customizable allergy and substitution settings with persistent user profiles.

### Data Persistence & Application Integration

- Extended CSV save and load functionality to support dietary preferences, recommendation thresholds, allergens, and ingredient substitutions.
- Developed delimiter-based serialization and parsing for nested Java collections.
- Updated application workflows to maintain consistency between user objects, pantry inventory, notifications, and persistent data files.
- Resolved issues involving data restoration, missing pantry reload functionality, notification formatting, and substitution-related application crashes.

### Testing, Technical Leadership & Collaboration

- Rotated through Software Designer, Programmer, Tester, and Scrum Master responsibilities throughout the semester.
- Proactively investigated application errors and helped teammates troubleshoot implementation and integration issues.
- Created structured meeting templates, sprint action items, and development notes in Confluence.
- Facilitated team discussions, coordinated priorities, and helped translate proposed features into actionable development tasks.
- Reviewed collaborative implementations to expand my understanding of Java Swing, pantry management, external dependency configuration, and application integration.
- Contributed to the final project presentation, including explanations and demonstrations of recommendation algorithms, user personalization, allergen detection, and substitution logic.

## Purpose & Project Objectives

### Application Purpose

We developed Mindful Consumption to address a common problem: people often lose track of the food they already have, leading to unnecessary purchases, expired ingredients, and food waste.

The application was designed around four primary objectives:

- Help users maintain an organized inventory of their food.
- Encourage users to make use of existing ingredients through personalized recipe recommendations.
- Provide expiration reminders and shopping list functionality.
- Accommodate individual dietary preferences, allergies, and ingredient substitutions.

We also conducted preliminary market research on existing pantry management and recipe recommendation applications to identify opportunities for combining inventory management, meal planning, and personalization within a single application.

### Academic Purpose

The project was developed as part of CS 335, a Software Engineering course focused on the collaborative development of a complete Java application.

A significant component of the course was gaining practical experience with the software development life cycle and Agile/Scrum methodologies.

Throughout the semester, we rotated through the following roles:

| Role | Responsibilities |
| --- | --- |
| Software Designer | Requirements analysis, UML modeling, system architecture, and feature planning |
| Programmer | Feature development, algorithm implementation, integration, and code maintenance |
| Tester | Functional testing, error identification, debugging, and verification |
| Scrum Master | Sprint planning, task coordination, team communication, and facilitating progress |

We used Eclipse IDE as our Java development environment, GitHub for collaborative version control, and Confluence for project planning and documentation.

Working across these roles gave me experience approaching software development from several perspectives, including architectural planning, implementation, software quality, and technical leadership.

## Application Features

The following summarizes the functionality developed across the collaborative application.

| Feature | Functionality |
| --- | --- |
| **User Registration & Login** | Create user profiles and restore existing profiles through username-based lookup. |
| **Pantry Management** | Add and view food items, quantities, categories, expiration dates, and associated ripeness data. |
| **Recipe Recommendations** | Recommend recipes based on ingredients available in the user's pantry. |
| **Configurable Match Thresholds** | Allow users to select the minimum percentage of ingredients required for a recipe recommendation. |
| **Dynamic Recipe Retrieval** | Retrieve recipe titles, ingredients, and preparation instructions from Budget Bytes. |
| **Dietary Preferences** | Personalize recipe retrieval based on vegan, vegetarian, or unrestricted dietary preferences. |
| **Allergen Filtering** | Identify potential allergens and optionally exclude matching recipes from recommendations. |
| **Ingredient Substitutions** | Store preferred ingredient alternatives and display relevant substitutions within recipes. |
| **Expiration Notifications** | Generate reminders for food items approaching their expiration dates. |
| **Recipe Match Notifications** | Notify users when recipes meet their ingredient availability requirements. |
| **Shopping List Management** | Add, remove, and view shopping list items. |
| **Persistent User Settings** | Save user profiles, preferences, pantry items, notifications, and shopping lists between sessions. |
| **Graphical User Interface Components** | Provide Java Swing dialogs and dropdown menus for selected user interactions. |

## Software Architecture

The application follows an object-oriented architecture in which individual Java classes represent different components of the pantry management system.

I designed the initial UML model during the preliminary planning stages of the project. This helped establish how user profiles, pantry inventories, food items, recipes, notifications, and persistent storage would interact.

The following diagram summarizes the relationships within the final implemented application.

```mermaid
classDiagram
    class Driver {
        +main()
        -viewPantry()
        -addFoodItem()
        -viewSuggestedRecipes()
        -viewRecipeDetails()
        -showSettingsMenu()
        -fuzzyMatch()
        -expandAllergens()
    }

    class User {
        -String userID
        -String name
        -String email
        -List dietaryPreferences
        -int matchThreshold
        -List allergies
        -Map substitutions
        -Pantry pantry
        -List notifications
        -List shoppingList
    }

    class Pantry {
        -List items
        +addFoodItem()
        +getItems()
        +hasIngredient()
        +generateNotifications()
    }

    class FoodItem {
        -String name
        -int quantity
        -LocalDate expirationDate
        -String category
        -int ripeness
        +isExpiringSoon()
        +toString()
    }

    class Recipe {
        -String name
        -List ingredients
        -String instructions
        +loadHardcodedRecipes()
        +loadScrapedRecipes()
        -scrapeRecipe()
    }

    class RecipeMatch {
        +Recipe recipe
        +double matchPercentage
    }

    class Notifications {
        -String message
        +getMessage()
        +equals()
        +hashCode()
        +toString()
    }

    class CSV {
        +loadUsersFromCSV()
        +exportUsersToCSV()
        +loadPantriesFromCSV()
        +exportPantriesToCSV()
        +loadNotificationsFromCSV()
        +exportNotificationsToCSV()
        +loadShoppingListsFromCSV()
        +exportShoppingListsToCSV()
    }

    Driver ..> User : manages
    Driver ..> Recipe : retrieves
    Driver ..> RecipeMatch : ranks
    Driver ..> CSV : saves and loads
    User *-- Pantry
    User o-- Notifications
    Pantry *-- FoodItem
    Pantry ..> Notifications : generates
    RecipeMatch --> Recipe
    CSV ..> User : reconstructs
```

### Architectural Components

| Component | Responsibility |
| --- | --- |
| Application Controller | User interaction, menu navigation, feature coordination, and application workflows |
| Domain Models | Representation of users, pantry items, recipes, and notifications |
| Recommendation Logic | Ingredient matching, percentage calculation, filtering, and ranking |
| External Data Integration | Recipe retrieval and HTML parsing through jsoup |
| Persistence Layer | Saving and reconstructing application data through CSV files |
| Presentation Layer | Command-line menus and Java Swing graphical components |

## Technical Implementation

### Recipe Recommendation Algorithm

One of my primary contributions was developing the logic that determines which recipes should be recommended to a user based on their existing pantry inventory.

The algorithm calculates the percentage of a recipe's ingredients that are available in the user's pantry.

**Ingredient match percentage = (Number of matching ingredients / Total recipe ingredients) × 100**

Recipes meeting the user's selected threshold are retained and sorted from highest to lowest match percentage.

The application supports the following configurable thresholds:

`10%` | `30%` | `50%` | `60%` | `80%` | `100%`

The default threshold is 60%.

```mermaid
flowchart TD
    A[Load User Profile] --> B[Retrieve Pantry Inventory]
    A --> C[Retrieve Dietary Preferences]
    C --> D[Load Available Recipes]
    B --> E[Compare Recipe Ingredients]
    D --> E
    E --> F[Calculate Match Percentage]
    F --> G{Meets User Threshold?}
    G -->|No| H[Exclude Recipe]
    G -->|Yes| I[Apply Allergen Preferences]
    I --> J{Include Recipe?}
    J -->|No| H
    J -->|Yes| K[Store RecipeMatch Object]
    K --> L[Generate Match Notification]
    K --> M[Sort by Match Percentage]
    M --> N[Display Recommendations]
```

#### Fuzzy Ingredient Matching

Exact string comparisons presented a challenge because externally retrieved recipes often include quantities, preparation instructions, and additional descriptive text within ingredient names.

For example, a pantry may contain `onion`, while a scraped recipe lists `1 medium yellow onion, diced`.

I implemented case-insensitive, bidirectional substring matching to accommodate these variations.

```java
public boolean hasIngredient(String ingredient) {
    String ing = ingredient.toLowerCase();

    for (FoodItem item : items) {
        String pantryName = item.getName().toLowerCase();

        if (ing.contains(pantryName) || pantryName.contains(ing)) {
            return true;
        }
    }

    return false;
}
```

The recommendation results are represented through a dedicated `RecipeMatch` class and sorted using a lambda expression and custom comparison logic.

```java
matches.sort((a, b) ->
    Double.compare(b.matchPercentage, a.matchPercentage)
);
```

This implementation gave me practical experience developing a rule-based recommendation system using string processing, collection traversal, numerical scoring, filtering, and sorting.

The current implementation measures ingredient availability by name. It does not account for quantities or measurement units when determining whether a user has enough of each ingredient to prepare a recipe.

### Web Scraping & External Data Integration

To provide a wider variety of recipes, our application retrieves recipe information from [Budget Bytes](https://www.budgetbytes.com/) using the jsoup Java library.

My work focused on integrating category-based recipe retrieval with the user's dietary preferences and recommendation workflow.

The scraping process includes:

1. Selecting a recipe category based on the user's dietary preference.
2. Retrieving the corresponding HTML document through jsoup.
3. Extracting recipe URLs using CSS selectors.
4. Retrieving individual recipe pages.
5. Extracting recipe titles, ingredient lists, and preparation instructions.
6. Converting the extracted information into Java `Recipe` objects.
7. Passing the resulting recipe collection into the recommendation and filtering workflow.

The application uses selectors such as:

| CSS Selector | Extracted Information |
| --- | --- |
| `div.archive-post-listing article a` | Recipe URLs from category pages |
| `h1.entry-title` | Recipe title |
| `li.wprm-recipe-ingredient` | Recipe ingredients |
| `div.wprm-recipe-instruction-text` | Preparation instructions |

The implementation also includes curated recipe URLs and locally defined recipes to supplement dynamically retrieved content.

I incorporated a limit of 10 successfully retrieved recipes per dynamic category page to reduce the time required to load recipes.

This component involved working with external JAR dependencies, HTTP requests, HTML document structures, CSS selectors, exception handling, and the transformation of external data into application-specific objects.

### Allergen Detection & Ingredient Substitutions

I designed and implemented the allergen detection and ingredient substitution system to make recipe recommendations more adaptable to individual dietary needs.

#### Allergen Expansion

Users can select common allergy categories or enter custom allergens.

Broad categories are expanded into more specific ingredient terms using a `Map<String, List<String>>`.

| Allergen Category | Example Expanded Terms |
| --- | --- |
| Tree Nuts | Almond, walnut, cashew, pecan, hazelnut |
| Dairy | Milk, cheese, butter, yogurt, cream |
| Shellfish | Shrimp, lobster, crab, scallop |
| Eggs | Egg, egg whites, egg yolk |
| Soy | Soybean, tofu, soy milk, edamame |
| Wheat | Flour, bread, pasta |

The expanded terms are stored in a `HashSet` and compared against recipe ingredients through case-insensitive substring matching.

Users can choose whether to exclude recipes containing detected allergens from displayed recommendations or view those recipes with warning annotations.

#### Ingredient Substitutions

I also developed a customizable substitution system that allows users to associate ingredients with their preferred alternatives.

Substitutions are represented using:

```java
Map<String, List<String>> substitutions;
```

Example associations include:

| Original Ingredient | User-Defined Alternatives |
| --- | --- |
| Milk | Oat milk, soy milk |
| Butter | Olive oil, plant-based butter |
| Egg | Flax egg |

When an ingredient matches a saved substitution entry, the application displays the alternatives in a summary above the recipe and alongside the corresponding ingredient.

The system includes settings for adding, viewing, editing, removing, and clearing substitutions.

#### Recipe Personalization Workflow

```mermaid
flowchart TD
    A[Recipe Ingredients] --> B[Normalize Ingredient Text]
    C[User Allergies] --> D[Expand Allergen Categories]
    D --> E[Allergen Matching]
    B --> E
    F[User Substitution Map] --> G[Substitution Matching]
    B --> G
    E --> H[Allergen Warnings and Filtering]
    G --> I[Substitution Annotations]
    H --> J[Personalized Recipe View]
    I --> J
```

These features provided experience with associative data structures, nested collections, reusable matching functions, user-specific application state, and conditional presentation logic.

The allergen detection system is a preliminary, rule-based implementation. It does not account for every possible allergen, ingredient variation, or cross-contamination risk and should not be relied upon to determine whether a recipe is medically safe.

### Data Persistence & User Management

The application uses CSV-based storage to maintain user information and application state across sessions.

I extended the existing persistence functionality to accommodate the additional data structures required by personalized recommendations, allergy settings, and ingredient substitutions.

The persistence layer uses Java's standard file I/O libraries, including:

- `BufferedReader`
- `FileReader`
- `FileWriter`
- `PrintWriter`
- Try-with-resources statements
- Exception handling

#### Persistent Data Files

| Data File | Stored Information |
| --- | --- |
| `users.csv` | User identifiers, profile information, dietary preferences, notification settings, match thresholds, allergies, and substitutions |
| `pantry.csv` | User-specific food items, quantities, expiration dates, categories, and ripeness values |
| `notifications.csv` | User-specific expiration and recipe recommendation notifications |
| `shoppinglist.csv` | User-specific shopping list items |

#### Serialization of Nested Collections

One challenge was representing structured Java collections within a flat CSV file.

For example, ingredient substitutions are stored in memory as a map associating an ingredient with a list of alternatives.

I used multiple delimiters to represent this structure within a single CSV field.

```text
milk:oat milk|soy milk;butter:olive oil|plant-based butter;
```

The application reconstructs the map by separating ingredient-substitution pairs and parsing their associated lists.

This required coordinating serialization and deserialization logic so that data could be restored consistently when a user returned to the application.

#### Data Persistence Workflow

```mermaid
flowchart LR
    A[CSV Data Files] --> B[Java File I/O]
    B --> C[Parse Stored Data]
    C --> D[Reconstruct Java Objects]
    D --> E[Application Session]
    E --> F[Update User State]
    F --> G[Serialize Objects]
    G --> A
```

The application also uses constructor overloading and default values to accommodate variations in stored user data.

### User Interface & Notifications

The application combines a menu-driven command-line interface with Java Swing graphical components.

Our team used `JOptionPane` to provide graphical input dialogs, confirmation messages, and category dropdown menus for selected interactions.

The broader application includes:

- User registration and profile lookup.
- Dietary preference selection.
- Pantry item entry.
- Recipe browsing and recommendation menus.
- Allergen and substitution settings.
- Shopping list management.
- Input validation and error messages.

The notification system uses Java's `LocalDate` API to identify food items approaching their expiration dates.

I also worked on integrating recipe match notifications and improving notification formatting and duplicate handling.

The `Notifications` class overrides `equals()`, `hashCode()`, and `toString()` to support message comparison, consistent object equality, and readable output.

## Agile Development & Project Leadership

A significant part of this project involved learning how to develop software collaboratively using Agile and Scrum methodologies.

Throughout the semester, I rotated through the roles of Software Designer, Programmer, Tester, and Scrum Master.

### Software Design

During the preliminary stages of the project, I created a detailed UML class diagram based on our initial planning discussions.

The design accounted for both the functionality we intended to implement and additional features we wanted to leave open for future development.

I also created a preliminary backlog to help organize development priorities.

### Sprint Planning & Scrum Master Responsibilities

As Scrum Master, I helped translate team discussions into concrete development tasks and weekly priorities.

My responsibilities included:

- Facilitating team discussions and planning meetings.
- Creating structured meeting note templates.
- Documenting decisions and action items in Confluence.
- Coordinating task delegation and sprint priorities.
- Following up on outstanding development tasks.
- Helping teammates resolve technical blockers.
- Reassessing project scope and priorities as development progressed.

### Iterative Development

Our original project concept was a broader lifestyle management application. During preliminary planning, we recognized that this scope would be difficult to implement within the semester.

We narrowed the project to pantry management while retaining opportunities for more technically involved functionality, including web scraping, personalized recommendations, and ingredient substitution.

This gave me experience balancing feature complexity, development timelines, team capacity, and software requirements.

### Collaborative Development Tools

| Tool | Application |
| --- | --- |
| Eclipse IDE | Java development, debugging, project configuration, and dependency integration |
| Git | Version control and tracking iterative code changes |
| GitHub | Shared codebase, repository management, and collaborative development |
| Confluence | Sprint planning, meeting documentation, development notes, and task coordination |
| UML | Communicating application architecture and object relationships |

## Testing, Debugging & Problem Solving

Throughout development, I was actively involved in troubleshooting errors within my own implementations and helping resolve issues encountered by my teammates.

Some of the technical challenges I addressed individually and collaboratively included:

| Challenge | Approach |
| --- | --- |
| Inconsistent ingredient descriptions | Implemented case-insensitive substring matching to accommodate variations in ingredient names. |
| Fixed recommendation thresholds | Introduced configurable match percentages and integrated them with user profiles. |
| Slow recipe retrieval | Adjusted HTML selectors and limited dynamic recipe retrieval. |
| Substitution-related application crashes | Debugged recipe display logic and corrected how matching substitution keys were retrieved from maps. |
| Duplicate notifications | Implemented message-based equality and hash code methods. |
| Incomplete notification messages | Updated notification generation and object representation to provide more descriptive output. |
| User settings lost between sessions | Extended CSV serialization and deserialization to support additional profile attributes. |
| Pantry data not restored after migration | Reintegrated pantry loading into the application startup workflow. |
| Nested collections in CSV storage | Developed delimiter-based parsing and reconstruction of maps and lists. |
| External dependency integration | Worked collaboratively to resolve jsoup JAR configuration and integration issues. |

Testing throughout the project primarily involved manual functional testing, feature integration testing, debugging, and verification through application demonstrations.

The project also provided experience identifying limitations in an existing implementation and determining how those limitations could be addressed through subsequent development.

## Repository History

Development of Mindful Consumption took place across two collaborative GitHub repositories, both of which I originally created and maintained during the semester.

### 1. MindfulConsumption | Initial Development Repository

**[View Original Repository](https://github.com/maryam-choudhury/MindfulConsumption) | [View Earlier Development Commits](https://github.com/maryam-choudhury/MindfulConsumption/commits/week5)**

The original MindfulConsumption repository was established during the earlier stages of the semester and served as our initial collaborative development environment.

It contains earlier implementations, incremental feature development, and contributions made before we transitioned to the subsequent repository.

### 2. CS335Capstone | Final Capstone Repository

**[View Final Collaborative Repository](https://github.com/maryam-choudhury/CS335Capstone) | [View Commit History](https://github.com/maryam-choudhury/CS335Capstone/commits)**

During development, we encountered issues with the configuration of our initial repository and transitioned to CS335Capstone to continue working on the application.

CS335Capstone became the primary repository for the later stages of the project, including continued feature development, integration, testing, and preparation for our final presentation.

Since this repository contains the final integrated version of the application, I selected it as the foundation for my portfolio repository.

### 3. Java-Based-Pantry-Manager | Independent Portfolio Repository

Following the completion of the course, I wanted to establish a centralized repository through which my individual contributions and technical experience could be explored more easily.

Because development occurred across two separate repositories that I already owned, I opted to create an independent portfolio repository rather than a conventional GitHub fork.

This repository contains a snapshot of the final CS335Capstone application alongside expanded documentation covering my contributions throughout both stages of development.

The original repositories continue to serve as the primary records of the collaborative development process and historical commit attribution.

The purpose of this repository is to:

- Provide a single entry point for exploring the project.
- Highlight my individual technical contributions and software engineering experience.
- Document the technical skills developed throughout the project.
- Retain access to the complete final application codebase.
- Make project documentation, architecture, and presentation materials easier to navigate.
- Preserve access to the original collaborative development history through direct repository links.

```mermaid
flowchart TD
    A["MindfulConsumption<br/>Initial Development Repository"]
    B["CS335Capstone<br/>Final Collaborative Repository"]
    C["Mindful-Consumption-Pantry-Manager<br/>Independent Portfolio Repository"]

    A -->|Repository Migration| B
    B -->|Final Codebase Snapshot| C
    A -.->|Earlier Contribution History| C
```

Both original repositories should be considered when reviewing my historical contributions, as my work spanned multiple stages of the semester.

## Repository Index

The following index provides an overview of the application's source files, persistent data files, and project documentation.

The codebase includes both individual and collaborative implementations.

### Java Source Files

| File | Description |
| --- | --- |
| `Driver.java` | Main application entry point. Coordinates user registration, menu navigation, pantry management, recipe recommendations, allergen filtering, substitutions, notifications, and settings. |
| `User.java` | Represents user profiles, dietary preferences, match thresholds, allergies, substitutions, pantry inventory, notifications, and shopping lists. |
| `Pantry.java` | Manages pantry inventory, ingredient availability checks, partial string matching, and expiration notification generation. |
| `FoodItem.java` | Represents individual food items, quantities, expiration dates, categories, and ripeness values. Includes date processing and CSV-compatible object representation. |
| `recipes.java` | Defines the Recipe class and handles curated recipes, dynamic web scraping, category-based retrieval, ingredient extraction, and preparation instructions. |
| `RecipeMatch.java` | Associates recipe objects with calculated ingredient match percentages for recommendation ranking. |
| `Notifications.java` | Represents notification messages and implements object equality, hash code generation, and string representation. |
| `CSV.java` | Handles persistent storage, CSV parsing, object serialization, object reconstruction, and data synchronization. |
| `Scrape.java` | Earlier standalone web scraping implementation retained for reference and manual scraping tests. |

### Key Methods Associated With My Contributions

The following methods are particularly relevant when reviewing my individual implementations and extensions to the collaborative codebase.

| Method | Source File | Functionality |
| --- | --- | --- |
| `viewSuggestedRecipes()` | `Driver.java` | Calculates recipe match percentages, applies configurable thresholds, filters allergens, ranks recommendations, and generates notifications. |
| `viewAllRecipes()` | `Driver.java` | Displays available recipes with optional allergen filtering. |
| `viewRecipeDetails()` | `Driver.java` | Displays recipe ingredients, instructions, allergen warnings, and substitution annotations. |
| `fuzzyMatch()` | `Driver.java` | Performs case-insensitive substring matching. |
| `expandAllergens()` | `Driver.java` | Expands general allergy categories into specific ingredient terms. |
| `hasIngredient()` | `Pantry.java` | Checks pantry inventory for partial ingredient matches. |
| `loadScrapedRecipes()` | `recipes.java` | Retrieves curated and dynamically discovered recipes based on dietary preferences. |
| `scrapeRecipe()` | `recipes.java` | Extracts recipe titles, ingredients, and instructions from HTML documents. |
| `updateAllergies()` | `Driver.java` | Manages user-specific allergy settings. |
| `updateSubstitutions()` | `Driver.java` | Manages customizable ingredient substitutions. |
| `updateDietaryPreferences()` | `Driver.java` | Updates and persists dietary preference settings. |
| `loadUsersFromCSV()` | `CSV.java` | Reconstructs user profiles and associated settings from persistent storage. |
| `exportUsersToCSV()` | `CSV.java` | Serializes user profiles, match thresholds, allergens, and substitutions. |

### Application Data Files

| File | Description |
| --- | --- |
| `users.csv` | Persistent user profiles and personalization settings. |
| `pantry.csv` | Persistent pantry inventory data. |
| `notifications.csv` | Persistent user notification messages. |
| `shoppinglist.csv` | Persistent shopping list entries. |

These files are used by the application during execution. Depending on the repository configuration, some may need to be initialized locally.

### Documentation & Original Repositories

| File / Resource | Description |
| --- | --- |
| [README.md](./README.md) | Project overview, technical skills, individual contributions, application architecture, and repository documentation. |
| [CS335-Final-Presentation.pdf](./CS335-Final-Presentation.pdf) | Final collaborative project presentation, including architecture explanations, feature demonstrations, implementation details, and future development considerations. |
| [MindfulConsumption](https://github.com/maryam-choudhury/MindfulConsumption) | Original repository containing earlier development and collaborative contributions. |
| [MindfulConsumption Development Commits](https://github.com/maryam-choudhury/MindfulConsumption/commits/week5) | Earlier development history and incremental implementations. |
| [CS335Capstone](https://github.com/maryam-choudhury/CS335Capstone) | Final collaborative capstone codebase and foundation for this portfolio repository. |

## Running the Application

### Requirements

- Java Development Kit (JDK 11 or later)
- Eclipse IDE for Java Developers, or another compatible Java development environment
- jsoup Java library
- Internet connection for dynamic recipe retrieval
- A desktop environment supporting Java Swing dialogs

### Development Environment Setup

1. Clone or download this repository.
2. Open Eclipse IDE.
3. Import the existing Java project or create a Java project containing the provided source files.
4. Download the jsoup JAR from the [official jsoup website](https://jsoup.org/download), if it is not already provided.
5. Add the jsoup JAR to the project's Java Build Path.
6. Ensure the application's CSV files are located in the configured working directory.
7. Run `Driver.java` as a Java application.

### Application Workflow

Once the application is running, users can register a new profile or access an existing profile using their username.

The main application menu provides access to pantry management, notifications, recipe browsing, personalized recommendations, shopping lists, and settings.

User information and application state are saved through the CSV persistence layer.

### Implementation Notes

This application reflects the version developed during the semester and is preserved as an academic software engineering project.

Some functionality may require additional configuration or refinement, particularly external website scraping, first-run data file initialization, input validation, dietary filtering consistency, and multi-user data persistence.

The recipe scraping functionality depends on the structure and availability of the external website. Changes to its HTML structure may require updates to the jsoup selectors.

User profiles are identified through username-based lookup rather than production-level authentication.

## Final Project Presentation

Our final presentation documents the application's development, core functionality, technical implementation, and proposed future improvements.

It includes:

- Project motivation and market research.
- User registration and preference management.
- Pantry inventory and expiration notifications.
- Recipe recommendation algorithms.
- Dietary preference-based web scraping.
- Configurable ingredient match percentages.
- Allergen expansion and fuzzy matching.
- Ingredient substitution logic.
- Java Swing graphical components.
- Application screenshots and feature demonstrations.
- Future development considerations.

The presentation provides additional visual context for how the individual components interact within the complete application.

**[View the Final Project Presentation (PDF)](./CS335-Final-Presentation.pdf)**

## Future Development

The application was developed within the scope and timeline of a semester-long software engineering course.

Several opportunities remain for expanding its functionality and improving its architecture.

### Software Architecture & Reliability

- Separate application controller logic into dedicated services for recommendations, user management, notifications, and dietary filtering.
- Introduce automated unit and integration testing using JUnit.
- Replace custom delimiter-based CSV parsing with a more robust CSV library or database-backed persistence layer.
- Implement secure user authentication and improved user data management.
- Strengthen exception handling and input validation across application menus.
- Improve first-run initialization and multi-user data synchronization.

### Recommendation Algorithm Improvements

- Introduce ingredient normalization, tokenization, and more precise string similarity techniques.
- Account for ingredient quantities and measurement units when calculating recipe availability.
- Incorporate available substitutions into recommendation scoring.
- Prioritize recipes containing ingredients approaching expiration.
- Add recipe cost filtering, favoriting, and user-submitted recipes.
- Expand dietary preference and allergen filtering beyond the current rule-based implementation.
- Apply dietary restrictions consistently across curated, locally defined, and dynamically scraped recipes.

### User Experience & Sustainability

- Develop a more comprehensive graphical or mobile application interface.
- Introduce barcode scanning for pantry item entry.
- Implement more detailed ripeness tracking for fruits and vegetables.
- Explore calendar integration and scheduled notifications.
- Incorporate location-based grocery and composting resources.
- Expand educational features related to food waste reduction.

## Resources & References

### Java & Software Development

- [Oracle Java Documentation](https://docs.oracle.com/en/java/)
- [Oracle Java Tutorials: The Object Class](https://docs.oracle.com/javase/tutorial/java/IandI/objectclass.html)
- [Java Collections Framework](https://docs.oracle.com/javase/8/docs/technotes/guides/collections/overview.html)
- [Java Swing Documentation](https://docs.oracle.com/javase/tutorial/uiswing/)
- [Eclipse IDE](https://www.eclipse.org/ide/)

### Web Scraping & Data Processing

- [jsoup Documentation](https://jsoup.org/)
- [jsoup CSS Selector Syntax](https://jsoup.org/cookbook/extracting-data/selector-syntax)
- [Budget Bytes](https://www.budgetbytes.com/)
- [Mastering CSV Parsing in Java: Comprehensive Methods and Best Practices](https://medium.com/@zakariafarih142/mastering-csv-parsing-in-java-comprehensive-methods-and-best-practices-a3b8d0514edf)

### Collaborative Development

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [Atlassian Confluence](https://www.atlassian.com/software/confluence)
- [The Scrum Guide](https://scrumguides.org/)

## Acknowledgements

This project was completed in collaboration with my teammates as part of the CS335 Software Engineering course in Spring 2025.

Throughout the semester, we worked together across multiple software engineering roles, contributing to application design, implementation, testing, project management, and technical documentation. I also had the opportunity to learn from my teammates' implementations and technical approaches throughout the development process.

This independent portfolio repository consolidates documentation of my individual contributions and the technical experience I gained across both stages of the project. The application codebase reflects our collaborative work.

For further information regarding the original team project, collaborative development process, historical commit attribution, and individual team member contributions, please refer to the original repositories:

- [MindfulConsumption | Initial Development Repository](https://github.com/maryam-choudhury/MindfulConsumption)
- [CS335Capstone | Final Capstone Repository](https://github.com/maryam-choudhury/CS335Capstone)
