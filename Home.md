# Documentation

## Classes
### Profile
* Data: table
* Signals: table
  - *Really just signals for the profile, they don't have to be used, but use is recommended.
  - ``` .Loaded() [NOT SET, USE REQUIRES SET] ```
      - Example: ```Profile.Loaded = function() end ```
  - ``` .Corruption() [NOT SET, USE REQUIRES SET] ```
      - Example: ```Profile.Corruption = function() end ```
  - ``` .ListenToRelease() [NOT SET, USE REQUIRES SET] ```
      - Example: ```Profile.ListenToRelease:Once(function() end) ```
* Metadata: Metadata
  - *Documentation under classes.
* :Release() [USE IS RECOMMENDED]
  - Saves the data, using this to have players save is CRUCIAL.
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
* MergeOld: boolean [OPTIONAL]
  - By default this is false, if you want to merge with an old datastore, set this to true when initializing.



## Methods
### Initialize
``` ProfileService:Initialize(Settings: Settings) [MUST USE] ``` <-- Please read the documentation for settings, 

Example: ``` ProfileService:Initialize({StoreName = "ExampleStore", Version = 0, Template = {TestNest = {}, TestCurrency = 100}) ```
### New
``` ProfileService:New(Player: Player) -> Profile: *Profile* ```

Example: ``` local Profile = ProfileService:New(Player) ```
### LoadData
``` ProfileService.LoadData(Player: Player) -> Data: {} ```

Example: ``` local Data = ProfileService.LoadData(Player) ```
### ReturnProfile
``` ProfileService.ReturnProfile(Player: Player, WaitTime: float/int [OPTIONAL]) -> Data: {} ```

Example: ``` local Profile = ProfileService.ReturnProfile(Player) ```
Example: ``` local Profile = ProfileService.ReturnProfile(Player, 3) ``` 
  - WaitTime is a timeout field, if the time taken to return the profile exceeds this field, it will return as nil.