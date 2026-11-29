# Course Title : Software Engineering and Project Management 
# Course Code : ICT3107
**Questions provided by:** Md. Mohitul Islam  
**Student ID:** `IT240645`  
**Total marks:** 40 · **Marks per question:** 5

## Contents

1. [Software Design, Steps and Outcome](#q1-software-design-steps-and-outcome)
2. [Qualities of a Good Software Design](#q2-qualities-of-a-good-software-design)
3. [Software Architecture and Five Styles](#q3-software-architecture-and-five-styles)
4. [MVC and ORM](#q4-mvc-and-orm)
5. [Design Patterns and GoF Classification](#q5-design-patterns-and-gof-classification)
6. [Singleton and Observer](#q6-singleton-and-observer)
7. [Chidamber and Kemerer (CK) Metrics](#q7-chidamber-and-kemerer-ck-metrics)
8. [UI Design Principles and Information Presentation](#q8-ui-design-principles-and-information-presentation)

## Q1. Software Design, Steps and Outcome

**Software design** is the process of using software requirements to decide how a system will be organized and how its parts will work.

1. **Architectural design (high-level design):** Divide the system into major components and define how they interact.
2. **Detailed design:** Specify the desired behaviour of each component, including its internal logic and data.

**Outcome:** A set of models and design documents that record the major decisions and the reasons behind important choices. These guide implementation and help future developers maintain the software.

## Q2. Qualities of a Good Software Design

A good design is easy to understand, test, change and maintain. It uses the following principles.

1. **Modularity:** Divide the system into smaller modules with clear responsibilities and well-defined interfaces.
2. **Low coupling:** Keep dependencies between modules low so changes in one module have less effect on others.
3. **High cohesion:** Keep closely related tasks together within a module so it has a clear purpose.
4. **Abstraction:** Show the details needed for a particular purpose. For example, `withdraw()` shows what operation is available.
5. **Encapsulation:** Bundle data and methods together and restrict direct access to internal details. For example, keep `balance` private and update it through `withdraw()`.

## Q3. Software Architecture and Five Styles

**Software architecture** describes the structures of a system, including its software elements, their relationships and their properties.

1. **Layered:** Organizes the system into layers. In a strict layered design, each layer uses the next lower layer.
2. **Event-based:** Producers publish events, and interested consumers react to them.
3. **MVC:** Separates domain data and logic, display, and input handling into Model, View and Controller.
4. **Repository or blackboard:** Components exchange information through a shared data store.
5. **Pipes and filters:** Each filter transforms data, and pipes carry the output to the next filter.

## Q4. MVC and ORM

### Model–View–Controller (MVC)

MVC separates an application into three parts.

- **Model:** Holds domain data and business logic.
- **View:** Displays information to the user.
- **Controller:** Handles user input, acts on the model and causes the view to update.

For example, when a student clicks **Borrow**, the controller handles the request, the model applies the borrowing rules, and the view displays the result.

### Object-Relational Mapping (ORM)

ORM maps objects to relational database records and back. For example, a `Student` class maps to a table, and each `Student` object maps to a row. An object reference can be stored as a foreign key.

## Q5. Design Patterns and GoF Classification

A **design pattern** is a reusable solution outline for a problem that commonly occurs in software design. The **Gang of Four (GoF)** grouped 23 patterns by purpose.

1. **Creational (5):** Deal with how objects are created. Examples include Singleton and Factory Method.
2. **Structural (7):** Deal with how classes and objects are combined. Examples include Adapter and Decorator.
3. **Behavioural (11):** Deal with how objects communicate and share responsibilities. Examples include Observer and Strategy.

## Q6. Singleton and Observer

### Singleton

Singleton is a **creational pattern** that ensures a class has only one instance and provides a common access point to it. In Java, a typical implementation uses a private constructor and a static `getInstance()` method that returns the same instance.

**Example:** A shared application settings manager.

### Observer

Observer is a **behavioural pattern** that sets up a one-to-many dependency. Observers subscribe to a subject. When the subject changes state, it notifies all registered observers.

**Example:** When a book becomes available, the library app alerts every student who subscribed to its availability.

## Q7. Chidamber and Kemerer (CK) Metrics

1. **CBO (Coupling Between Object Classes):** Counts the distinct classes a class uses. Inheritance is typically excluded.
2. **LCOM (Lack of Cohesion of Methods):** Calculated as `max(0, P − Q)`, where `P` counts method pairs sharing no attributes and `Q` counts pairs sharing at least one attribute. A higher value suggests weaker cohesion.
3. **WMC (Weighted Methods per Class):** The sum of the complexity values of all methods in a class.
4. **DIT (Depth of Inheritance Tree):** The longest path from the class to an inheritance root, measured in links.
5. **NOC (Number of Children):** The number of direct subclasses of a class.

## Q8. UI Design Principles and Information Presentation

### UI Design Principles

- **Learnability and familiarity:** Make the UI easy to learn and use terms that users already know.
- **Consistency and minimal surprise:** Make similar actions work the same way and behave as users expect.
- **Recoverability and guidance:** Let users undo or correct mistakes. Give clear error messages and relevant help.
- **User diversity:** Support users with different abilities, for example through keyboard access.

### Information Presentation

Use a limited set of colours consistently to support tasks and show status changes. Pair important colours with text or icons so users can understand the message even if they cannot distinguish the colours.
# The link of the website of UML diagram : https://mahmud-21.github.io/uml/
