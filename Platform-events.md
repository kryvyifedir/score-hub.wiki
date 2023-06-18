# [UserMeasurementIncrement__c](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/UserMeasurementIncrement__c)
Platform event used to signal that UserMeasurement__c record has to be changed as a result of user making changes in the system
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UserId__c  | Id | Id of a user |
| AchievementId__c  | Id | Id of an Achievement |
| Increment__c  | Number (16:2) | Value that is going to be added to a Value__c field in UserMeasurement__c sObject |

# [AchievementReached__e](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/AchievementReached__e)
Event that is fired once user has reached an Achievement. 
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UserId__c  | Id | Id of a user |
| Achievement__c  | Id | Id of an Achievement |