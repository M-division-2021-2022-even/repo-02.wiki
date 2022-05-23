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
|3|Check the availability |Logical Means ![image](https://user-images.githubusercontent.com/105208992/169706672-2c32c76d-314a-43f6-b543-a040ae21f9ee.png)|.|.|.|4|Accept the input|By key inputs ![buttons](https://user-images.githubusercontent.com/105208992/169706716-95bac594-9ad4-4ab1-a8cf-07db77ac5463.jpg)|By voice command ![image](https://user-images.githubusercontent.com/105208992/169706772-cd388b40-9e71-4db7-803b-70e36bbfbde5.png)|Through Touchscreen ![image](https://user-images.githubusercontent.com/105208992/169706843-8357dfda-18f1-469a-9226-a5c62acd6de5.png)|By Motion Gestures ![image](https://user-images.githubusercontent.com/105208992/169707363-c8438d19-76fa-444e-81a1-3c118a07ff7f.png)|5|Process the input|Logical Means ![image](https://user-images.githubusercontent.com/105208992/169707448-0cdda3d9-0a09-4ead-b73c-e3a57f8d6f71.png)|.|.|.|6|Dispense Mask|Spring Dispensing ![image](https://user-images.githubusercontent.com/105208992/169707795-bf48e942-9faa-43b2-b96a-9bc63f843988.png)|Dispensing through conveyor belt ![image](https://user-images.githubusercontent.com/105208992/169707904-bc50a1b6-2ece-4df4-ac98-1921a34332e4.png)|Dispensing by lifting the stack |Dispensing through pushing mechanism ![WhatsApp Image 2022-05-17 at 4 20 48 PM](https://user-images.githubusercontent.com/105208992/169708721-546da371-9267-420c-9c3c-65dd6e2229d1.jpeg)|7|Alert when the stack is empty|alert with voice message ![image](https://user-images.githubusercontent.com/105208992/169763700-0ef5b693-38c4-4fb6-96ee-765b76347356.png)|alert by short message service ![image](https://user-images.githubusercontent.com/105208992/169763958-50885965-2692-4e92-99bf-df70c2a420fe.png)|Buzzer ![buzzer](https://user-images.githubusercontent.com/105208992/169764088-4568201c-182a-4a45-a858-f3f4196a4495.jpg)|display alert message ![image](https://user-images.githubusercontent.com/105208992/169764285-b568ec67-2b29-4669-9e14-89f341a74e0f.png)|8|Output message |Display ![led display](https://user-images.githubusercontent.com/105208992/169764413-0b01af7c-b41b-4a96-90f7-02028706ca08.jpg)|Voice message ![image](https://user-images.githubusercontent.com/105208992/169765276-72d5e01b-9fea-47f4-9a48-5ddc4a3746f7.png)|Buzzer ![image](https://user-images.githubusercontent.com/105208992/169765433-ed1721b5-b41f-4585-9f04-9a7fd543aeac.png)|_|9|Coin sensing|Ir sensor![image](https://user-images.githubusercontent.com/105208992/169765836-04b9f661-fb6a-41e7-a05f-4bcc865cbf85.png)|Ultrasonic sensor![image](https://user-images.githubusercontent.com/105208992/169765961-fc75db8f-8207-4abc-8499-5f530982ce51.png)|Electromagnetic sensors![image](https://user-images.githubusercontent.com/105208992/169766106-32b30bba-1e79-421a-9a42-f1726c7f2b71.png)|Light sensor ![image](https://user-images.githubusercontent.com/105208992/169766303-08546df6-cd5b-465e-9b37-91a77611b3a5.png)|10|Coin storage|Sorted coin stack collection ![image](https://user-images.githubusercontent.com/105208992/169767010-27ce90bb-f1c7-4c3d-93b4-613cc3c30d7a.png)|Coin collecting tray ![image](https://user-images.githubusercontent.com/105208992/169767116-a4a0afe6-e4fa-4f06-82c3-df300cbf4ed1.png)|Sorting and collecting tray ![image](https://user-images.githubusercontent.com/105208992/169767250-18958b1a-0f6e-4c9c-90e7-a9774c55abeb.png) |Coin sorting machine ![image](https://user-images.githubusercontent.com/105208992/169767350-f84a56d3-8cbc-4a31-8261-c876f0cd325d.png)|














