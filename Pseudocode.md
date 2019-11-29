this page will be removed soon i have moved everything from here to the prototypes page

# PSEUDOCODE

//game just started

If the game is opened {PlaySplashScreen()}

//splashscreen is playing

If splashscreen is completed{DisplayMainmenu(()}

//mainmenu

If play game button is selected {StartTheGame()}

//Player is in the game world

Loop

{

If player moves {MoveThePlayer()}

If player walks up to the highlighted space{StartTheMission()}    //Character has to escape from fire outbreak

If player presses e next to an object or person of interest{inspectobjectofinterest() and addpoints()}

If player escapes before the time limit {PlayerhasCompletedTheLevel() and next level}


If player does not escape before the time limit {PlayerIsDead() , Retry(Yes or No)}


If(yes is true){StartTheGame()}

If(No is true){DisplayMainMenu()}

}
