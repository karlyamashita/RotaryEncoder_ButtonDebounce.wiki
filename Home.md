# Welcome to the RotaryEncoder_ButtonDebounce wiki!



## Description
This project will show you how to set up a timer for **Encoder Mode**. It will also show you how to debounce a switch using a software method. When the encoder is turned, it'll send the value out to a connected serial terminal like Docklight. 


## Hardware
* ST [NUCLEO-L432KC](https://amzn.to/3QfPB3k) Development board
* Waveshare [Rotation Sensor](https://www.waveshare.com/rotation-sensor.htm)
## Software
* ST [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) Development Software
* [Docklight](https://docklight.de/) Serial Terminal Software
## Wiring
* P1-5 to CN3-1
* P1-4 to CN3-2
* P1-3 to CN3-12
* P1-2 to CN4-2
* P1-1 to CN4-14
![Nucleo-RotaryEncoder](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/fd683969-7925-4796-9029-2cb0e154be8c)
## Start a new project
Select **File>New>STM32 Project**

1. Select **Board Selector** tab
2. Type **L432** in text box
3. Select **NUCLEO-L432KC** row
4. Click the **Next** Button

![image](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/73b59942-df07-40a9-bd47-dc774ccefd73)

1. Type Project name in text box
2. Click **Finish**

![projectname](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/7c402e3b-7f2a-403c-8d23-62c1a358c2d9)

Click **Yes**

![ClickYest](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/2065d1d2-a427-4275-89d8-307b0d5ba891)

Select **TIM1**

![selectTim1](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/5a06f46c-4600-4789-8484-5c46971a982f)

1. Select **Encoder Mode** from dropdown box
2. Update parameters as shown

![timConfig](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/d9e0ba30-a877-48a0-8e82-82a12572d70a)

1. Select **NVIC settings** tab
2. Select the two check boxes

![nvic](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/6dfb65af-c5bc-4d40-8c4e-d8a9f739f593)

1. Select **USART2**

![selectUart2](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/c4db203e-eb52-4dd0-9799-ef23a5736bf5)

1. Under **DMA settings** tab, Click **Add** button
2. Select **USART2_RX** in dropdown box. Repeat to add **USART2_TX**

![uart2config](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/521fa95f-99bb-4cfe-bdd7-0ec6f9793077)

1. Under **NVIC settings** tab, select **USART2 global interrupt** checkbox

![uartnvic](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/a5ae8b46-ff6c-4ea7-84c9-a677173953f7)

1. Click Save All icon (Shift + Ctrl + S)

![saveall](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/679048fd-8b98-4efa-9d4d-a66f4bc41c89)

1. A popup window will ask **Do You want to generate Code**. Click **Yes**

![generatecode](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/c995ed7b-fb9f-4749-a857-96d633eebf61)

### Download or clone project from github.
1. Copy these files to your **new** project that you've just created. You can drag and drop from file explorer each file into the respective folder in the tree structure.

![project_tree](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/fabed387-a483-42f6-82f0-6e8de101d457)

### Open **main.c**
1.  Type in these two lines before and within the main while loop

![mainwhileloop](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/e6587652-83cf-479e-b880-f8ba8d27fc24)

### Open **main.h**
1. Type in these lines within user code. Some C libraries are not used but this is what I add to all my projects no matter what C libraries I need or not.

![includes](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/2a1cf3eb-b173-4880-9f45-42bf33cfed05)

### Open **stm32L4xx_it.c** file by double clicking the file in the project tree
![system_it](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/6d801d75-4b58-4b0a-b5ad-727acfe8ba5b)
Add

1. Add this extern

![addextern](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/fef1c1ba-c138-448d-b4e4-22770e3a5ecf)

1. Add this function call

![addcallback](https://github.com/karlyamashita/RotaryEncoder_ButtonDebounce/assets/344712/da6e596a-47fa-49ac-a6d2-241d398f4c2d)

### Compile Project
1. At this time you should be able to build the project without any errors. 

### PollingRoutine.c

# Documentation still under construction......
