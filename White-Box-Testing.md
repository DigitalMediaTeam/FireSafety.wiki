This page will show the bugs that were found during the white-box testing, what the cause was and how they were fixed.

| Input | Method | Expected Output | Actual Output |
| --- | --- | --- | --- |
| Press W key | `CharacterController.Move()` | Move forwards | Move forwards | 
| Press A key | `CharacterController.Move()` | Move left | Move left |
| Press S key | `CharacterController.Move()` | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `#c5f015` | Move backwards |
| Press D key | `CharacterController.Move()` | Move right | Move right |
| Move mouse | `Quaternion.Euler()` | Rotate camera | Rotate camera |
| Press Space key | `playerController.Move()` | Player jump | Player jump |