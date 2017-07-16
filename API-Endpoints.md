Homework Tasks

1. `PATCH /education/course/{course_id}/lesson/{lesson_id}/homework_task/{task_id}`

*  allows you to edit the contents of a Homework
*  Warning: Attaching `is_under_construction` in the data ignores other fields and tries to set that one only. This is because we want there to be a separate, unique one-off request for locking a Task (and other resources)    
