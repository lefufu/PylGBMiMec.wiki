# Syntax 
readMissionFromFile(mission, fileName)  
# Purpose
Load any IL2 GB .Mission file and reference it as an object containing all missions objects
# Parameters
## mission 
The Mission object that will be loaded with the file content and then will contain all the object.
## filename
Name of the .Mission file. It can contain a path but the \ must be doubled (eg "D:\\jeux\\IL-2 Sturmovik Great Battles\\data\\Missions\\MyMission.Mission")  

# Example
newMission=Mission()  
**readMissionFromFile**(newMission,"D:\jeux\IL-2 Sturmovik Great Battles\data\Missions\MyMission.Mission")

