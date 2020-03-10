This page will show the bugs that were found during the white-box testing, what the cause was and how they were fixed.

| Input | Method | Expected Output | Actual Output |
| --- | --- | --- | --- |
| Press W key | `playerController.Move()` | Move forwards | Move forwards | 
| Press A key | `playerController.Move()` | Move left | Move left |
| Press S key | `playerController.Move()` | Move backwards | Move backwards |
| Press D key | `playerController.Move()` | Move right | Move right |
| Move mouse | `transform.localRotation = Quaternion.Euler` | Rotate camera | Rotate camera |
| Press Space key | `playerController.Move()` | Player jump | Player jump |