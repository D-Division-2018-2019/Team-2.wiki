# Identified and prioritised objectives:

1. Ease of use
2. Precision
3. Cost
4. Use of standard parts
5. Maintenance

# Weightage for the objectives:

| Objectives | Weightage |
|------------|-----------|
| Ease of use | 9 |
| Precision | 7 |
| Cost | 6 |
| Use of standard parts | 4 |
| Maintenance| 3 |

# PUGH Chart:
| Objectives |Weightage | Design 1| Design 2| Design 3| Design 4|
|------------|----------|---------|---------|---------|---------|
| Ease of use |9|0| Datum|+|+|
| Precision |7|0| Datum|-|-|
| Cost |6|+| Datum|--|-|
| Use of standard parts |4|0 | Datum |-|-|
| Maintenance|3|0| Datum|+|0 |
| +Score | |6| Datum|12|9|
| -Score | |0| Datum|-23|-17|
| Total | |+6 | Datum|-11|-8|

The basic concept selected is: Design 1 

# Justification:
| Design No.| Objective| Score given| Justification |
|-----------|----------|-------------|---------------|
| 1| Ease of use |0| It is a bit difficult to load the object horizontally than placing it vertically| 
| | Precision |0|Mechanism used is easy and works accurately| 
| | Cost |6|Mechanism is simple and so the cost of construction is less | 
| | Use of standard parts |0| Components used are similar to that of datum and are easily available|
| | Maintenance|0|Rack and pinion mechanism has been used which might be difficult for the user to maintain and repair| 
| 2| Ease of use | |-| 
| | Precision | |-| 
| | Cost | |-| 
| | Use of standard parts | |-|
| | Maintenance| |-| 
| 3| Ease of use |9|Placing the object vertically is easier than placing it diagonally or horizontally | 
| | Precision |-7|The object may wobble and thus it may make very less errors| 
| | Cost |-12|The components' cost is a bit high and hence the cost of construction of the robotic arm is more | 
| | Use of standard parts |-4|The components required are not easily available and should be prepared manually|
| | Maintenance|3|No special mechanisms are used.So it is easier for the user to maintain the device| 
| 4| Ease of use |9|Placing object vertically is easier than placing it diagonally or horizontally | 
| | Precision |-7|Mechanism is complex and hence it can make errors | 
| | Cost |-6| The components required are more and so cost is more| 
| | Use of standard parts |-4|The components required are not easily available and should be prepared manually |
| | Maintenance|0|Rack and pinion mechanism and screw mechanism has been used which may be difficult for the user to maintain and repair | 

#  Selection of design
## According to the PUGH chart, design 1 scores the highest and is the best among the 4 designs. So, design 1 is selected .
![picsart_09-08-01 06 53](https://user-images.githubusercontent.com/42511598/45262005-214ba880-b42b-11e8-9df0-0b175296b9ba.jpg)
Fig. 1

# Function Tree:

![capture](https://user-images.githubusercontent.com/42512308/45563077-df2ac880-b869-11e8-9e9a-db0fd20939b8.PNG)

## Function and subfunctions
|Sr.no |Function |Subfunctions|
|------|---------|------------|
1.|Turn on/off the device|Supply power to all electronic components|
| | |Cut power supply from electronic components|
2.|Read user input|Read pattern choice|
| | |Send pattern data to drawing section|
3.|Hold object and drawing tool|Accept and hold the object|
| | |Accept and hold the drawing tool|
4.|Draw pattern|Draw on cylindrical object|





## Clustering of the systems
![c1](https://user-images.githubusercontent.com/42509490/45581997-f9928f80-b8c5-11e8-99aa-39cb7d6a8b07.PNG)
Fig. 2 

### Subsystems identified
* Drawing unit
* Holding unit
* Input system

## Interactions between subsystems
### 1.Drawing unit

|  |Holding unit|Input system|
|--|-------------|------------|
|Material|0|0|
|Data|0|0|
|Energy |0|0|
|Spatial arrangements|1|0|

### Justifications:
**Drawing unit--> Holding unit(Spatial arrangement) :** Holding unit and Drawing unit touch each other in order to draw on the object and are attached to the same base. Holding unit is attached to the base using a stepper motor and adjustor while drawing unit is attached to the base with a permanent joint.


### 2.Holding unit


| |Drawing unit|Input system|
|-|-------------|------------|
|Material|0|0|
|Data|0|0|
|Energy |0|0|
|Spatial arrangements|1|0|

### Justifications:
**Holding unit--> Drawing unit(Spatial arrangement) :** Holding unit and Drawing unit touch each other in order to draw on the object and are attached to the same base. Holding unit is attached to the base using a stepper motor and adjustor while drawing unit is attached to the base with a permanent joint.


### 3.Input system

| |Holding unit|Drawing unit|
|-|-------------|------------|
|Material|0|0|
|Data|1|1|
|Energy |1|1|
|Spatial arrangements|0|0|


### Justifications:
**Input system--> Holding unit(Data) :** Input system sends data to holding unit in order to rotate the object

**Input system--> Drawing unit(Data) :** Input system sends data to drawing unit in order to control the drawing tool

**Input system--> Holding unit(Energy) :** Input system transfers energy to holding unit in order to supply power to all the components in holding unit

**Input system--> Drawing unit(Energy) :** Input system transfers energy to drawing unit in order to supply power to all the components in drawing unit


