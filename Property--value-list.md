# Definition
The criteria list is used in some search and modify command. It is a suite of "propertyName=value" command.
## propertyName 
propertyName are taken from object of .Mission file, so they aree not static, they are loaded from the mission file. Some specific keyword done for MiMec are also available.
The Mimec and most common propertyName can be found here.
## value
value can be 
* a unitary value  
  eg : XPos=23.1, Name="Plane1", Enabled=1
* a range value  
In this case, the number provided must be integer, even if the property is a float
  eg : XPos=range(29875,29880) 
* a list value  
Multiple values enclosed by [] and separated by ,
  eg : ObjScriptList=['luascripts\\worldobjects\\planes\\bf109g4.txt', 'luascripts\\worldobjects\\planes\\p40e1.txt']