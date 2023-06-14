# AchievementIncrement__e _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/AchievementIncrement__e)_
Event that has to be used to increment the progress for a specific user towards a specific achievement
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UserId__c  | Id | Id of a user |
| Achievement__c  | Id | Id of an Achievement |
| Achievement__c  | Number (18:0) | Value that is going to be added to a CurrentProgress__c field in UserStat__c sObject |

# AchievementReached__e _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/AchievementReached__e)_
Event that is fired once user has reached an Achievement. 
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UserId__c  | Id | Id of a user |
| Achievement__c  | Id | Id of an Achievement |