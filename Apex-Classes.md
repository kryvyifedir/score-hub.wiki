# General Classes
## [AchievementReachedEventsManager](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementReachedEventsManager.cls)
Class that hosts the logic related to firing `AchievementReached__e` events once `UserStat__c.CurrentProgress__c` reaches the value saved in `Achievement__c.Goal__c` field

## [GameForceLogger](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/GameForceLogger.cls)
Contains logic to store error messages in a GameForceLog__c sObject

# Selector Classes
## [AchievementSelector](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementSelector.cls) 
Class that hosts methods with SOQL queries related to `Achievement__c` sObject
## [UserSelector](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserSelector.cls)
SOQL Selectors for `User` sObject

# Trigger Handlers
## [AchievementIncrementTriggerHandler](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementIncrementHandler.cls)
Class that hosts the logic related to firing `AchievementIncrement__e` events once adn updates/creates `UserStat__c` record accordingly

## [UserStatTriggerHandler](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserStatTriggerHandler.cls)
Class that hosts the logic related to the execution of `UserStat__c` sObject trigger

# Test Utility Classes
## [TestDataFactory](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/TestDataFactory.cls)
Data generation methods for unit tests



