This page will show the bugs that were found during the white-box testing, what the cause was and how they were fixed.

| Input | Method | Expected Output | Actual Output |
| --- | --- | --- | :---: |
| Press W key | `CharacterController.Move()` | Move forwards | &#x2705;| 
| Press A key | `CharacterController.Move()` | Move left | &#x2705; |
| Press S key | `CharacterController.Move()` | Move backwards | &#x2705; |
| Press D key | `CharacterController.Move()` | Move right | &#x2705; |
| Move mouse | `Quaternion.Euler()` | Rotate camera | &#x2705; |
| Press Space key | `CharacterController.Move()` | Player jump | &#x274C; |
| Press Shift key | `PlayerController.speed = 4` | Player sprint | &#x2705;| 
| Press Ctrl key | `CharacterController.height = 1f` | Player crouch | &#x2705; |
| Press E key | `CharacterController.Move()` | Move backwards | &#x2705; |
| Press H key | `CharacterController.Move()` | Move right | &#x2705; |
| Move mouse | `Quaternion.Euler()` | Rotate camera | &#x2705; |
| Press Space key | `playerController.Move()` | Player jump | &#x274C; |