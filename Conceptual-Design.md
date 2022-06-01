# 2. Conceptual Design and Product Architecture
## 2.1 Establishing Functions 
|Sl.No|Functions|
|-----|---------|
|1|Accept Input|
|2|Check the availability|
|3|Process the input|
|4|Display message |
|5|Storing the masks|
|6|Dispense the mask|
|7|Alert the user|
|8|Collecting the coin|
|9|Storing the coin|
|10|Detecting the coins |
## 2.2 Function Tree 
![image](https://user-images.githubusercontent.com/105208992/169705794-cae6508b-f144-42b3-980d-cfa09c0f1227.png)
## 2.3 Function clustering
![Screenshot (8)](https://user-images.githubusercontent.com/105208992/171153384-840e3fcf-5d5c-4fd7-9e09-87158676c88c.png)

 
![Screenshot (5)](https://user-images.githubusercontent.com/105208992/170940263-69a893c0-632c-4127-9270-ed7e97acf5a6.png)

## 2.4 Sub Systems Identified 
1. Mask Handling Unit 
2. Coin Handling Unit 
3. Indication Unit  
## 2.5 Establishing Means - Morphological Chart 
|*|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|-|---------|------|------|------|------|
|1| Sense Number of Masks|Electromagnetic sensors![image](https://user-images.githubusercontent.com/104886891/171316674-fa0e15dc-552d-4994-8755-9fff0150758e.png)|Ultrasonic sensotrs ![image](https://user-images.githubusercontent.com/104886891/171316746-a371bbd9-ac95-4e3e-882e-ba4f791cbf54.png)|Based on IR detection ![image](https://user-images.githubusercontent.com/105208992/169707262-1e236659-71a7-4ccb-aae6-f06b0e001df0.png)|Light sensors ![image](https://user-images.githubusercontent.com/104886891/171317051-1f09ee76-5939-4223-ab56-274466d09a5e.png)|
|2|Storage of Mask|Storing in springs ![image](https://user-images.githubusercontent.com/105208992/169706438-ad80f1f0-97e1-4bdc-9a53-287f8e698e0a.png)|Storing on conveyar belt ![image](https://user-images.githubusercontent.com/105208992/169706468-de8221c9-00ee-4e6c-9e86-039aa3c77dac.png)|Storing in Tray ![image](https://user-images.githubusercontent.com/105208992/169706596-49bdd00e-d063-4665-8369-ce20bd35c8c1.png)|Vertikal storage ![image](https://user-images.githubusercontent.com/104886891/170883117-58c41179-d74f-47a6-926f-87df7bb686eb.png)|
|3|Accept the input|By key inputs ![buttons](https://user-images.githubusercontent.com/105208992/169706716-95bac594-9ad4-4ab1-a8cf-07db77ac5463.jpg)|By voice command ![image](https://user-images.githubusercontent.com/105208992/169706772-cd388b40-9e71-4db7-803b-70e36bbfbde5.png)|Through Touchscreen ![image](https://user-images.githubusercontent.com/105208992/169706843-8357dfda-18f1-469a-9226-a5c62acd6de5.png)|By Motion Gestures![image](https://user-images.githubusercontent.com/105208992/169780959-25bdb6d0-2c2c-4ca9-a814-e92f79f54b84.png)|
|4|Process the input|Logical Means ![image](https://user-images.githubusercontent.com/105208992/169707448-0cdda3d9-0a09-4ead-b73c-e3a57f8d6f71.png)|
|5|Dispense Mask|Spring Dispensing ![image](https://user-images.githubusercontent.com/105208992/169707795-bf48e942-9faa-43b2-b96a-9bc63f843988.png)|Dispensing through conveyor belt ![image](https://user-images.githubusercontent.com/105208992/169707904-bc50a1b6-2ece-4df4-ac98-1921a34332e4.png)|Dispensing by lifting the stack![image](https://user-images.githubusercontent.com/104886891/170883027-822b51f6-4a79-43de-893f-378d41f144de.png)|Dispensing through pushing mechanism ![WhatsApp Image 2022-05-17 at 4 20 48 PM](https://user-images.githubusercontent.com/105208992/169708721-546da371-9267-420c-9c3c-65dd6e2229d1.jpeg)
|6|Alert when the stack is empty|alert with voice message![image](https://user-images.githubusercontent.com/105208992/169781285-209f2f88-66ed-4961-94e2-4ac24ddf6e66.png)|alert by short message service ![image](https://user-images.githubusercontent.com/105208992/169781493-50849e9b-b094-42fa-aaf6-dea4047dc4fd.png)|Buzzer![buzzer](https://user-images.githubusercontent.com/105208992/169781604-9fae7294-4a34-4294-8989-0bf26605cd63.jpg)|display alert message ![image](https://user-images.githubusercontent.com/105208992/170855410-dc9c3ab9-6775-44f1-a915-c845cefe0f87.png)
|7|Output message|Display![image](https://user-images.githubusercontent.com/105208992/170855272-42e63720-da88-4653-b444-18e5e5b3ee2c.png)|Voice message ![image](https://user-images.githubusercontent.com/105208992/170855291-508f6d4d-9941-43ef-9447-88dd4f300073.png)|Buzzer![image](https://user-images.githubusercontent.com/105208992/170855383-c3165427-8706-4f8b-9abb-ce209a995303.png)|_
|8|Coin sensing|Ir sensor![image](https://user-images.githubusercontent.com/105208992/170855453-9c86ce29-a2c7-40d3-98e7-e5f117767456.png)|Ultrasonic sensor ![image](https://user-images.githubusercontent.com/105208992/170855463-8480aa59-921c-4401-b147-bc97bf014326.png)|Electromagnetic sensors![image](https://user-images.githubusercontent.com/105208992/170855476-0a362687-2ab1-45e1-b8bb-1fd8c038dd77.png)|Light sensor![image](https://user-images.githubusercontent.com/105208992/170855495-1149c4d4-69a9-46a9-8e40-2a60da02ee93.png)
|9|Coin storage|Sorted coin stack collection![image](https://user-images.githubusercontent.com/105208992/170855530-9f8f8719-b488-458b-bfe2-d376bb1fb9f4.png)|Coin collecting tray![image](https://user-images.githubusercontent.com/105208992/170855622-21a12085-61a7-4b1f-a7bd-8014a407c6db.png)|Sorting and collecting tray ![image](https://user-images.githubusercontent.com/105208992/170855567-1eb37e11-f7f1-440a-9001-3fd3e0fffbf5.png)|Coin sorting machine ![image](https://user-images.githubusercontent.com/104886891/170883299-c0b57cfe-c415-4ef6-a4ea-95e0b1ce9b6c.png)|

## 2.6 Concept Generation 
### Concept 1
![WhatsApp Image 2022-05-30 at 12 22 00 PM](https://user-images.githubusercontent.com/105208992/170934012-a729b55e-0cef-4ad9-8022-f5f5a35e1a85.jpeg)
    fig. 2

### Concept 2
    
![20220530_004647](https://user-images.githubusercontent.com/104886891/170918627-443e2c4e-3a18-4338-b809-bc93b4c7869e.jpg)

### Concept 3
    
![design](https://user-images.githubusercontent.com/104886891/170938911-a6e82054-71c6-4496-acb2-b8a907f8adc4.jpeg)

### Concept 4
   
![IMG-20220529-WA0000](https://user-images.githubusercontent.com/104886891/170939607-acb57cfc-ef3f-4499-af10-eb2ee669bce3.jpg)

### Concept 5
    
![20220530_004558](https://user-images.githubusercontent.com/104886891/170918561-ce60874b-715f-4780-b6d4-84a1afc05ddd.jpg)




### 2.7 Pugh Chart
|Design Objective|Weights|Design 1|Design 2|Design 3|Design 4|Design 5|
|----------------|-------|--------|--------|--------|--------|--------|
|Machine should be user friendly|8|Dateum|+|+|+|+|
|storing/refilling mechanism should be easy|8|Dateum|+|+|++|++|
|Machine should be built for public use|8|Dateum|0|0|0|0|
|Portability|7|Dateum|0|0|+|+|
|free mask vending|9|Dateum|0|0|0|0|
|Machine should be automatic|8|Dateum|0|0|0|0|
|Machine will be used in offices and hospitals|6|Dateum|0|0|0|0| 
|total| |0|16|16|31|31|
 ### Justifications for scores given
|Design No.|Objectives|Score Alloted| Justification For the score|
|----------|----------|-------------|----------------------------|
|1|Machine should be user friendly|0|Dateum|
| |storing/refilling mechanism should be easy|0|Dateum|
| |Machine should be built for public use|0|Dateum|
| |Portability|0|Dateum|
| |free mask vending|0|Dateum|
| |Machine should be automatic|0|Dateum|
| |Machine will be used in offices and hospitals|0|Dateum|
| | | | |
|2|Machine should be user friendly|8|Voice accessing|
| |storing/refilling mechanism should be easy|8|Refilling is less complicated, horizontal placing|
| |Machine should be built for public use|0|similar to design_1|
| |Portability|0|Same as that of design 1|
| |free mask vending|0|similar to design_1|
| |Machine should be automatic|0|similar to design_1|
| |Machine will be used in offices and hospitals|0|similar to design_1|
| | | | |
|3|Machine should be user-friendly |8|Motion gestures|
| |storing/refilling mechanism should be easy|8|Refilling is less complicated, horizontal placing|
| |Machine should be built for public use|0|similar to design_1|
| |Portability|0|Same as that of design 1|
| |free mask vending|0|similar to design_1|
| |Machine should be automatic|0|similar to design_1|
| |Machine will be used in offices and hospitals|0|similar to design_1|
| | | | |
|4|Machine should be user friendly|8|Touch screen|
| |storing/refilling mechanism should be easy|16|vertical refilling Easy when compared with horizontal placing|
| |Machine should be built for public use|0|similar to design_1|
| |Portability|7|Stack is not much disturbed|
| |free mask vending|0|similar to design_1|
| |Machine should be automatic|0|similar to design_1|
| |Machine will be used in offices and hospitals|0|similar to design_1|
| | | | |
|5|Machine should be user friendly|8|Button Input|
| |storing/refilling mechanism should be easy|16|vertical refilling Easy when compared with horizontal placing|
| |Machine should be built for public use|0|similar to design_1|
| |Portability|7|Stack is not much disturbed|
| |free mask vending|0|similar to design_1|
| |Machine should be automatic|0|similar to design_1|
| |Machine will be used in offices and hospitals|0|similar to design_1|
### Interaction details
|Mask Handling Unit|Coin Handling Unit|Input output indications|
|------------------|------------------|------------------------|
|Spatial| | |
|Data|Yes|Yes|
|Material| | |

|Coin Handling Unit|Mask Handling Unit|Input output indications|
|------------------|------------------|------------------------|
|Spatial| | |
|Data|Yes|Yes|
|Material| | |

|Input output indications|Mask Handling Unit|Coin Handling Unit|
|------------------|------------------|------------------------|
|Spatial| | |
|Data|Yes|Yes|
|Material| | |





