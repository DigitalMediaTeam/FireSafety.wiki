This page will show the bugs that were found during the white-box testing, what the cause was and how they were fixed.

| Input | Method | Expected Output | Actual Output |
| --- | --- | --- | --- |
| Press W key | `CharacterController.Move()` | Move forwards | &#x2705; Move forwards | 
| Press A key | `CharacterController.Move()` | Move left | &#x2705; Move left |
| Press S key | `CharacterController.Move()` | Move backwards | &#x2705; Move backwards |
| Press D key | `CharacterController.Move()` | Move right | &#x2705; Move right |
| Move mouse | `Quaternion.Euler()` | Rotate camera | &#x2705; Rotate camera |
| Press Space key | `playerController.Move()` | Player jump | &#x274C; Player jump |