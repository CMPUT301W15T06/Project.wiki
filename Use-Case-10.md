# US10.01.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US10_01_01_Test.java)

* Use case name:              SetHomeGeolocation
* Participating actors:       Claimant
* Goal:                       set home geolocation in application
* Trigger:                    claimant chooses "Set home geolocation" in option menu
* Precondition:               User is a claimant
* Postcondition:              claimant saves home geolocation
* Basic Flow:
    1. System prompts claim list
    2. claimant clicks option menu
    3. System prompts a dialogue of option list
    4. Claimant clicks "Set home geolocation" 
    5. System prompts a world map
    6. Claimant choose location on map
    7. System prompts GPS location under the map and save data

# US10.02.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US10_02_01_Test.java)

* Use case name:              SpecifyGeolocation
* Participating actors:       Claimant
* Goal:                       specify a geolocation assisted by GPS and map
* Trigger:                    claimant chooses to set location
* Precondition:               User is a claimant
* Postcondition:              claimant set GPS location throw map
* Basic Flow:
    1. System prompts a world map
    2. Claimant choose location on map
    3. System prompts GPS location under the map and save data

# US10.03.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US10_03_01_Test.java)

* Use case name:              ViewGeolocation
* Participating actors:       Claimant
* Goal:                       view a geolocation on map
* Trigger:                    claimant chooses to view location
* Precondition:               User is a claimant
* Postcondition:              claimant view a set or attached location on map
* Basic Flow:
    1. Claimant choose to view a set or attached location
    2. System prompts a map, which specifies location by red spot. And system prompts GPS location under map

