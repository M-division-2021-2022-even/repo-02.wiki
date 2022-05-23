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
## 2.3 Sub Systems Identified 
1. Mask Handling Unit 
2. Coin Handling Unit 
3. Processing Unit
4. Alert unit 
## Establishing Means - Morphological Chart 
|*|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|-|---------|------|------|------|------|
|1| Sense Number of Masks|Counting based on spring rotation ![spring](https://user-images.githubusercontent.com/105208992/169706190-f98cc5cf-bcfd-441e-a9d8-13efcaa04419.jpg)|Counting based on valid inputs ![touchscreen](https://user-images.githubusercontent.com/105208992/169706252-bd8627be-f83b-49a7-b3bf-179c7bfd0387.jpg)|Based on IR detection ![image](https://user-images.githubusercontent.com/105208992/169707262-1e236659-71a7-4ccb-aae6-f06b0e001df0.png)
|2|Storage of Mask|Storing in springs ![image](https://user-images.githubusercontent.com/105208992/169706438-ad80f1f0-97e1-4bdc-9a53-287f8e698e0a.png)|Storing on conveyar belt ![image](https://user-images.githubusercontent.com/105208992/169706468-de8221c9-00ee-4e6c-9e86-039aa3c77dac.png)|Storing in Tray ![image](https://user-images.githubusercontent.com/105208992/169706596-49bdd00e-d063-4665-8369-ce20bd35c8c1.png)|
|3|Check the availability |Logical Means ![image](https://user-images.githubusercontent.com/105208992/169706672-2c32c76d-314a-43f6-b543-a040ae21f9ee.png)|
|4|Accept the input|By key inputs ![buttons](https://user-images.githubusercontent.com/105208992/169706716-95bac594-9ad4-4ab1-a8cf-07db77ac5463.jpg)|By voice command ![image](https://user-images.githubusercontent.com/105208992/169706772-cd388b40-9e71-4db7-803b-70e36bbfbde5.png)|Through Touchscreen ![image](https://user-images.githubusercontent.com/105208992/169706843-8357dfda-18f1-469a-9226-a5c62acd6de5.png)|By Motion Gestures![image](https://user-images.githubusercontent.com/105208992/169780959-25bdb6d0-2c2c-4ca9-a814-e92f79f54b84.png)|
|5|Process the input|Logical Means ![image](https://user-images.githubusercontent.com/105208992/169707448-0cdda3d9-0a09-4ead-b73c-e3a57f8d6f71.png)|
|6|Dispense Mask|Spring Dispensing ![image](https://user-images.githubusercontent.com/105208992/169707795-bf48e942-9faa-43b2-b96a-9bc63f843988.png)|Dispensing through conveyor belt ![image](https://user-images.githubusercontent.com/105208992/169707904-bc50a1b6-2ece-4df4-ac98-1921a34332e4.png)|Dispensing by lifting the stack |Dispensing through pushing mechanism ![WhatsApp Image 2022-05-17 at 4 20 48 PM](https://user-images.githubusercontent.com/105208992/169708721-546da371-9267-420c-9c3c-65dd6e2229d1.jpeg)
|7|Alert when the stack is empty|alert with voice message![image](https://user-images.githubusercontent.com/105208992/169781285-209f2f88-66ed-4961-94e2-4ac24ddf6e66.png)|alert by short message service ![image](https://user-images.githubusercontent.com/105208992/169781493-50849e9b-b094-42fa-aaf6-dea4047dc4fd.png)|Buzzer![buzzer](https://user-images.githubusercontent.com/105208992/169781604-9fae7294-4a34-4294-8989-0bf26605cd63.jpg)|display alert message|8|Output message|Display|Voice message|Buzzer|_|9|Coin sensing|Ir sensor|Ultrasonic sensor|Electromagnetic sensors|Light sensor|10|Coin storage|Sorted coin stack collection|Coin collecting tray|Sorting and collecting tray|Coin sorting machine|
|8|Output message|Display           |voice message     |buzzer       |
|9|coin sensing|Ir sensors          |Ultrasonic sensor        |Electromagnetic sensor           |Light sensors                   |          
|10|coin storage|sorted coin stack collection      |Coin collecting tray       |sorting and collecting tray|coin sorting machine      |















