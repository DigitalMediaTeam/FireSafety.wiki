This page will contain a full breakdown of the development plan for term 2. This information will be displayed in the form of a Gantt chart for each role, as well as a description of each task. The tasks in the Gantt chart have been prioritised so that any tasks that are dependent on others will be later in the development process. The workflow will mainly start with the designer who will plan out each task. The artists will then create the assets for the engineers to implement into the game. Whilst the engineers are waiting for assets, pseudo-code or prototypes can be used to plan out the scripts that will be used once the assets have been created. In addition to this, the designer and the artists will work together to achieve the project vision. This will ensure that everyone constantly has work to do, rather than relying on other team members' tasks to continue development. Although the schedules present a plan for the project development, this plan may need to be changed during the process to adapt to any unforeseen issues or additions.

# Engineer Tasks
![Engineer Gantt Chart](https://i.imgur.com/PcKDFsp.png)
## Engineer Task Descriptions
### Implement Player Movement
The player movement is a key requirement for the game as it will allow the player to navigate the levels. This task will be at the start of development as it does not rely on the creation of any assets by the rest of the team. The player should be able to walk, run, crouch and jump. This will be implemented using C# in Unity and tested to refine the controls of the player.

### Implement Interactive Objects
The interactive objects form most of the gameplay in the artefact. They are present throughout all levels and so it is important that they are created early in development. Some examples of interactive objects are fire extinguishers, doors, windows, fire alarms and elevators. The player will be able to interact with or pick up these objects to help them progress through the level by escaping or by putting out the fire.

### Implement Questions System
The questions system is a core feature of the game as the player will need to answer trivia questions at certain points throughout each level. This will ensure that the player has the knowledge required in a real fire situation. The development of this will require UI from the designer which is why it is not at the beginning of the development process. The player will be presented with a question and four possible answers. If they select the correct answer, they will gain score and progress through the level. If they select the incorrect answer, the question will be explained to them to ensure that they learn more about the topic of fire safety.

### Implement Health System
The health system is part of the in-game UI or HUD which will be displayed to the player throughout each level. The player will need to maintain their health throughout the level as practice for a real life fire situation. This will include staying away from fire, ducking through smoke and not touching hot objects. If the player does anything dangerous, they will lose health. If they lose all of their health they will have to restart the level and try again.

### Implement Timer System
The timer system is part of the in-game UI or HUD which will be displayed to the player throughout each level. The purpose of this system is to give the player a feeling of danger, as in a real fire they would not have an unlimited amount of time to escape. This is vital to creating a realistic representation of a fire as in this situation decisions have to be made quickly in order to escape and alert other people. This feature will be implemented with a clock that is constantly counting down. It is possible that certain actions from the player could grant them more or less time to escape or put out the fire.

### Implement First Level
This is the first level of the game in which the player will learn the mechanics and will have to escape a fire whilst following the correct safety procedures that would be required in real life.

### Implement Second Level
This is the second level of the game in which the player will have to use the mechanics that they have learnt to put out a fire. This will be more difficult for the player than the first level as this creates a further challenge for them later in the game. The player will need to follow the correct safety procedures from real life throughout the level.

### Implement Third Level
This is the third and final level of the game in which the player will be tested on what they have learnt and will have to put out a fire. This will combine all of the mechanics from the other levels to create more of a challenge for the player. The player will need to follow the correct safety procedures from real life throughout the level.

### Implement Score System
The score system will be tracking the player's choices and actions throughout the game. At the end of the game, the player will be graded based on how they followed the correct fire safety procedures. The player will also be given information about how they could have improved their score and will be given the option to retry the game. This will be implemented using an integer variable that will be modified throughout the game and will be compared to a grading system at the end.


# Artist Tasks
![Artist Gantt Chart](https://i.imgur.com/kiDN04D.png)
## Artist Task Descriptions
### Model and Texture Characters
The characters in the game will include the player, firemen and civilians. These need to be modelled early so that the engineers can create the movement for the characters in Unity. The characters will also need to be rigged and textured so that they are ready to be put into the game.

### Model and Texture Interactive Objects
The interactive objects in the game will include fire extinguishers, doors, windows, fire alarms and elevators. These will need to be modelled and textured early so that the engineers can create the functionality for them. These objects will fill out most of the level as they create the gameplay.

### Model, Texture and Light First Level
The first level will be an indoor environment which will be filled with props, some of which have been created already. This has to be relatively late in development as it relies on the designer planning out the layout of the level. The level will also need to be textured with materials, and lights will need to be added to make it playable. These models will then be imported into Unity so that the engineers can add functionality to it.

### Model, Texture and Light Second Level
The second level will be an indoor environment which will be filled with props, some of which have been created already. This has to be relatively late in development as it relies on the designer planning out the layout of the level. The level will also need to be textured with materials, and lights will need to be added to make it playable. These models will then be imported into Unity so that the engineers can add functionality to it.

### Model, Texture and Light Third Level
The third level will be an indoor environment which will be filled with props, some of which have been created already. This has to be relatively late in development as it relies on the designer planning out the layout of the level. The level will also need to be textured with materials, and lights will need to be added to make it playable. These models will then be imported into Unity so that the engineers can add functionality to it.

# Designer Tasks
![Designer Gantt Chart](https://i.imgur.com/DgjxZQJ.png)
## Designer Task Descriptions
### Design Characters
The characters in the game will include the player, firemen and civilians. These need to be designed early so that the artists can model them ready for the engineers to add the player movement. The characters in the game will not need to have complicated designs and will mostly just need to be authentic to real life. For example, research will need to be done into the typical uniform of a fire fighter, possibly across the world as well as in England.

### Design Questions UI
The questions UI will be simple to design as it involves a question and four answers appearing on the screen as an overlay. The player will need to select an answer and will then be told if it is correct or incorrect. Some questions will also include images which will need to be planned for.

### Design In-game UI
The in-game UI will include health and a timer, along with any other necessary HUD elements. This will be displayed on the player's screen at all times, so it will need to be non-intrusive as well as informative. This task will not require much time as the HUD will be kept to a minimum to replicate real life.

### Design First Level
The layout of the first level will need to be planned along with the artists so that they can begin to model the scene. The plan of the level will need to account for the different mechanics present in the game including objects and hazards. The first level will be relatively short and will involve the player escaping from a burning building as a civilian, following correct fire safety procedures. The player will also need to answer trivia questions at certain points throughout the level.

### Design Second Level
The layout of the second level will need to be planned along with the artists so that they can begin to model the scene. The plan of the level will need to account for the different mechanics present in the game including objects and hazards. The second level will be a medium difficulty and will involve the player putting out a fire as a fire fighter, following correct fire safety procedures. The player will also need to answer trivia questions at certain points throughout the level.

### Design Third Level
The layout of the third level will need to be planned along with the artists so that they can begin to model the scene. The plan of the level will need to account for the different mechanics present in the game including objects and hazards. The third level will be a hard difficulty and will act as a final challenge for the player, combining everything from the previous levels. The player will also need to answer trivia questions at certain points throughout the level.

### Design Menu
The main menu of the game will not require many options other than a play button, quit button, level select, options, and credits. This will be easier to fully implement at the end of the development as the buttons will link to the content which already exists, tying together the elements of the game.