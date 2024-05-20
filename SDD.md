# Table Of Content
1. [Introduction](#Introduction)
2. [System Architecture](#System-Architecture)
3. [Design Patterns and Principles](#Design-Patterns-and-Principles)
4. [Data Design](#Data-Design)
5. [Design Phase](#Design-Phase)
6. [User Interface Design](#User-Interface-Design)
7. [Dependencies](#Dependencies)

*

# Introduction
The R-s Recipes Archive aims to transform the culinary experience by providing a comprehensive platform for home cooks to explore, discover, and share culinary delights from around the world.

This Software Design Document (SDD) serves as a blueprint for the architectural framework and functional components that underpin the R-s Recipes Archive. It outlines the system's design patterns, data structures, user interface elements, and external dependencies, offering insights into how the software fulfills its mission of facilitating seamless culinary exploration.

The data design section delves into the organization and management of essential data entities, ensuring optimized user engagement and satisfaction. In the user interface design section, emphasis is placed on intuitive navigation, engaging interactions, and visually appealing design elements to create an immersive culinary experience.

Lastly, the dependencies section highlights the integration of external resources that enhance the functionality and scalability of the R-s Recipes Archive, ensuring robustness and adaptability to meet evolving user needs.

In essence, this SDD embodies our commitment to innovation, user-centric design, and culinary excellence. Join us on our journey to redefine the culinary landscape. 

*

# System Architecture

The System Architecture of the R-s Recipes Archive is engineered to facilitate efficient data management, seamless user interactions, and scalable performance. It comprises several interconnected components that collaboratively deliver the software's functionalities.

## Overview

At its core, the system architecture of the R-s Recipes Archive is designed to accommodate the following key principles: modularity, scalability, and reliability. By adopting a modular architecture, the system promotes flexibility and ease of maintenance, allowing for the independent development and deployment of individual components. Scalability is achieved through the use cloud infrastructure, ensuring that the system can seamlessly accommodate increased user load and data volume.
### Component Diagram

## Components

The major components/modules of the R-s Recipes Archive system include:

- *User Management*: Responsible for user authentication, registration, and profile management functionalities. It ensures secure access to the system and maintains user-specific data.
- *Recipe Repository*: Stores and manages the vast collection of recipes available on the platform. It provides functionalities for adding, editing, categorizing, and retrieving recipes, ensuring data integrity and accessibility.
- *Search Engine*: Empowers users to discover recipes based on various criteria such as ingredients, cuisine, dietary preferences, and user ratings. It leverages advanced search algorithms to deliver relevant and personalized results.
- *Recommendation Engine*: Enhances user engagement by delivering personalized recipe recommendations tailored to individual preferences, browsing history, and feedback. It utilizes machine learning algorithms to analyze user behavior and predict recipe preferences.
- *User Interface*: Represents the frontend components of the system, including web pages, mobile applications, and interactive elements. It provides an intuitive and visually appealing interface for users to interact with the platform.
- *API Layer*: Facilitates communication and data exchange between different system components. It exposes endpoints for accessing system functionalities and ensures interoperability between internal and external systems.

### Class Diagram
![CLASS](https://github.com/KZXkaolin/R-s/blob/main/Class%20Diagram.png)

## Interactions

These components interact with each other in a cohesive manner to deliver a seamless user experience. User Management interfaces with the Recipe Repository to authenticate users and manage their profiles. The Search Engine utilizes data from the Recipe Repository to perform advanced recipe searches and retrieve relevant results. The Recommendation Engine collaborates with both the Recipe Repository and User Management to personalize recipe recommendations based on user preferences and interactions. The User Interface interacts with all other components to present information to users and enable user interactions with the system.

In summary, the system architecture of the R-s Recipes Archive is meticulously designed to support the software's objectives of providing a user-friendly, feature-rich platform for culinary exploration and discovery. Through the orchestrated interaction of its components, the system ensures optimal performance, reliability, and scalability.

### Sequence Diagram
![SEQ](https://github.com/KZXkaolin/R-s/blob/main/Seq.png)

*

# Design Patterns and Principles

In the development of the R-s Recipes Archive, various design patterns and principles have been employed to ensure robustness, maintainability, and extensibility of the software.

## Design Patterns

Design patterns are proven solutions to recurring design problems in software development. In the context of the R-s Recipes Archive, the following design patterns have been utilized:

- *Model-View-Controller (MVC)*: This architectural pattern separates the application into three interconnected components - Model (data), View (presentation), and Controller (logic). MVC promotes separation of concerns, making the codebase more modular and easier to maintain.
- *Factory Method*: The Factory Method pattern is employed to create objects without specifying their concrete classes. It allows for flexible object creation and decouples the client from the implementation details of the created objects.
- *Singleton*: The Singleton pattern ensures that a class has only one instance and provides a global point of access to that instance. This pattern is used in scenarios where exactly one instance of a class is required, such as the database connection manager.

## Principles

In addition to design patterns, the development of the R-s Recipes Archive adheres to several fundamental design principles, including:

- *SOLID Principles*:
  - *Single Responsibility*: Each class should have only one responsibility or reason to change.
  - *Open/Closed*: Software entities should be open for extension but closed for modification.
  - *Liskov Substitution*: Objects of a superclass should be replaceable with objects of its subclass without affecting the correctness of the program.
  - *Interface Segregation*: Clients should not be forced to depend on interfaces they don't use.
  - *Dependency Inversion*: High-level modules should not depend on low-level modules; both should depend on abstractions.

*

# Data Design
## Recipes
Category: Core Data
Description: Contains validated recipes categorized based on origin (continent, country, culture). Each recipe includes metadata such as name, description, ingredients, and upload date.
Purpose: Facilitates recipe browsing, search, and retrieval for users based on their culinary preferences and interests.

## Text Content
Category: Supporting Data
Description: Stores textual content for various sections including homepage, recipe pages, and contact page. Content is stored as HTML or within a content management system (CMS) for easy editing and updating.
Purpose: Provides informative and engaging textual content to users, enhancing their overall browsing and interaction experience.

## User Profiles
Category: User Data
Description: Contains user profiles with information about family members, including allergies, likes, and dislikes regarding food. Profiles are created during registration and can be updated by users.
Purpose: Personalizes recipe suggestions and recommendations based on individual user preferences and dietary restrictions.

## Inquiry Data
Category: Feedback Data
Description: Stores user feedback, ratings, reviews, search queries, and usage analytics. Includes allergy and dietary information provided by users, as well as contact and support requests.
Purpose: Guides platform improvements, recipe curation, and recommendation algorithms while ensuring user satisfaction and privacy.

## System Logs
Category: Operational Data
Description: Records system activities, errors, and performance metrics. Captures information related to user sessions, system uptime, and resource utilization.
Purpose: Facilitates system monitoring, troubleshooting, and optimization to ensure smooth operation and user experience.

## ERD
![ERD](https://github.com/KZXkaolin/R-s/blob/main/Screenshot%202024-05-19%20ERD.png)

*

# User Interface Design
The User Interface (UI) Design section outlines the visual and interaction design for the R-s Recipes Archive system. It includes both basic hand-drawn sketches and advanced UI designs to illustrate the progression from initial concepts to finalized designs.

## Basic Hand-Drawn Designs

### Welcome Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/1N.jpeg" alt="RECIPE" width="300"/> <br>
### Login Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/2N.jpeg" alt="RECIPE" width="300"/> <br>
### Home Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/3N.jpeg" alt="RECIPE" width="300"/> <br>
### Recipe Search Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/4N.jpeg" alt="RECIPE" width="300"/> <br>
### Results Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/5N.jpeg" alt="RECIPE" width="300"/> <br>
### Recipe Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/6N.jpeg" alt="RECIPE" width="300"/> <br>

## Generated UI Design

### Welcome Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/1.jpeg" alt="RECIPE" width="300"/> <br>
### Login Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/2.jpeg" alt="RECIPE" width="300"/> <br>
### Home Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/3.jpeg" alt="RECIPE" width="300"/> <br>
### Recipe Search Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/4.jpeg" alt="RECIPE" width="300"/> <br>
### Results Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/5.jpeg" alt="RECIPE" width="300"/> <br>
### Recipe Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/6.jpeg" alt="RECIPE" width="300"/> <br>
### Profile Page
<img src="https://github.com/KZXkaolin/R-s/blob/main/7.jpeg" alt="RECIPE" width="300"/> <br>
*

# Dependencies
Users can use their Facebook and Gmail accounts.