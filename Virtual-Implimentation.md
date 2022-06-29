# 3-D Model 
![Screenshot (181)](https://user-images.githubusercontent.com/104886891/175925062-f69e25b3-b750-4778-ac93-2615e052fc67.png)
## Mask vending unit 
![WhatsApp Image 2022-06-21 at 9 41 53 PM](https://user-images.githubusercontent.com/104886891/175891593-0c8739d6-8380-45af-9504-60a0477569c1.jpeg)
## Coin storing unit 
![Screenshot (177)](https://user-images.githubusercontent.com/104886891/175893146-f0aee484-a167-4e35-9920-c4efd0747160.png)
## Display unit
 
![Screenshot (169)](https://user-images.githubusercontent.com/104886891/175890808-e7418e04-f6a2-4ccb-84b0-89b9dd3c00f8.png)
## Working mechanism
![Screenshot (178)](https://user-images.githubusercontent.com/104886891/175893586-c6d47554-726c-4dff-b4ee-e1d3dadc48e0.png)



# Circuit Diagram 
  
![Screenshot (80)](https://user-images.githubusercontent.com/105208992/176358937-86dd4acf-649a-425b-8b81-3c8c8a546793.png)
 ## Mask Vending Unit 
![Screenshot (38)](https://user-images.githubusercontent.com/105208992/175815602-81ac4047-cdb1-42ba-9f61-f0d4181d6285.png)
## Mask Dispensing and Coin Storing Unit 
![Screenshot (50)](https://user-images.githubusercontent.com/105208992/175913767-13ac4b70-6fed-481b-9e9b-5d7eb9aa00d7.png)

## Display Unit 
![Screenshot (40)](https://user-images.githubusercontent.com/105208992/175815676-a116ad4f-7305-49ac-bada-6de07348f9ca.png)

# Bill Of Materials 
![Screenshot (48)](https://user-images.githubusercontent.com/105208992/175891065-370f67d1-1c1c-4237-86f9-72b46a3b4e47.png) 

## Mechanical components

![Screenshot (172)](https://user-images.githubusercontent.com/104886891/175892505-4681a653-4ced-45ad-896b-6239a8e65a8a.png)
![Screenshot (173)](https://user-images.githubusercontent.com/104886891/175892539-ebadb3f7-f608-4620-b98f-a5c64e1410d0.png)

# Flowchart
![Screenshot (72)](https://user-images.githubusercontent.com/105208992/175924918-53860be5-e42d-4031-a4ba-3a70a2c5ae79.png)
![Screenshot (76)](https://user-images.githubusercontent.com/105208992/175923855-c60d02dd-be57-47ce-8aa6-5011963561f6.png)
![Screenshot (70)](https://user-images.githubusercontent.com/105208992/175921362-657698bf-ae52-4b3e-8f16-483c14b7310c.png)

# Motor sizing 
F=M*mu

where F : force

M : mass

T = F * D * Factor of safety

where T : torque

Mu : Co-efficient of friction = 0.5

D : perpendicular distance

  F=(0.05)(0.5)

   =0.025 kg

T(1)=(D)*(F)*(factor of safety)
 
    =0.025*5*1.5

    =0.1875 kgcm 

T(2)=(D)*(F)*(factor of safety)

    =0.025*6*1.5

    =0.225 kgcm 


We need a stepper motor providing us with the torque of 0.1875 kgcm and 0.225 kgcm . We chose 28BYJ-48 Stepper Motor.

## Adaptor sizing 

The stepper motor requires about 240 mA of current and 5V of volatge.

Total current for stepper motors = (240)(2)

IR sensor requires 20mA of current.

Total current for IR sensor = (20)(4)

LED Display requires 5mA of current.

Total current for LED display = (5)(1)

Arduino keypad requires 1mA of current.

Total current for Arduino keypad= (1)(1)


I=(240)(2)+(5)(1)+(20)(4)+(1)(1)

 = 566mA

Total current required = I * (factor of safety)

                       = (566)(1.2)

                       = 679.2mA

We require an adaptor of 5V and 1A specification.
