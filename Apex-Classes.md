# General Classes
## AchievementReachedEventsManager _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementReachedEventsManager.cls)_
Class that hosts the logic related to firing `AchievementReached__e` events once `UserStat__c.CurrentProgress__c` reaches the value saved in `Achievement__c.Goal__c` field

# Selector Classes
## AchievementSelector _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementSelector.cls)_ 
Class that hosts methods with SOQL queries related to `Achievement__c` sObject
## UserSelector _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserSelector.cls)_
SOQL Selectors for `User` sObject

# Trigger Handlers
## AchievementIncrementTriggerHandler _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementIncrementHandler.cls)_
Class that hosts the logic related to firing `AchievementIncrement__e` events once adn updates/creates `UserStat__c` record accordingly

## UserStatTriggerHandler _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserStatTriggerHandler.cls)_
Class that hosts the logic related to the execution of `UserStat__c` sObject trigger

# Test Utility Classes
## TestDataFactory _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/TestDataFactory.cls)_
Data generation methods for unit tests



