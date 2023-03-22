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
* Metadata: table
* :Release() [USE IS RECOMMENDED]
  - Saves the data, using this to have players save is CRUCIAL.
  - Example: ``` Profile:Release() ```


## Methods
### Initialize
``` ProfileService:Initialize(Settings: {}) [MUST USE] ```
### New
``` ProfileService:New(Player: Player) -> Profile: *Profile* ```
### LoadData
``` ProfileService.LoadData(Player: Player) -> Data: {} ```

