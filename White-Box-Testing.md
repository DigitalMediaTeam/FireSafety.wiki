This page will show the bugs that were found during the white-box testing, what the cause was and how they were fixed.

| Input | Method | Expected&nbsp;      Output | Real&nbsp;     Output |
| --- | --- | --- | :---: |
| Press W key | `CharacterController.Move()` | Move forward | &#x2705;| 
| Press A key | `CharacterController.Move()` | Move left | &#x2705; |
| Press S key | `CharacterController.Move()` | Move backward | &#x2705; |
| Press D key | `CharacterController.Move()` | Move right | &#x2705; |
| Move mouse | `Quaternion.Euler()` | Rotate camera | &#x2705; |
| Press Space key | `CharacterController.Move()` | Player jump | &#x274C; |
| Press Shift key | `PlayerController.speed` | Player sprint | &#x2705;| 
| Press Ctrl key | `CharacterController.height` | Player crouch | &#x2705; |
| Press E key | `InteractWithObject()` | Pick up object | &#x2705; |
| Press H key | `HolsterFireExtinguisher()` | Holster object | &#x2705; |
| Press left click | `SprayGas()` | Use extinguisher | &#x2705; |
| Collide with fire | `ReduceHealth()` | Decrease health | &#x2705; |
| Collide with smoke | `ReduceOxygen()` | Decrease oxygen | &#x2705; |
| Collide with door | `SceneManager.LoadScene()` | Next level | &#x2705; |
| Collide with random trivia | `RandomQuestion()` | Random question | &#x2705; |
| Collide with fixed trivia | `SetQuestion()` | Display question | &#x2705; |
| Spray collides with fire | `ReduceFireHealth()` | Decrease fire | &#x2705; |
| Click correct answer | `playerController.Move()` | Player jump | &#x2705; |
| Click incorrect answer | `playerController.Move()` | Player jump | &#x2705; |
| Strikes is 3 | `playerController.Move()` | Player jump | &#x2705; |
| Oxygen reaches 0 | `playerController.Move()` | Player jump | &#x2705; |
| Health reaches 0 | `playerController.Move()` | Player jump | &#x2705; |
| Timer reaches 0 | `playerController.Move()` | Player jump | &#x2705; |