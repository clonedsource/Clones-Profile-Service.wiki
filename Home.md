# Documentation

## Classes
### Profile
* Data: table
* Signals: table
  - *Really just signals for the profile, they don't have to be used.
  - ``` .Loaded(Data: table) ``` [NOT SET, USE REQUIRES SET]
      - Example: ```Profile.Loaded:Once(function() end)```
  - ``` .Corruption() ``` [NOT SET, USE REQUIRES SET]
      - Example: ```Profile.Corruption:Once(function() end) ```
  - ``` .ListenToRelease() ``` [NOT SET, USE REQUIRES SET] 
      - Example: ```Profile.ListenToRelease:Once(function() end) ```
  - ``` .ListenToPurge() ``` [NOT SET, USE REQUIRES SET] 
      - Example: ```Profile.ListenToPurge:Once(function() end) ```
  - ``` .ListenToDebug(Message: string, Priority: string [safe/warn/err]) ``` [NOT SET, USE REQUIRES SET]
      - Example: ```Profile.ListenToDebug:Connect(function() end) ```

* Metadata: Metadata
  - *Documentation under classes.
* :Release() [USE IS RECOMMENDED]
  - Saves the data, using this to have players save is CRUCIAL.
  - Method fires a signal upon being called, this signal is known as ``` .ListenToRelease() ''', look at documentation under 'Profile' class.
  - Example: ``` Profile:Release() ```
### Metadata
* SessionCount: int
  - Increments by one everytime the player joins.
* LastLoaded: float
  - Was the last time the player loaded data.
* LastUnloaded: float
  - Was the last time the player unloaded data.
* LastServer: int
  - Last Server the player was in, uses JobId.
* LastPlaceId: int
  - Last Place the player was in under this experience, uses PlaceId.
* LastStoreName: string
  - Last StoreName the player loaded under.
* LastVersion: int/float
  - Last Version the player loaded under.
* Purged: boolean
  - Boolean telling if the players data has been purged.
### Settings [PLEASE READ]
* Template: table [MUST USE]
  - This is what the reconciler uses to fix data.
  - Example: ```{Cars = {"Prius"}; Money = 100;} ```
* StoreName: string [MUST USE]
  - This is the base Key that is used for making the main datastore.
* Version: int/float [MUST USE]
  - This is the base Suffix to the StoreName used for Versioning.
* DebugMode: boolean [OPTIONAL]
  - By default this is based off of if the current client is in the studio instance of this place or robloxplayer instance, this can be changed, but it's optional.
* MergeOld: boolean/string [OPTIONAL]
  - By default this is false, if you want to merge with an old datastore, set this to true when initializing, and if you want it to merge with a specific datastore, set MergeOld to the old datastores storename.



## Methods
### Initialize
``` ProfileService:Initialize(Settings: Settings) [MUST USE] ``` <-- Please read the documentation for settings, 

Example: ``` ProfileService:Initialize({StoreName = "ExampleStore", Version = 0, Template = {TestNest = {}, TestCurrency = 100}}) ```
### New
``` ProfileService:New(Player: Player) -> Profile: *Profile* ```

Example: ``` local Profile = ProfileService:New(Player) ```
### LoadData
``` ProfileService.LoadData(Player: Player/string [Username]/number [UserId]) -> Data: table ```
  - Method allows for the Purging of offline players through Username or UserId.
  - Method can fire __multiple__ signals. Look at documentation under 'Profile' class.
     - Successfully Loaded -> ``` .Loaded(Data: table) ```
     - Corruption Detected -> ``` .Corruption() ```

Example: ``` local Data = ProfileService.LoadData(Player) ```
### ReturnProfile
``` ProfileService.ReturnProfile(Player: Player, WaitTime: float/int [OPTIONAL]) -> Data: {} ```

  - WaitTime is a timeout field, if the time taken to return the profile exceeds this field, it will return as nil.

Example: ``` local Profile = ProfileService.ReturnProfile(Player) ```
Example: ``` local Profile = ProfileService.ReturnProfile(Player, 3) ``` 

### Purge
``` ProfileService:Purge(Player: Player/string [Username]/number [UserId]) -> success: boolean ```
  - Method allows for the Purging of offline players through Username or UserId.
  - Method fires a signal within the profile of the player if it exists, this signal is known as ``` .ListenToPurge() ```, look at documentation under 'Profile' class.

Example: ``` local success = ProfileService:Purge(Player) ```
