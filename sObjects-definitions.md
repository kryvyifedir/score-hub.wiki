# Achievement__c _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/Achievement__c)_
`Achievement__c` sObject stores the list of available achievements.
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| UITitle__c  | Text (255)  | Achievement name shown to user in the UI. Supports plain text and label references |
| UIDescription__c  | Text (255)  | Achievement description shown to user in the UI. Supports plain text and label references |
| Description__c  | Text (32768)  | Achievement description for admin purposes |
| Enabled__c  | Checkbox  | Disables the achievement. "False" by default |
| Goal__c  | Decimal (18:0)  | Numeric goal that user has to achieve for achievement to be considered "reached" for that user  |
| Score__c  | Decimal (18:0) | Number of points granted to user after achievement is "reached". Used for leaderboards |

# UserStat__c _[source](https://github.com/kryvyifedir/game-force/tree/main/force-app/main/default/objects/UserStat__c)_
`UserStat__c` sObject is used to track progress towards reaching an achievement for each user
| Field  | Type | Purpose |
| ------------- | ------------- | ------------- |
| Key__c  | Formula (TEXT) | Unique combination of UserId and AchievementId |
| UserId__c  | Lookup | Reference to a User |
| Achievement__c  | MasterDetail | Reference to an Achievement |
| CurrentProgress__c  | Decimal (18:0) | Numeric value representing the progress for a specific user towards an Achievement. Once value is equal or greater then value of Achievement__c.Goal__c - Achievement is considered to be "reached"|
| Reached__c  | Checkbox | Marked as true, once Achievement is "reached"|