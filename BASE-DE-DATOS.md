
![BBDD_BROWSERGAME_AIA](https://user-images.githubusercontent.com/95907514/236235739-2bc4e512-ab43-4327-aabf-b75c0da45da1.jpg)````

## User
The User model is a subclass of Django's AbstractUser model. It extends the AbstractUser model by adding additional fields relevant to the game.

* **level**: An IntegerField that represents the level of the user. Default value is 1.
* **current_life**: An IntegerField that represents the current life of the user. Default value is 10.
* **current_mana**: An IntegerField that represents the current mana of the user. Default value is 10.
* **experience**: An IntegerField that represents the experience points of the user. Default value is 0.
* **groups**: A ManyToManyField that represents the groups that the user belongs to. The groups are instances of Django's auth.Group model. Blank is True.
* **user_permissions**: A ManyToManyField that represents the specific permissions of the user. The permissions are instances of Django's auth.Permission model. Blank is True.

## GlobalOption
The GlobalOption model is used to store global options for the game.

* **start_date**: A DateTimeField that represents the start date of the game.
* **end_date**: A DateTimeField that represents the end date of the game.
* **last_updated_cron**: A DateTimeField that represents the last time the game was updated by a cron job.

## Action
The Action model is used to store the available actions that a user can take.

* **categories**: A CharField with choices that represents the category of the action. The choices are A for aggressive, D for defensive, and N for neutral.
* **name**: A CharField that represents the name of the action. Max length is 50.
* **category**: A CharField that represents the category of the action. Max length is 1. Choices are defined in categories.
* **cost**: An IntegerField that represents the cost of the action.
* **successPercentage**: An IntegerField that represents the percentage chance of the action succeeding.
* **points**: An IntegerField that represents the points earned by the user when the action is successful.

## Event
The Event model is used to store the events that occur during the game.

* **action**: A foreign key to the Action model. On delete, the corresponding Event instance will be deleted.
* **user**: A foreign key to the User model. On delete, the corresponding Event instance will be deleted.
* **timestamp**: A DateTimeField that represents the time when the event occurred. Auto_now_add is True.
* **success**: A BooleanField that represents whether the event was successful or not. Default is True.

## Log
The Log model is used to store log messages for the game.

* **user**: A foreign key to the User model. On delete, the corresponding Log instance will be deleted.
* **typeOfLog**: A CharField with choices that represents the type of the log message. The choices are I for info, W for warning, E for error, and F for fatal.
* **typeLog**: A CharField that represents the type of the log message. Max length is 1. Choices are defined in typeOfLog.
* **message**: A CharField that represents the log message. Max length is 100.
* **created_at**: A DateTimeField that represents the time when the log message was created. Auto_now_add