## 2. Second problem

You are required to design an algorithm that, based on the travel data of a potential airline customer (age, travel frequency, traveler type, preferred class, preferred destination, financial means, and the possibility of traveling with children), determines the most suitable fare type:

* If the customer is a minor and takes at least 6 flights per year, the fare offered should be **“Pajarillo”** (with a 10% discount off the flight price).
* If the customer is between 18 and 25 years old and is studying at a university in another city, traveling in economy class from their family home at least once a month during the academic months between both cities, they should be offered the **"Gorrión"** fare (with a 15% discount off the flight price).
* If the customer is between 18 and 25 years old, has started working but still lives with their parents, and takes at least three leisure trips a year in economy class, they should be offered the **"Travel While You Can"** fare (with a 5% discount off the flight price); on the other hand, if they no longer live with their parents, they should be offered the **"Daring to Leave the Nest"** fare (with a 25% discount off the flight price).
* If the customer is over 25 years old, has an income above €20,000 but less than €35,000, and takes at least 6 trips a year in economy class to destinations within Europe, they may be offered the **"Discover Europe"** fare (with a 15% discount off the flight price); and if traveling with children (under 12 years old), they may be offered the **"Discover Europe with Your Little Ones"** fare (with a 10% discount off each ticket).
* If the customer is over 25 years old, has an income above €35,000, and takes at least 6 trips a year in business class to destinations in Asia or America, they may be offered the **"Discover the World"** fare (with a 20% discount off the flight price); and if traveling with children (under 12 years old), they may be offered the **"Discover the World with Your Little Ones"** fare (with a 10% discount off each ticket).

It is assumed that no ambiguities exist regarding the type of offer that may be extended to a given customer. If any ambiguities are found, please write the assumptions and exceptions you consider most appropriate.

### Pseudocode

Write at least the pseudocode corresponding to the identified method or methods.

```java
public FareOffer determineFare(int age, int flightsPerYear, boolean isStudent, boolean livesWithParents, double income, CabinClass preferredClass, DestinationRegion preferredRegion, boolean travelsWithChildren) {

    // Check rules in order of priority
    FareOffer offer;

    if ((offer = checkPajarilloFare(age, flightsPerYear)) != null) return offer;
    if ((offer = checkGorrionFare(age, flightsPerYear, isStudent, preferredClass)) != null) return offer;
    if ((offer = checkYoungTravelerFares(age, flightsPerYear, isStudent, livesWithParents, preferredClass)) != null) return offer;
    if ((offer = checkDiscoverEuropeFares(age, income, flightsPerYear, preferredClass, preferredRegion, travelsWithChildren)) != null) return offer;
    if ((offer = checkDiscoverWorldFares(age, income, flightsPerYear, preferredClass, preferredRegion, travelsWithChildren)) != null) return offer;

    return null;
}

public FareOffer checkPajarilloFare(int age, int flightsPerYear) {
    if (isMinor(age) && isFrequentFlyer(flightsPerYear)) {
        return new FareOffer("Pajarillo", 10.0);
    }
    return null;
}

public FareOffer checkGorrionFare(int age, int flightsPerYear, boolean isStudent, CabinClass preferredClass) {
    if (isYoungAdult(age) && isStudent && isEconomyClass(preferredClass) && isVeryFrequentFlyer(flightsPerYear)) {
        return new FareOffer("Gorrión", 15.0);
    }
    return null;
}

public FareOffer checkYoungTravelerFares(int age, int flightsPerYear, boolean isStudent, boolean livesWithParents, CabinClass preferredClass) {
    if (isYoungAdult(age) && !isStudent && isRegularFlyer(flightsPerYear) && isEconomyClass(preferredClass)) {
        if (livesWithParents) {
            return new FareOffer("Travel While You Can", 5.0);
        } else {
            return new FareOffer("Daring to Leave the Nest", 25.0);
        }
    }
    return null;
}

public FareOffer checkDiscoverEuropeFares(int age, double income, int flightsPerYear, CabinClass preferredClass, DestinationRegion preferredRegion, boolean travelsWithChildren) {
    if (isMatureAdult(age) && hasMiddleIncome(income) && isFrequentFlyer(flightsPerYear) && isEconomyClass(preferredClass) && isEuropeDestination(preferredRegion)) {

        if (travelsWithChildren) {
            return new FareOffer("Discover Europe with Your Little Ones", 10.0);
        } else {
            return new FareOffer("Discover Europe", 15.0);
        }
    }
    return null;
}

public FareOffer checkDiscoverWorldFares(int age, double income, int flightsPerYear, CabinClass preferredClass, DestinationRegion preferredRegion, boolean travelsWithChildren) {
    if (isMatureAdult(age) && hasHighIncome(income) && isFrequentFlyer(flightsPerYear) && isBusinessClass(preferredClass) && isLongHaulDestination(preferredRegion)) {

        if (travelsWithChildren) {
            return new FareOffer("Discover the World with Your Little Ones", 10.0);
        } else {
            return new FareOffer("Discover the World", 20.0);
        }
    }
    return null;
}

// Helper Boolean Methods
public boolean isMinor(int age) { return age < 18; }
public boolean isYoungAdult(int age) { return age >= 18 && age <= 25; }
public boolean isMatureAdult(int age) { return age > 25; }
public boolean isRegularFlyer(int flightsPerYear) { return flightsPerYear >= 3; }
public boolean isFrequentFlyer(int flightsPerYear) { return flightsPerYear >= 6; }
public boolean isVeryFrequentFlyer(int flightsPerYear) { return flightsPerYear >= 12; }
public boolean hasMiddleIncome(double income) { return income > 20000 && income < 35000; }
public boolean hasHighIncome(double income) { return income >= 35000; }
public boolean isEconomyClass(CabinClass preferredClass) { return preferredClass == CabinClass.ECONOMY; }
public boolean isBusinessClass(CabinClass preferredClass) { return preferredClass == CabinClass.BUSINESS; }
public boolean isEuropeDestination(DestinationRegion region) { return region == DestinationRegion.EUROPE; }
public boolean isLongHaulDestination(DestinationRegion region) { return region == DestinationRegion.ASIA || region == DestinationRegion.AMERICA; }
```

### Identify the test units

The test units identified for this problem correspond to the methods that encapsulate the business logic and data validation requirements specified in the problem statement:

**FareService.java (Business Logic):**
* `checkPajarilloFare(int age, int flightsPerYear)`
* `checkGorrionFare(int age, int flightsPerYear, boolean isStudent, CabinClass preferredClass)`
* `checkYoungTravelerFares(int age, int flightsPerYear, boolean isStudent, boolean livesWithParents, CabinClass preferredClass)`
* `checkDiscoverEuropeFares(int age, double income, int flightsPerYear, CabinClass preferredClass, DestinationRegion preferredRegion, boolean travelsWithChildren)`
* `checkDiscoverWorldFares(int age, double income, int flightsPerYear, CabinClass preferredClass, DestinationRegion preferredRegion, boolean travelsWithChildren)`

**App.java (Main Application - Input/Output Handling):**
* `main(String[] args)` - Main method that orchestrates input reading and fare determination
* `readCustomerData()` - Private method that reads and validates customer input from console

### 3) Identify the variables that must be considered to test the relevant methods included in the test units.

To test the important method and the constructor validation, the following variables are considered:
* `int age`
* `int flightsPerYear`
* `boolean isStudent`
* `boolean livesWithParents`
* `double income`
* `CabinClass preferredClass`
* `DestinationRegion preferredRegion`
* `boolean travelsWithChildren`

### 4) Identify the test values for each of the above variables

These constitute the corresponding test cases using the three techniques discussed in theory (equivalence classes, boundary value analysis, and error guessing), specifying for each value obtained which technique has been used.

| VARIABLE | PARTITIONS | LIMIT | GUESS |
| :--- | :--- | :--- | :--- |
| **age** | (-∞, 0)<br>[0, 18)<br>[18, 25]<br>(25, +∞) | -1, 0, 1<br>17, 18, 19<br>24, 25, 26 | MinInt, MaxInt<br>1.23, “Hello”, null |
| **flightsPerYear** | (-∞, 0)<br>[0, 3]<br>(3, 6]<br>(6, 12]<br>(12, +∞) | -1, 0, 1<br>2, 3, 4<br>5, 6, 7<br>11, 12, 13 | MinInt, MaxInt<br>1.23, “Hello”, null |
| **isStudent** | True<br>False | | MinInt, MaxInt, 1<br>1.23, “Hello”, null |
| **livesWithParents** | True<br>False | | MinInt, MaxInt, 1<br>1.23, “Hello”, null |
| **income** | [0, 20000]<br>(20000, 35000]<br>(35000, +∞) | -1, 0, 1<br>19999, 20000, 20001<br>34999, 35000, 35001 | MinInt, MaxInt<br>15.99, “Hello”, null |
| **preferredClass** | ECONOMY<br>BUSINESS | | MinInt, MaxInt, 1<br>2.5, “Hello”, null |
| **preferredRegion** | EUROPE<br>ASIA<br>AMERICA<br>OTHER | | MinInt, MaxInt, 1<br>2.5, “Hello”, null |
| **travelsWithChildren** | True<br>False | | MinInt, MaxInt, 1<br>2.5, “Hello”, null |

### 5) Calculate the maximum possible number of test cases (Combinatorial)

**Variable Calculations:**
* **age:** Limits (9) + Guesses (5) = **14 values**
* **flightsPerYear:** Limits (12) + Guesses (5) = **17 values**
* **isStudent:** Limits (2) + Guesses (6) = **8 values**
* **livesWithParents:** Limits (2) + Guesses (6) = **8 values**
* **income:** Limits (9) + Guesses (5) = **14 values**
* **preferredClass:** Limits (2) + Guesses (6) = **8 values**
* **preferredRegion:** Limits (4) + Guesses (6) = **10 values**
* **travelsWithChildren:** Limits (2) + Guesses (6) = **8 values**

**Combinatorial Results:**
* **Each-Use (1-wise):** We select the maximum number of values from the variable with the highest cardinality (flightsPerYear has 17).
    * **EACH-USE = 17 test cases.**
* **Pair-wise (2-wise):** We calculate the product of the two variables with the highest number of values: age (14) * flightsPerYear (17).
    * **PAIR-WISE = 238 test cases.**
* **N-wise (All combinations):** We multiply the total number of values for all variables.
    * 14 * 17 * 14 * 8 * 8 * 8 * 10 * 8 = 136,478,720.
    * **N-WISE = 136,478,720 test cases.**

### 6) Define a set of test cases to fulfill each use.

<img width="550" height="370" alt="image" src="https://github.com/user-attachments/assets/bc8e5de7-aff4-4ac3-91a9-36a6ac49e9a7" />

### 7) Define test sets to achieve pairwise coverage
The results can be verified using the PICT program.

| age | flightsPerYear | isStudent | livesWithParents | income | preferredClass | preferredRegion | travelsWithChildren |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Hello | Hello | False | 0 | BUSINESS | MinInt | 1 |
| 26 | 12 | MaxInt | null | MaxInt | Hello | OTHER | 2.5 |
| -1 | 5 | MinInt | 1 | 0 | 2.5 | EUROPE | False |
| 0 | 11 | MaxInt | 1.23 | 20001 | null | 2.5 | MinInt |
| 18 | 4 | False | MaxInt | 20001 | MinInt | AMERICA | MaxInt |
| Hello | 3 | False | True | 34999 | MaxInt | Hello | null |
| 25 | 3 | 1 | Hello | 35000 | 1 | 1 | Hello |
| 1.23 | MaxInt | False | MinInt | 1.23 | ECONOMY | MaxInt | True |
| MinInt | 1 | null | null | 1 | 1 | ASIA | MinInt |
| null | 1.23 | 1.23 | False | 35001 | 2.5 | null | MaxInt |
| 24 | Hello | 1 | MinInt | Hello | MinInt | ASIA | 2.5 |
| 1.23 | Hello | null | Hello | MinInt | MaxInt | AMERICA | False |
| MinInt | 11 | True | 1 | null | BUSINESS | MaxInt | Hello |
| 1.23 | 12 | Hello | MaxInt | 20000 | null | 1 | null |
| 24 | 5 | null | 1.23 | -1 | ECONOMY | null | 1 |
| 1 | 13 | 1 | 1 | 19999 | Hello | Hello | True |
| MinInt | 4 | 1.23 | True | Hello | ECONOMY | OTHER | False |
| 17 | 1.23 | True | MaxInt | null | MaxInt | EUROPE | 2.5 |
| null | MinInt | MinInt | MinInt | 20001 | 1 | OTHER | 1 |
| 17 | 6 | MinInt | null | MinInt | MinInt | 2.5 | null |
| null | 12 | True | 1 | 35000 | ECONOMY | MinInt | MinInt |
| 1.23 | 4 | MinInt | 1.23 | 34999 | 2.5 | ASIA | Hello |
| 26 | 11 | Hello | True | -1 | 1 | Hello | MaxInt |
| MaxInt | 4 | MaxInt | Hello | 1 | BUSINESS | EUROPE | True |
| 25 | 4 | True | False | 1.23 | Hello | 2.5 | 1 |
| -1 | MaxInt | 1 | null | 35001 | MaxInt | 1 | MinInt |
| 1 | 2 | False | True | MinInt | null | null | Hello |
| 19 | 4 | 1.23 | 1.23 | 35001 | 1 | MaxInt | null |
| 19 | MaxInt | null | MaxInt | 19999 | null | MinInt | False |
| 0 | 12 | null | True | null | 2.5 | AMERICA | True |
| 0 | 0 | 1.23 | MinInt | 19999 | BUSINESS | 1 | MaxInt |
| Hello | MaxInt | Hello | 1.23 | 35000 | BUSINESS | AMERICA | 2.5 |
| 17 | 7 | 1.23 | Hello | 20000 | Hello | ASIA | MaxInt |
| 18 | 6 | MaxInt | False | 34999 | Hello | MaxInt | False |
| MaxInt | MaxInt | MaxInt | False | 0 | MinInt | Hello | Hello |
| null | 2 | 1.23 | MaxInt | MaxInt | MaxInt | 2.5 | True |
| MinInt | 6 | False | Hello | 20001 | 2.5 | MinInt | 2.5 |
| 19 | 0 | False | False | -1 | MinInt | EUROPE | MinInt |
| 24 | 1.23 | True | Hello | 0 | null | OTHER | null |
| 17 | -1 | MaxInt | null | 19999 | ECONOMY | AMERICA | 1 |
| 25 | 1 | Hello | 1 | Hello | MaxInt | OTHER | MaxInt |
| 26 | 3 | 1.23 | 1 | null | null | ASIA | 1 |
| 0 | MaxInt | True | MinInt | -1 | Hello | ASIA | null |
| 1 | 1 | True | 1.23 | 1.23 | MinInt | 1 | False |
| -1 | 4 | null | 1 | 20000 | 1 | null | 2.5 |
| MinInt | MinInt | Hello | null | 35000 | MinInt | null | True |
| 18 | 2 | MinInt | null | 1.23 | BUSINESS | Hello | MinInt |
| MaxInt | 2 | null | MinInt | 35000 | ECONOMY | EUROPE | MaxInt |
| Hello | 5 | MaxInt | MinInt | 1.23 | MaxInt | MinInt | Hello |
| Hello | 7 | 1 | MaxInt | MaxInt | 2.5 | MaxInt | 1 |
| 1.23 | -1 | MinInt | MaxInt | Hello | Hello | null | MinInt |
| 25 | 12 | False | MinInt | 35001 | BUSINESS | Hello | False |
| 26 | MinInt | 1 | True | 1.23 | 2.5 | EUROPE | null |
| 26 | null | Hello | MaxInt | 1 | ECONOMY | 2.5 | Hello |
| MinInt | 7 | MinInt | False | MaxInt | null | AMERICA | null |
| 19 | 13 | MinInt | False | 1.23 | ECONOMY | 1 | 2.5 |
| 18 | 7 | True | True | 20001 | 1 | 1 | True |
| 19 | 0 | True | null | 20000 | 2.5 | Hello | 1 |
| MaxInt | 6 | 1 | 1.23 | MaxInt | 1 | MinInt | MaxInt |
| 25 | Hello | MinInt | True | 1 | null | MaxInt | MinInt |
| null | 0 | null | 1.23 | Hello | Hello | AMERICA | Hello |
| null | 13 | 1 | True | 20000 | BUSINESS | 2.5 | False |
| -1 | 1.23 | Hello | Hello | MaxInt | ECONOMY | ASIA | MinInt |
| Hello | null | null | False | 20000 | MinInt | OTHER | True |
| MaxInt | 3 | Hello | True | 19999 | 2.5 | 2.5 | 2.5 |
| 17 | 5 | 1 | null | 34999 | null | OTHER | True |
| 1 | 0 | MaxInt | 1 | 1 | MaxInt | null | null |
| MaxInt | Hello | False | null | null | Hello | 1 | null |
| 18 | Hello | 1.23 | 1.23 | 19999 | 1 | EUROPE | Hello |
| null | 1 | MinInt | Hello | -1 | null | MaxInt | 2.5 |
| 24 | MaxInt | False | 1 | 20000 | 1 | 2.5 | MaxInt |
| 26 | MaxInt | 1.23 | Hello | 34999 | MinInt | null | 1 |
| 1.23 | 3 | 1.23 | null | 1 | MinInt | MinInt | MaxInt |
| -1 | 11 | False | False | 35000 | MaxInt | ASIA | 1 |
| MaxInt | 13 | 1.23 | MaxInt | 34999 | 1 | AMERICA | MinInt |
| 24 | 13 | Hello | null | 20001 | MaxInt | EUROPE | null |
| 26 | MinInt | null | 1.23 | 0 | MaxInt | MaxInt | MaxInt |
| 25 | 1.23 | MaxInt | 1.23 | MinInt | Hello | MinInt | True |
| 18 | 0 | Hello | MaxInt | 35001 | ECONOMY | OTHER | 2.5 |
| MinInt | Hello | MaxInt | MaxInt | MinInt | ECONOMY | Hello | MaxInt |
| 24 | null | null | True | MaxInt | BUSINESS | Hello | False |
| 19 | -1 | 1 | 1 | 20001 | BUSINESS | ASIA | False |
| 17 | 3 | True | MinInt | 0 | Hello | null | MinInt |
| 1.23 | 5 | True | True | 35001 | Hello | AMERICA | 1 |
| 19 | 12 | MaxInt | 1.23 | -1 | MaxInt | OTHER | Hello |
| null | 7 | Hello | 1.23 | null | MinInt | Hello | False |
| -1 | null | 1.23 | null | 20001 | Hello | MaxInt | null |
| 0 | -1 | Hello | MinInt | 20000 | null | EUROPE | Hello |
| Hello | 4 | 1 | null | 0 | 1 | 1 | True |
| null | -1 | null | False | MinInt | 2.5 | 1 | null |
| 24 | 7 | False | MinInt | 1 | 2.5 | OTHER | MinInt |
| 18 | MaxInt | MaxInt | True | Hello | 2.5 | MinInt | null |
| 25 | 0 | 1.23 | MaxInt | 0 | ECONOMY | ASIA | 2.5 |
| 24 | 12 | MinInt | False | 19999 | MinInt | MaxInt | MaxInt |
| 0 | null | 1 | 1 | -1 | 1 | AMERICA | False |
| Hello | 6 | MinInt | 1 | 35001 | null | ASIA | True |
| 1 | 3 | MinInt | 1.23 | 20000 | ECONOMY | AMERICA | False |
| Hello | 0 | MaxInt | Hello | null | 1 | 2.5 | False |
| MinInt | 0 | 1 | MinInt | 34999 | MaxInt | 1 | 1 |
| 19 | 6 | True | MinInt | null | BUSINESS | null | MaxInt |
| 24 | 1 | MaxInt | MaxInt | 35001 | Hello | MinInt | Hello |
| 0 | 1.23 | False | Hello | Hello | MinInt | Hello | 1 |
| 17 | 4 | Hello | MaxInt | -1 | BUSINESS | MinInt | MinInt |
| -1 | 3 | null | MaxInt | 1.23 | BUSINESS | OTHER | True |
| 17 | Hello | 1 | False | 20001 | ECONOMY | null | Hello |
| MinInt | 5 | 1.23 | MinInt | MinInt | 1 | 2.5 | MinInt |
| Hello | MinInt | True | Hello | 19999 | Hello | ASIA | MinInt |
| 18 | 3 | 1 | 1 | MinInt | null | EUROPE | 1 |
| 25 | 7 | null | 1 | 34999 | MinInt | EUROPE | 2.5 |
| MaxInt | 12 | 1.23 | Hello | 1.23 | 1 | ASIA | 1 |
| -1 | -1 | MinInt | 1.23 | null | MaxInt | Hello | 2.5 |
| 26 | 0 | MinInt | MinInt | MaxInt | Hello | EUROPE | True |
| MaxInt | MinInt | True | False | Hello | null | null | False |
| 1.23 | 2 | 1 | False | null | 1 | OTHER | False |
| 1.23 | MinInt | MaxInt | 1 | MinInt | BUSINESS | 2.5 | 2.5 |
| 1 | 6 | 1.23 | MinInt | 20000 | MaxInt | AMERICA | MinInt |
| MinInt | -1 | 1.23 | True | 35000 | Hello | 2.5 | MaxInt |
| -1 | 12 | True | True | 34999 | null | 2.5 | MaxInt |
| 25 | null | False | Hello | 19999 | MaxInt | null | null |
| 17 | 6 | Hello | 1 | 1.23 | ECONOMY | 1 | MaxInt |
| 26 | 2 | True | 1.23 | 1 | MinInt | 1 | False |
| 24 | 6 | 1.23 | MaxInt | 35000 | null | Hello | Hello |
| MinInt | 12 | 1 | 1.23 | Hello | BUSINESS | EUROPE | null |
| null | MaxInt | False | null | MaxInt | MinInt | EUROPE | False |
| MaxInt | -1 | False | Hello | 35001 | MinInt | MaxInt | True |
| MaxInt | 11 | MinInt | MaxInt | MinInt | ECONOMY | OTHER | null |
| 26 | 13 | False | 1.23 | 35000 | 2.5 | MinInt | Hello |
| 1 | 1.23 | MinInt | null | 35000 | 1 | MaxInt | Hello |
| MinInt | MaxInt | 1.23 | null | -1 | ECONOMY | OTHER | True |
| 0 | 1 | False | False | MaxInt | ECONOMY | null | 2.5 |
| 17 | 1 | MaxInt | True | 35000 | 2.5 | AMERICA | null |
| 19 | MinInt | Hello | True | 1 | Hello | AMERICA | True |
| 25 | 2 | MaxInt | Hello | 20000 | 2.5 | MaxInt | 2.5 |
| 26 | 1.23 | null | MinInt | 20001 | BUSINESS | AMERICA | False |
| MinInt | 3 | Hello | False | 35001 | ECONOMY | MaxInt | 2.5 |
| 18 | 13 | MaxInt | True | 1 | MinInt | ASIA | 1 |
| 18 | 6 | null | True | 0 | MaxInt | 2.5 | 1 |
| -1 | 7 | MaxInt | MinInt | MinInt | ECONOMY | MinInt | Hello |
| null | 5 | False | False | 1 | BUSINESS | ASIA | 2.5 |
| 17 | 13 | null | null | Hello | null | MaxInt | False |
| null | null | MinInt | MinInt | 34999 | null | MinInt | MinInt |
| 24 | 0 | MaxInt | True | 1.23 | null | 1 | True |
| 17 | null | True | 1.23 | MaxInt | 2.5 | 1 | 2.5 |
| 1 | 6 | MinInt | Hello | Hello | 1 | EUROPE | True |
| Hello | 1 | 1.23 | MinInt | MinInt | ECONOMY | EUROPE | True |
| Hello | 13 | True | MinInt | null | ECONOMY | null | MaxInt |
| null | 11 | 1 | null | 0 | 2.5 | MinInt | False |
| 0 | 2 | Hello | MaxInt | 34999 | MaxInt | MinInt | 1 |
| 24 | 3 | MaxInt | False | 34999 | BUSINESS | AMERICA | False |
| 25 | 13 | 1.23 | Hello | MaxInt | ECONOMY | OTHER | MinInt |
| 18 | 5 | Hello | Hello | null | MinInt | Hello | MinInt |
| 19 | 3 | MaxInt | 1 | MaxInt | 2.5 | 2.5 | Hello |
| 1 | null | MaxInt | MaxInt | MinInt | 2.5 | ASIA | MaxInt |
| 24 | 11 | null | MinInt | 1.23 | MinInt | AMERICA | 2.5 |
| 1 | 12 | null | Hello | -1 | 2.5 | 2.5 | 2.5 |
| 0 | null | False | null | 0 | 1 | AMERICA | 1 |
| 19 | null | True | Hello | 35000 | ECONOMY | EUROPE | False |
| 1 | MaxInt | MinInt | Hello | null | ECONOMY | OTHER | True |
| 1.23 | 1.23 | 1 | 1 | 1 | MinInt | Hello | MinInt |
| 1.23 | 11 | null | Hello | 35001 | Hello | EUROPE | True |
| Hello | 1.23 | True | True | 34999 | ECONOMY | 2.5 | True |
| MaxInt | 7 | MinInt | null | -1 | MaxInt | null | MinInt |
| MaxInt | 5 | Hello | MaxInt | 20000 | 1 | 1 | null |
| 18 | MinInt | False | MaxInt | 20000 | ECONOMY | MinInt | Hello |
| 0 | 5 | MaxInt | null | 35000 | MinInt | MaxInt | MaxInt |
| 1.23 | 7 | MinInt | null | 0 | BUSINESS | 2.5 | MinInt |
| null | Hello | MaxInt | 1 | 35001 | 2.5 | 2.5 | True |
| 17 | 2 | False | 1 | 35001 | 1 | Hello | null |
| -1 | 2 | MinInt | 1 | 19999 | Hello | AMERICA | MinInt |
| 26 | null | MinInt | null | Hello | MinInt | 2.5 | MinInt |
| 25 | 5 | null | null | 20001 | 2.5 | AMERICA | Hello |
| 1 | 7 | 1 | Hello | 35001 | null | 1 | MaxInt |
| 18 | -1 | True | MinInt | -1 | 1 | OTHER | Hello |
| 25 | 11 | 1.23 | False | -1 | 2.5 | 1 | Hello |
| MinInt | 1.23 | MinInt | 1 | 20000 | MinInt | 1 | 2.5 |
| 1.23 | 1 | 1 | MinInt | 20001 | BUSINESS | Hello | 1 |
| Hello | 12 | 1.23 | MaxInt | 1 | Hello | null | False |
| 0 | 1.23 | MinInt | False | -1 | MinInt | OTHER | Hello |
| Hello | -1 | null | 1.23 | null | 2.5 | MinInt | True |
| -1 | 1 | MaxInt | MinInt | 1 | MinInt | 2.5 | False |
| null | 3 | False | 1 | Hello | BUSINESS | 1 | MinInt |
| MaxInt | 1.23 | False | 1 | 1.23 | MinInt | null | 2.5 |
| 26 | 5 | MaxInt | False | 19999 | 1 | OTHER | True |
| 26 | 0 | Hello | MinInt | MinInt | 2.5 | MaxInt | 1 |
| 17 | 0 | null | 1 | 1 | Hello | MinInt | Hello |
| 19 | 1 | Hello | null | 34999 | MinInt | null | True |
| 18 | null | False | MaxInt | 35001 | BUSINESS | null | Hello |
| Hello | 3 | null | True | -1 | ECONOMY | ASIA | False |
| MaxInt | null | MinInt | Hello | null | BUSINESS | OTHER | Hello |
| 26 | 4 | True | MinInt | MinInt | null | Hello | MinInt |
| -1 | 0 | MinInt | False | 35000 | BUSINESS | OTHER | null |
| 1 | MinInt | 1.23 | 1 | 34999 | ECONOMY | 1 | True |
| 25 | -1 | MinInt | Hello | 1 | BUSINESS | OTHER | True |
| 17 | MaxInt | MinInt | True | 1 | MaxInt | 2.5 | 2.5 |
| 17 | MinInt | True | MinInt | MaxInt | ECONOMY | Hello | 2.5 |
| 0 | 13 | Hello | False | 35001 | MaxInt | OTHER | Hello |
| 1.23 | Hello | True | MaxInt | MaxInt | ECONOMY | OTHER | 2.5 |
| Hello | Hello | 1 | False | 34999 | MaxInt | Hello | 1 |
| 19 | 5 | null | null | Hello | ECONOMY | AMERICA | MaxInt |
| 25 | MinInt | MinInt | 1.23 | null | BUSINESS | AMERICA | MinInt |
| Hello | 11 | Hello | False | Hello | BUSINESS | null | False |
| MaxInt | 1 | 1.23 | MaxInt | 20000 | Hello | Hello | 2.5 |
| 0 | Hello | 1 | True | 1.23 | ECONOMY | OTHER | True |
| 24 | 2 | 1.23 | MinInt | Hello | null | ASIA | 1 |
| 1 | 11 | 1 | null | MaxInt | ECONOMY | 2.5 | True |
| 18 | 1 | null | MaxInt | 35000 | null | MinInt | 2.5 |
| MinInt | 2 | null | 1 | 0 | BUSINESS | MinInt | True |
| 0 | 7 | False | MinInt | 19999 | MinInt | ASIA | MinInt |
| 24 | 4 | 1 | null | null | MaxInt | 1 | MaxInt |
| 24 | -1 | False | False | MaxInt | MaxInt | 1 | null |
| 17 | 11 | Hello | null | 20000 | Hello | 1 | 2.5 |
| 19 | 2 | 1.23 | False | MinInt | BUSINESS | Hello | null |
| 18 | 11 | 1 | 1 | 19999 | null | OTHER | False |
| 26 | Hello | True | True | 20000 | BUSINESS | MinInt | null |
| MinInt | 1.23 | Hello | 1 | 19999 | BUSINESS | null | True |
| 18 | 12 | False | Hello | 20001 | null | MinInt | 1 |
| -1 | 13 | True | null | -1 | BUSINESS | EUROPE | True |
| 0 | 6 | True | 1.23 | 1 | MinInt | OTHER | Hello |
| 1 | 5 | MinInt | Hello | 20001 | 1 | MinInt | 1 |
| 1.23 | 6 | False | 1 | -1 | BUSINESS | AMERICA | Hello |
| Hello | 2 | True | 1.23 | 20001 | 1 | 1 | 1 |
| 1 | -1 | MinInt | null | 0 | MinInt | AMERICA | False |
| 18 | 5 | 1.23 | 1 | MaxInt | ECONOMY | 2.5 | MaxInt |
| 26 | 1 | False | False | null | ECONOMY | MinInt | MaxInt |
| 1 | 4 | null | 1.23 | MaxInt | MinInt | null | MinInt |
| MinInt | 7 | null | Hello | 1.23 | Hello | MinInt | True |
| 19 | Hello | null | MaxInt | 35000 | MinInt | ASIA | MinInt |
| -1 | MinInt | MinInt | False | -1 | MaxInt | 2.5 | 2.5 |
| 0 | 4 | 1 | MaxInt | 19999 | 2.5 | Hello | null |
| null | 4 | True | MaxInt | 35000 | MinInt | AMERICA | 1 |
| 26 | 6 | Hello | 1.23 | 19999 | Hello | 1 | null |
| 1.23 | null | True | 1.23 | 19999 | Hello | OTHER | Hello |
| MaxInt | 0 | MinInt | Hello | 20001 | ECONOMY | MinInt | True |
| 19 | 7 | MaxInt | MaxInt | 35000 | null | MaxInt | True |
| null | 6 | True | 1.23 | 19999 | MinInt | Hello | True |
| 19 | 1 | True | 1 | 0 | MinInt | 1 | MinInt |
| 18 | 1.23 | null | True | 34999 | null | Hello | MinInt |
| 19 | 11 | null | MinInt | 34999 | ECONOMY | Hello | Hello |
| 26 | -1 | MinInt | 1 | 1.23 | null | null | 1 |
| 0 | 13 | False | Hello | MinInt | null | 1 | Hello |
| 25 | MaxInt | MinInt | True | MinInt | Hello | Hello | Hello |
| MinInt | null | 1 | 1 | 1.23 | null | MaxInt | MaxInt |
| 24 | 12 | 1.23 | 1.23 | MinInt | 1 | MaxInt | True |
| 17 | 12 | 1.23 | Hello | 0 | BUSINESS | 2.5 | 2.5 |
| 0 | MinInt | MaxInt | MinInt | 35001 | 2.5 | 1 | MinInt |
| 0 | 3 | MaxInt | MinInt | 20001 | null | EUROPE | 1 |
| 24 | MinInt | MaxInt | MinInt | 19999 | MinInt | OTHER | MaxInt |
| 19 | 1.23 | 1.23 | MaxInt | 19999 | MinInt | null | MaxInt |
| MinInt | 13 | Hello | MinInt | 0 | MaxInt | OTHER | Hello |
| MaxInt | -1 | MinInt | MaxInt | 34999 | null | Hello | 2.5 |
| 1.23 | 13 | MinInt | MaxInt | 35000 | MinInt | 2.5 | 2.5 |
| 17 | MaxInt | Hello | True | 20001 | null | MinInt | 1 |
| null | 2 | null | False | -1 | 2.5 | AMERICA | 2.5 |
| -1 | Hello | MaxInt | MaxInt | Hello | Hello | MaxInt | Hello |
| 26 | 7 | True | 1 | Hello | MinInt | MinInt | True |
| -1 | 11 | Hello | MaxInt | 1 | BUSINESS | OTHER | False |
| 25 | 6 | True | True | 34999 | 1 | null | Hello |
| -1 | 6 | null | MinInt | 35000 | MinInt | 1 | 1 |
| 26 | 1 | null | False | 19999 | 1 | MinInt | True |
| null | 6 | 1.23 | True | 1.23 | 2.5 | Hello | Hello |
| 1.23 | 0 | null | null | 20000 | ECONOMY | 1 | 1 |
| 26 | 2 | null | Hello | 35001 | 2.5 | 1 | True |
| MaxInt | Hello | False | MinInt | -1 | 2.5 | null | MinInt |

### 8) For code sections involving decisions, propose a set of test cases to achieve decision coverage.

1.  **First decision:** `if (isMinor(age) && isFrequentFlyer(flightsPerYear))`
    * A: `isMinor(age)` => age < 18
    * B: `isFrequentFlyer(flightsPerYear)` => flightsPerYear >= 6

<img width="516" height="107" alt="image" src="https://github.com/user-attachments/assets/1dde8fa8-82aa-40b9-aaaf-1c34e693c871" />


2.  **Second decision:** `if (isYoungAdult(age) && isStudent && isEconomyClass(preferredClass) && isVeryFrequentFlyer(flightsPerYear))`
    * A: `isYoungAdult(age)` => age >= 18 && age <=25
    * B: `isStudent` => true/false
    * C: `isEconomyClass(preferredClass)` => preferredClass == CabinClass.ECONOMY
    * D: `isVeryFrequentFlyer(flightsPerYear))` => flightsPerYear >= 12

<img width="536" height="183" alt="image" src="https://github.com/user-attachments/assets/d20dae3a-dd68-4c52-ac78-29cd9d99aa90" />

3.  **Third decision:** `if (isYoungAdult(age) && !isStudent && isRegularFlyer(flightsPerYear) && isEconomyClass(preferredClass))`
    * A: `isYoungAdult(age)` => age >= 18 && age <= 25
    * B: `!isStudent` => true/false
    * C: `isRegularFlyer(flightsPerYear))` => flightsPerYear >= 3
    * D: `isEconomyClass(preferredClass)` => preferredClass == CabinClass.ECONOMY

<img width="540" height="187" alt="image" src="https://github.com/user-attachments/assets/b692c531-e2c1-4c00-8147-5295647cf689" />


4.  **Fourth decision:** `isMatureAdult(age) && hasMiddleIncome(income) && isFrequentFlyer(flightsPerYear) && isEconomyClass(preferredClass) && isEuropeDestination(preferredRegion)`
    * A: `isMatureAdult(age)` => age > 25
    * B: `hasMiddleIncome(income)` => income > 20000 && income < 35000
    * C: `isFrequentFlyer(flightsPerYear))` => flightsPerYear >= 6
    * D: `isEconomyClass(preferredClass)` => preferredClass == CabinClass.ECONOMY
    * E: `isEuropeDestination(preferredRegion)` => region == DestinationRegion.EUROPE

<img width="541" height="511" alt="image" src="https://github.com/user-attachments/assets/e722f291-485f-4a8b-8d6a-e79caf415e4c" />

5.  **Fifth decision:** `if (isMatureAdult(age) && hasHighIncome(income) && isFrequentFlyer(flightsPerYear) && isBusinessClass(preferredClass) && isLongHaulDestination(preferredRegion))`
    * A: `isMatureAdult(age)` => age > 25
    * B: `hasHighIncome(income)` => income >= 35000
    * C: `isFrequentFlyer(flightsPerYear))` => flightsPerYear >= 6
    * D: `isBusinessClass(preferredClass)` => preferredClass == CabinClass.BUSINESS
    * E: `isLongHaulDestination(preferredRegion)` => region == DestinationRegion.ASIA || region == DestinationRegion.AMERICA

<img width="538" height="508" alt="image" src="https://github.com/user-attachments/assets/3702f142-c1ef-44d4-95de-a5d49829eb4d" />


### 9) For code sections involving decisions, propose a set of test cases to achieve MC/DC coverage.

1.  **First decision:** `if (isMinor(age) && isFrequentFlyer(flightsPerYear))`
    * A: `isMinor(age)` => age < 18
    * B: `isFrequentFlyer(flightsPerYear)` => flightsPerYear >= 6

<img width="530" height="98" alt="image" src="https://github.com/user-attachments/assets/12038479-69ce-4fa5-a938-d4a4cf2a6db8" />


2.  **Second decision:** `if (isYoungAdult(age) && isStudent && isEconomyClass(preferredClass) && isVeryFrequentFlyer(flightsPerYear))`
    * A: `isYoungAdult(age)` => age >= 18 && age <=25
    * B: `isStudent` => true/false
    * C: `isEconomyClass(preferredClass)` => preferredClass == CabinClass.ECONOMY
    * D: `isVeryFrequentFlyer(flightsPerYear))` => flightsPerYear >= 12

<img width="538" height="121" alt="image" src="https://github.com/user-attachments/assets/7a8079db-35a9-4a7a-a696-390c64214686" />


3.  **Third decision:** `if (isYoungAdult(age) && !isStudent && isRegularFlyer(flightsPerYear) && isEconomyClass(preferredClass))`
    * A: `isYoungAdult(age)` => age >= 18 && age <= 25
    * B: `!isStudent` => true/false
    * C: `isRegularFlyer(flightsPerYear))` => flightsPerYear >= 3
    * D: `isEconomyClass(preferredClass)` => preferredClass == CabinClass.ECONOMY

<img width="545" height="123" alt="image" src="https://github.com/user-attachments/assets/35d5e518-da02-4486-b354-e23b535ed6b0" />


4.  **Fourth decision:** `isMatureAdult(age) && hasMiddleIncome(income) && isFrequentFlyer(flightsPerYear) && isEconomyClass(preferredClass) && isEuropeDestination(preferredRegion)`
    * A: `isMatureAdult(age)` => age > 25
    * B: `hasMiddleIncome(income)` => income > 20000 && income < 35000
    * C: `isFrequentFlyer(flightsPerYear))` => flightsPerYear >= 6
    * D: `isEconomyClass(preferredClass)` => preferredClass == CabinClass.ECONOMY
    * E: `isEuropeDestination(preferredRegion)` => region == DestinationRegion.EUROPE

<img width="538" height="156" alt="image" src="https://github.com/user-attachments/assets/2f4e00d1-d66a-40d7-a7f7-8f840877f957" />


5.  **Fifth decision:** `if (isMatureAdult(age) && hasHighIncome(income) && isFrequentFlyer(flightsPerYear) && isBusinessClass(preferredClass) && isLongHaulDestination(preferredRegion))`
    * A: `isMatureAdult(age)` => age > 25
    * B: `hasHighIncome(income)` => income >= 35000
    * C: `isFrequentFlyer(flightsPerYear))` => flightsPerYear >= 6
    * D: `isBusinessClass(preferredClass)` => preferredClass == CabinClass.BUSINESS
    * E: `isLongHaulDestination(preferredRegion)` => region == DestinationRegion.ASIA || region == DestinationRegion.AMERICA

<img width="533" height="158" alt="image" src="https://github.com/user-attachments/assets/3cf84b1c-01f4-472a-8e83-d37784bf6a14" />


### 10) Comment on the results regarding the number of test cases obtained in sections 4, 5, and 6

**Combinatorial Test Coverage Analysis**

* **N-wise (Complete Coverage):** 136,478,720 test cases. Theoretically "perfect" coverage (all combinations), but practically impossible due to the "combinatorial explosion" of resources required.
* **Each-use (Minimum Coverage):** 17 test cases. Represents the minimum acceptable subset, ensuring every value is used at least once (1-wise coverage). Weak for detecting interaction defects but excellent for basic input validation ("smoke testing").
* **Pairwise (Optimal Balance):** Estimated 238 test cases. The optimal balance. It tests all possible pairs (2-wise), covering the vast majority of bugs (90-95%) caused by the interaction of two variables, bridging the gap between Each-use and N-wise.

**Program Implementation's Influence on Test Design**

The implementation significantly influences test design, especially in Boundary Value Analysis and Error Guessing:
* **Data Type:** Boundary tests (e.g., MinInt, MaxInt) assume specific program data types (e.g., 32-bit integer). A change (to Long or Unsigned Int) requires test redesign.
* **Error Handling:** Tests using invalid values (e.g., "Hello" in a numeric field, null) specifically target the program's error handling and parsing logic.
* **Business Rules:** Test boundaries (e.g., Age 18, 25; Income 20,000) are derived directly from the implemented business logic. Any change in the code's rules requires immediate test updates.

In summary, while testing is "Black Box" based on specifications, Error Guessing and Boundary Value choices rely heavily on assumptions about the software's underlying implementation (data types, parsing, and memory handling).