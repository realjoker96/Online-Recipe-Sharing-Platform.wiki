# Table Of Contents
1. [Introduction](#Introduction)
2. [Stakeholder Information](#Stakeholder-Information)
3. [Context](#Context)
4. [Use case diagram and specification](#Use-case-diagram-and-specification)
5. [Functional Requirements](#Functional-Requirements)
6. [Quality Attributes](#Quality-Attributes)
7. [System Constraints](#System-Constraints)

*

# Introduction
R-s Is the ultimate Recipes Archive made for all the home cooks that are looking for any recipe and wondering what to cook today.

*

# Stakeholder Information

## Home Cook (Main User)
- Description: The general user of the system who provides and accesses recipes.
- Role: Provides recipes, interacts with the system to search for and view recipes, and engages with other users.

## System Administrator
- Description: Responsible for monitoring the system's performance, applying software updates, and managing server maintenance tasks.
- Role: Ensures the overall health and stability of the system by performing regular maintenance activities and addressing any technical issues that arise.

*

# Context
![Context](https://github.com/KZXkaolin/R-s/blob/main/Context.png)

## Description
### External Actors:
- Home Cook (User): Represents the main user of the system who interacts with it to search for, view, add, and edit recipes according to their preferences and needs. <br>
- System Administrator: Represents the administrative user responsible for managing and maintaining the system, ensuring its functionality, security, and performance. <br>

### System:
- R-s Recipe Archive System: Denotes the central entity of the diagram, representing the system itself. It manages the storage, retrieval, and presentation of recipes, as well as user interactions and system maintenance tasks. <br>

### Interactions:
- Home Cook (User): Interacts with the system to perform various actions related to recipe management and consumption, such as searching for recipes, viewing recipe details, adding new recipes, and editing existing ones. <br>
- System Administrator: Interacts with the system to perform administrative tasks and system maintenance activities, including software updates, server management, and addressing technical issues to ensure the system's overall health and stability. <br>

*

# Use case diagram and specification

## Diagram

![USE](https://github.com/KZXkaolin/R-s/blob/main/USE.png)

## Description

| Use Case: Login |
|---|
| *Brief Description:* The user logs into the system. |
| *Primary Actor:* Home Cook |
| *Secondary Actor:* None |
| *Precondition:* User is not logged in. |
| *Main Flow:* <br> 1. The user enters their credentials and clicks on the login button. <br> 2. The system verifies the credentials and grants access. |
| *Postconditions:* User is logged in. |
| *Alternative Flow:* <br> 1. If the entered credentials are incorrect, the system displays an error message. |

| Use Case: Search Recipe |
|---|
| *Brief Description:* The system presents recipes to the user. |
| *Primary Actor:* Home Cook |
| *Secondary Actor:* None |
| *Precondition:* User is logged in. |
| *Main Flow:* <br> 1. The user initiates the search by clicking on the search button. <br> 2. The system displays a webpage with a search bar. <br> 3. While the user is browsing recipes, the system showcases the most popular ones. |
| *Postconditions:* <br> 1. The system exhibits the search bar. <br> 2. The system provides suggested recipes. |
| *Alternative Flow:* None |

| Use Case: View Recipe |
|---|
| *Brief Description:* The user views a recipe. |
| *Primary Actor:* Home Cook |
| *Secondary Actor:* None |
| *Precondition:* User is logged in. |
| *Main Flow:* <br> 1. The user selects a recipe to view. <br> 2. The system displays the recipe details. |
| *Postconditions:* Recipe is displayed |
| *Alternative Flow:* None |

| Use Case: Add Recipe |
|---|
| *Brief Description:* The user adds a new recipe to the system. |
| *Primary Actor:* Home Cook |
| *Secondary Actor:* None |
| *Precondition:* User is logged in. |
| *Main Flow:* <br> 1. The user navigates to the "Add Recipe" section. <br> 2. The user fills in the required details and submits the recipe. <br> 3. The system saves the new recipe. |
| *Postconditions:* The recipe is added to the system. |
| *Alternative Flow:* <br> 1. If the user does not fill in all required fields, the system prompts them to complete the form. |

| Use Case: Edit Recipe |
|---|
| *Brief Description:* The user edits an existing recipe. |
| *Primary Actor:* Home Cook |
| *Secondary Actor:* None |
| *Precondition:* User is logged in. |
| *Main Flow:* <br> 1. The user selects a recipe to edit. <br> 2. The user makes the desired changes and saves the edits. |
| *Postconditions:* The recipe is updated in the system. |
| *Alternative Flow:* None |

| Use Case: Perform System Maintenance |
|---|
| *Brief Description:* The system administrator performs maintenance tasks. |
| *Primary Actor:* System Administrator |
| *Secondary Actor:* None |
| *Precondition:* Home Cook is logged out. |
| *Main Flow:* <br> 1. The system administrator accesses the maintenance section. <br> 2. The administrator performs maintenance tasks. |
| *Postconditions:* Maintenance tasks are completed. |
| *Alternative Flow:* None |

*

# Functional Requirements
1. User Profile Setup
    - Users can input information about their family members, including allergies, likes, and dislikes regarding food during registration.
2. Recipe Archive Access (Search)
    - Users can access a comprehensive archive of recipes and filter them.
    - User can add new recipes and edit them
3. Daily Recipe Suggestions
    - The app generates daily recipe suggestions for lunch, dinner, and sweets based on user-provided family information.
4. System Maintenance
    - System administrators can schedule and apply software updates to ensure the system's security and stability.

*

# Quality Attributes
1. The app should provide Recipes based on keywords provided within the search bar.
2. The app should provide multiple creations of the same recipe from different Home cooks.
3. The app should provide similar recipes at the end of the search results.
4. System Reliability
    - The system should have high uptime and reliability, ensuring minimal downtime for users, even during maintenance activities.
5. Maintainability
    - The system should be designed with maintainability in mind, allowing system administrators to apply updates and perform maintenance tasks efficiently.

*

# System Constraints
1. User Interface: The interface should be user-friendly and accessible to all levels of home cooks, including those with limited technical skills.
2. Data Security: Ensuring that user information, including family member details and allergies, is stored securely and handled in compliance with privacy regulations.
3. Recipe Database: Curating and maintaining a comprehensive database of recipes from various Home cooks, ensuring accuracy, relevance, and diversity in cuisine.
4. Allergy and Preference Management: Implementing a system for users to input and manage their family members' allergies and food preferences accurately.
5. Algorithm Development: Developing algorithms to generate daily recipe suggestions based on user-provided information while considering allergies and preferences.
6. Performance: Ensuring the app can handle a large volume of users and recipe searches without significant latency or downtime.
7. Compatibility: Ensuring compatibility across different devices and platforms, such as web browsers, mobile phones, and tablets.
8. Content Moderation: Implementing mechanisms to moderate user-generated content, such as comments and ratings, to maintain a positive and constructive community.
9. System Maintenance: The system's maintenance tasks should be performed with minimal impact on user access and functionality, ensuring smooth operation during updates and maintenance activities.
