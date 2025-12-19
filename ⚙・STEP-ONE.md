### 1. Project Overview & Objectives

* **Goal:** Implement the logic for the **Airline Fare Calculator**. The system determines the most suitable fare offer for a customer based on their age, travel habits, income, and flight preferences.
* **Build Tool:** Maven.
* **Methodology:** The implementation focuses on **Priority Logic** and **Business Rule Encapsulation**. Since multiple fares might technically apply to a user, the system must enforce a strict hierarchy of offers (e.g., "Pajarillo" checks before "Discover Europe").



### 2. Architectural Design

We followed a modular design to handle the complexity of the boolean conditions described in the problem statement.

#### 2.1. Domain Layer (Business Logic)

This layer contains the core algorithm.

* **Class:** `FareCalculator` (or `AirlineService`).
* **Core Method:** `determineFare(...)`.
* **Data Models:**
* 
`FareOffer`: A simple POJO (Plain Old Java Object) containing the offer name (String) and the discount percentage (double).


* 
**Enums:** `CabinClass` (ECONOMY, BUSINESS) and `DestinationRegion` (EUROPE, ASIA, AMERICA, OTHER) were introduced to replace error-prone string inputs .




* **Logic Structure (Priority Chain):**
The `determineFare` method acts as a facade that checks rules in a specific order. If a rule matches, it returns immediately, ensuring the customer gets the correct prioritized offer:
1. 
`checkPajarilloFare` 


2. 
`checkGorrionFare` 


3. 
`checkYoungTravelerFares` 


4. 
`checkDiscoverEuropeFares` 


5. 
`checkDiscoverWorldFares` 





#### 2.2. Helper Methods (Refactoring)

To avoid a "God Method" with complex `if` statements, we decomposed the conditions into semantic boolean methods as suggested in the pseudocode :

* `isMinor(int age)`
* `isYoungAdult(int age)`
* `isFrequentFlyer(int flights)`
* `hasMiddleIncome(double income)`
* Etc.

### 3. Implementation Process: "How we got here"

The coding process addressed the following challenges:

1. **Requirement Analysis:**
* Identified strictly defined user segments (Minors, Students 18-25, Workers 18-25, Adults >25).
* Mapped "Ambiguities" to specific implementations (e.g., "traveling at least once a month" was implemented as `flightsPerYear >= 12` inside `isVeryFrequentFlyer`).




2. **SOLID Principles:**
* **Open/Closed Principle:** By separating each fare check into its own private method (`checkPajarilloFare`, etc.), adding a new fare type in the future requires adding a new method and one line in the main chain, minimizing risk to existing logic.


3. **Defensive Programming:**
* Although the instructions focus on the algorithm, input types were chosen to prevent invalid states (e.g., using Enums for regions prevents typos like "Eurpoe").



### 4. Technical Details & Conventions

* **Language:** Java.
* **Input Variables:**
* `int age`, `int flightsPerYear`
* `boolean isStudent`, `boolean livesWithParents`, `boolean travelsWithChildren`
* `double income`
* `CabinClass preferredClass`, `DestinationRegion preferredRegion`


* **Return Type:** `FareOffer` object (or `null` if no discount applies).

### 5. Next Steps (Handover)

This implementation is now ready for **Pair 2**. The testing strategy must focus on:

1. **Decision Coverage:** Verifying that the priority order is respected (e.g., a customer who qualifies for both "Pajarillo" and "Gorrion" *must* get "Pajarillo").
2. **Boundary Value Analysis:** Critical boundaries are Age (18, 25), Income (20000, 35000), and Flights (3, 6, 12).
3. **Combinatorial Testing:** Due to the high number of boolean flags, Pairwise testing (using tools like PICT) is recommended to reduce the test suite size while maintaining coverage.