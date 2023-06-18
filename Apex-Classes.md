# General Classes
## [AchievementReachedEventsManager](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementReachedEventsManager.cls)
Class that hosts the logic related to firing `AchievementReached__e` events once `UserMeasurement__c.Value__c` reaches the value saved in `Achievement__c.Goal__c` field

## [Logger](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/Logger.cls)
Contains logic to store error messages in a Log__c sObject

# Selector Classes
## [AchievementSelector](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementSelector.cls) 
Class that hosts methods with SOQL queries related to `Achievement__c` sObject

## [MeasurementSelector](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/MeasurementSelector.cls) 
Class that hosts methods with SOQL queries related to `Measurement__c` sObject

## [UserMeasurementSelector](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserMeasurementSelector.cls) 
Class that hosts methods with SOQL queries related to `UserMeasurement__c` sObject

## [UserSelector](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserSelector.cls)
SOQL Selectors for `User` sObject

# Trigger Handlers
## [AchievementReachedTriggerHandler](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/AchievementReachedTriggerHandler.cls)
Class that hosts logic related to `AchievementReached__e ` events. Creates `ReachedAchievement__c` records. 

## [UserMeasurementTriggerHandler](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserMeasurementTriggerHandler.cls)
Class that hosts logic that is fired whenever `UserMeasurement__c.Value__c` changes during an update or insert

## [UserMeasurementIncrementTriggerHandler](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/UserMeasurementIncrementTriggerHandler.cls)
Class that hosts the logic related to firing `UserMeasurementIncrement__e` events. Increases `UserMeasurement__c.Value__c` value or creates new `UserMeasurement__c` if it doesn't exist

# Test Utility Classes
## [TestDataFactory](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/classes/TestDataFactory.cls)
Data generation methods for unit tests



