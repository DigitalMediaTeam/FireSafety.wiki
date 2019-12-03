This page will present and evaluate the low-fidelity and high-fidelity prototypes that have been created for the fire safety game project.

## Unity Prototype
### Created By Joseph
The Unity prototype is a high-fidelity prototype in the form of a playable game. It aims to include a lot of the basic functionality of the game, without the final visuals. The player is able to move around in a first person view, including walking, running, jumping, crouching and looking around. However, the speed of these movements is not final and has not been tested for realism. The player also has a health bar which will deplete when the player stands in "fire" areas, although there are no visuals for fire in the prototype. In addition to this, there is an oxygen bar which will decrease if the player stands close to smoke. By crouching in low oxygen zones, the player can gain slightly more oxygen as the smoke "rises". If the player's oxygen is too low, a warning will appear and their health will start to decrease rapidly. If the player runs out of health, the level is failed and the game will be restarted.

Another feature of the Unity prototype is the questions system. When the player stands in a question trigger zone, they will be prompted with a question and several options on their screen. During this state, the main game will be paused meaning that the player cannot move and they will not lose any health. If the player selects the correct option, they will be able to continue. However, if they select an incorrect option, they will lose health. This system is incomplete in the prototype as in the full game there will be a timer during the question mode, as well as a strike system where the player will lose if they answer 3 questions wrong in total. As well as this, none of the UI in the prototype is final as it is purely to demonstrate the functionality of the system. Some features missing from the prototype are the interactive objects such as fire extinguishers, alarms, and torches, because these are unique to each level and do not form the most basic mechanics of the game.

![Unity Prototype Image](https://i.imgur.com/7zSKKtV.png)
Fig. 1. Screenshot from the Unity prototype demonstrating the question system as well as the health and oxygen bars


## Flow Chart
### Designed by Joseph
The flow chart is a low-fidelity prototype which shows the entire process that the player will go through when playing the game. It also demonstrates the decisions that will be presented to the player and the results of each choice that the player makes. This prototype is effective in planning the game as a system and how the player will progress through it. This is useful because it simplifies the game into a step by step process, giving an overview of the entire structure of each section. However, this prototype does not help to visualise the game, or to go into much detail as to what each section will contain.

![Flow Chart Image](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Flow_Chart.png)
Fig. 2. Flow chart showing the process of the gameplay


## Pseudo Code
### By Gabriel

`//game just started`

`If the game is opened {PlaySplashScreen()}`

`//splashscreen is playing`

`If splashscreen is completed{DisplayMainmenu(()}`

`//mainmenu`

`If play game button is selected {StartTheGame()}`

`//Player is in the game world`

`Loop`

`{`

`If player moves {MoveThePlayer()}`

`If player walks up to the highlighted space{StartTheMission()} //Character has to escape from fire outbreak`

`If player presses e next to an object or person of interest{inspectobjectofinterest() and addpoints()}`

`If player escapes before the time limit {PlayerhasCompletedTheLevel() and next level}`

`If player does not escape before the time limit {PlayerIsDead() , Retry(Yes or No)}`

`If(yes is true){StartTheGame()}`

`If(No is true){DisplayMainMenu()}`

`}`



## Storyboards
### Designed by Samuel

![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Low-fid%20Prototype.jpg)
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/img023.jpg)
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/img024.jpg)
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Storyboard%20ph.jpg)

## Isometric Sketches for certain locations in game
### Designed by Jiawei Zhen
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/IMG_20191025_115104.jpg)
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/IMG_20191025_115120.jpg)
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/IMG_20191025_115111.jpg)

Low fidelity design to show approaching danger
![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Fire%20safety%20low%20fidelity%20design.png)


## GUI Concepts & Mood Board and High Fidelity Prototype
### Designed by Neshko 


![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Mockup1.jpg) 

![](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Mockup2.jpg)

![UI Concepts](https://github.com/DigitalMediaTeam/FireSafety/blob/master/Final_One.png)