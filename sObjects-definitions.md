# [Achievement__c](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/Achievement__c)
`Achievement__c` sObject stores the list of available achievements.
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UITitle__c  | Text (255)  | Achievement name shown to user in the UI. Supports plain text and label references |
| UIDescription__c  | Text (255)  | Achievement description shown to user in the UI. Supports plain text and label references |
| Description__c  | Text (32768)  | Achievement description for admin purposes |
| Enabled__c  | Checkbox  | Disables the achievement. "False" by default |
| Goal__c  | Decimal (18:0)  | Numeric goal that user has to achieve for achievement to be considered "reached" for that user  |
| Score__c  | Decimal (18:0) | Number of points granted to user after achievement is "reached". Used for leaderboards |
| Measurement__c  | Master-Detail | `Measurement__c` used to define if `Goal___c` was reached by the user |

# [Log__c](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/GameForceLog__c)
`Log__c` sObject is used to store error logs
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| Log  | Text Long | Error Log message |

# [Measurement__c](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/Measurement__c)
`Measurement__c` defines a list of metrics that are tracked for each user. 
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UniqueIdentifier  | Text(50) | Unique name for the measurement |

# [ReachedAchievement__c](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/ReachedAchievement__c)
`ReachedAchievement__c` sObject stores a list of achievements that were already reached by users
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| Key__c  | Formula (TEXT) | Unique combination of UserId and AchievementId |
| User__c  | Lookup | Reference to a User |
| Achievement__c  | MasterDetail | Reference to an Achievement |

# [UserMeasurements__c](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/UserMeasurements__c)
`UserMeasurements__c` sObject stores per-user values of each metric defined in `Measurements__c` sObject
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| Key__c  | Formula (TEXT) | Unique combination of User__c and Measurement__c |
| User__c  | Lookup | Reference to a User |
| Measurement__c  | MasterDetail | Reference to an Measurement |
| Value__c  | MasterDetail | Reference to an Achievement |