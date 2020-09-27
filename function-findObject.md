# Syntax 
findObject(mission, criteriaList)  
# Purpose
Returns a list of object fullfilling criteria given as parameters
# Parameters
## mission 
The object that contains all the object of a mission
## criteriaList
List of criteria.  One or more criteria in the form "propertyName=Value"
See [here](https://github.com/lefufu/PylGBMiMec/wiki/Property--value-list-definition) for more informations.

# Example
listOfObjects=**findObject**(newMission, Type='Block', XPos=range(29875,29880), ZPos=range(57210, 57215))