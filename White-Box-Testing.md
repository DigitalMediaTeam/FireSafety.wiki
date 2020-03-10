This page includes a table outlining the inputs, methods, expected outputs and actual outputs of the white box testing. It also includes a summary of the findings from this test.

### White-box Testing Table

| Input | Method | Expected Output | Output |
| --- | --- | --- | :---: |
| Press W key | `CharacterController.Move()` | Move forward | &#x2705;| 
| Press A key | `CharacterController.Move()` | Move left | &#x2705; |
| Press S key | `CharacterController.Move()` | Move backward | &#x2705; |
| Press D key | `CharacterController.Move()` | Move right | &#x2705; |
| Move mouse | `Quaternion.Euler()` | Rotate camera | &#x2705; |
| Press Space key | `CharacterController.Move()` | Player jump | &#x2705; |
| Press Shift key | `PlayerController.speed` | Player sprint | &#x2705;| 
| Press Ctrl key | `CharacterController.height` | Player crouch | &#x2705; |
| Press E key on pickup | `InteractWithObject()` | Pick up object | &#x2705; |
| Press H key with pickup | `HolsterFireExtinguisher()` | Holster object | &#x2705; |
| Press left click | `SprayGas()` | Use extinguisher | &#x2705; |
| Collide with fire | `ReduceHealth()` | Decrease health | &#x2705; |
| Collide with smoke | `ReduceOxygen()` | Decrease oxygen | &#x2705; |
| Collide with door | `SceneManager.LoadScene()` | Next level | &#x2705; |
| Collide with random trivia | `RandomQuestion()` | Display random question | &#x274C; |
| Collide with fixed trivia | `SetQuestion()` | Display fixed question | &#x2705; |
| Spray collides with fire | `ReduceFireHealth()` | Decrease fire | &#x274C; |
| Click correct answer | `CheckAnswer()` | Increase score | &#x2705; |
| Click incorrect answer | `CheckAnswer()` | Increase strikes | &#x2705; |
| Strikes is 3 | `LosePanel()` | Display end screen | &#x2705; |
| Oxygen reaches 0 | `ReduceHealth()` | Decrease health | &#x2705; |
| Health reaches 0 | `LosePanel()` | Display end screen | &#x274C; |
| Timer reaches 0 | `LosePanel()` | Display end screen | &#x2705; |

### Summary

From the white box testing it was found that most of the systems in the game worked as expected, however 3 bugs were discovered during the process. The first bug was that the questions displayed when colliding with a random trivia object could be the same twice in a row. This bug was fixed by assigning all of the possible questions into a separate list and removing them once they were chosen. The list was refreshed once it was empty, meaning that the same question could not be randomly selected more than once until all of the questions had been used. The second bug was that the fire extinguisher spray would instantly destroy the fire rather than gradually decreasing it. To fix this bug, a health slider was added to each fire object which would decrease over time whilst colliding with the spray. The final bug was that when the player's health reached 0, the end screen was not displayed. This was because the wrong function was being called when the player's health reached 0, which was fixed by calling the proper function.