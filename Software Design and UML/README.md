# Software Engineering and Project Management

## Topic: Software Design

**Questions provided by:** Md. Rakibul Islam\
**Answered by:** Ishtiak Ahmed Ayon\
**Student ID:** IT-24029\
**Date:** 26-11-26

------------------------------------------------------------------------

## Section A: Knowledge (C1 -- Remember)

### 1. Define software design. Name the two basic steps of the design process.

**Software design** is the process of defining a software system's
architecture, components, interfaces, and data to satisfy its
requirements.

The two basic steps are: 1. **Architectural design:** Defines the
overall structure and major components of the system. 2. **Detailed
design:** Specifies the internal details of each component, including
algorithms and data structures.

### 2. Define coupling and cohesion. Which should be high or low?

-   **Coupling** is the degree of dependency between software modules.
    Good design aims for **low coupling**.
-   **Cohesion** is the degree to which the elements within a module
    belong together. Good design aims for **high cohesion**.

### 3. What do DIT and NOC measure?

-   **DIT (Depth of Inheritance Tree):** Measures the number of
    inheritance levels from a class to the root of the inheritance
    hierarchy.
-   **NOC (Number of Children):** Measures the number of immediate
    subclasses of a class.

### 4. List any four software architectural styles.

1.  Layered architecture
2.  Pipes-and-Filters
3.  Model--View--Controller (MVC)
4.  Client--Server

### 5. Name the three categories of GoF patterns and give one example of each.

  Category     Example
  ------------ ----------------
  Creational   Factory Method
  Structural   Adapter
  Behavioral   Strategy

------------------------------------------------------------------------

## Section B: Understanding (C2 -- Understand)

### 6. How do modularity, low coupling, and high cohesion improve maintainability?

**Modularity** divides a system into separate, manageable modules. **Low
coupling** reduces dependencies between modules, while **high cohesion**
keeps each module focused on one related responsibility.

For example, in an online store, payment processing can be implemented
as a separate module. If payment logic is highly cohesive and loosely
coupled from the order and inventory modules, a developer can update or
replace the payment provider with minimal changes elsewhere. This makes
the system easier to understand, test, debug, and maintain.

### 7. Explain LCOM2 = 0 and LCOM2 = 1. Why does LCOM3 \> 1 indicate dead attributes?

**LCOM (Lack of Cohesion of Methods)** measures how little the methods
of a class share common attributes.

-   **LCOM2 = 0:** The class has no lack of cohesion according to this
    metric; its methods share attribute usage sufficiently.
-   **LCOM2 = 1:** The class has maximum lack of cohesion according to
    the normalized LCOM2 metric; its methods do not share attributes.
-   **LCOM3 \> 1:** This indicates that at least one attribute is not
    used by any method of the class. Such an attribute is a **dead
    attribute** and may be unnecessary.

*Note:* These interpretations assume the commonly used normalized LCOM2
and LCOM3 definitions taught in software metrics.

### 8. Describe MVC with a labelled diagram. Distinguish it from Pipes-and-Filters.

**Model--View--Controller (MVC)** separates an application into three
components:

-   **Model:** Manages application data and business logic.
-   **View:** Presents data to the user.
-   **Controller:** Handles user input and coordinates updates to the
    model and view.

``` text
             User
              |
              v
       +--------------+
       |     View     |
       +--------------+
              |
        User input
              v
       +--------------+
       |  Controller  |
       +--------------+
              |
       Updates/commands
              v
       +--------------+
       |    Model     |
       +--------------+
              |
        Model changes
              v
       +--------------+
       |     View     |
       +--------------+
```

**Difference from Pipes-and-Filters:**

-   **MVC** organizes an interactive application around presentation,
    input handling, and data/business logic.
-   **Pipes-and-Filters** organizes processing as a sequence of
    independent filters. Each filter transforms data and passes it
    through pipes to the next filter.

### 9. Explain the Strategy pattern: intent, participants, benefits, and liability.

**Intent:** Define a family of algorithms, encapsulate each one, and
make them interchangeable so that the algorithm can vary independently
from its clients.

**Participants:** - **Context:** Maintains a reference to a Strategy and
delegates the algorithm to it. - **Strategy:** Declares a common
interface for the algorithms. - **ConcreteStrategy:** Implements a
specific algorithm.

**Example:** A navigation application can use different route
strategies, such as the shortest route or the fastest route.

**Benefits:** 1. Algorithms can be changed at runtime without changing
the Context. 2. Each algorithm is encapsulated separately, reducing
conditional logic and supporting easier extension.

**Liability:** The system gains additional classes and may require
clients to understand or select the appropriate strategy.

### 10. Distinguish Single Table, Class Table, and Concrete Table Inheritance mapping. Give one advantage of each.

These are ORM inheritance-mapping approaches used to store an
object-oriented class hierarchy in relational tables.

  -----------------------------------------------------------------------
  Mapping                 Description             One advantage
  ----------------------- ----------------------- -----------------------
  **Single Table**        Stores the base class   Simple queries; no
                          and all subclasses in   joins are needed to
                          one table, using a      retrieve subclass data.
                          discriminator column to 
                          identify the type.      

  **Class Table**         Stores base-class       Avoids duplicated
                          attributes in one table inherited columns and
                          and each subclass's     supports normalized
                          attributes in its own   data.
                          table, linked by a      
                          shared key.             

  **Concrete Table        Gives each concrete     Subclass data can be
  Inheritance**           subclass its own table  retrieved without
                          containing both         joins.
                          inherited and           
                          subclass-specific       
                          attributes.             
  -----------------------------------------------------------------------

------------------------------------------------------------------------
