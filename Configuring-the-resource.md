# How to configure Vehicle Attachment
***
## config.json

##### `EnableLine`
Setting this to `true` will enable the green line that is drawn between the player and the vehicle they are interacting with.

***

##### `EnableChatMessage`
Setting this to `true` will post the attachment instructions to chat for the person currently moving a vehicle.

***

##### `AttachmentBlacklist`
If `BlacklistToWhitelist` and `WhitelistForTowedVehicles` are `true`, then only vehicle models in this list will be able to be used as tow vehicles and vehicles to be towed. If `BlacklistToWhitelist` is `true`, and `WhitelistForTowedVehicles` is `false`, then only vehicles in this list will be able to be used as tow vehicles, and any vehicles will be able to be towed.

***

##### `BlacklistToWhitelist` & `WhitelistForTowedVehicles`
See `AttachmentBlacklist`.

***

##### `MaxDistanceFromTowVehicle`
The max distance from the tow vehicle other vehicles can be attached, and moved to while in the attachment stage.

***

##### `ChangeAmount`
Increase to move vehicles further in the attachment stage, decrease to move vehicles less in the attachment stage.

***

##### `FasterAmount`
The additional amount on top of the `ChangeAmount` to move when Shift is held.

***

##### `SlowAmount`
The amount to take away from the `ChangeAmount` when moving and Control (CTRL) is held.

***

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Vehicle-Attachment/wiki), [create a new issue](https://github.com/inferno-collection/Vehicle-Attachment/issues/new/choose), and/or [contact us on Discord](https://discord.gg/5GZ3Jzt).