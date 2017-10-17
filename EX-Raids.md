The bot has the ability to support EX Raids. Members with the Manage Channels role are capable of creating a joinable EX Raid.
* If you wish to keep all of the EX raids in a particular Discord channel use the `set_exclusive_raid_channel` command in the channel that you wish to guarantee all EX raids to be sent to.
  * All EX raids will also be filtered to active raid zones.
* To create an EX Raid for users to join, users with the appropriate permissions use the `create_exclusive_raid` command.
  * Format: `create_exclusive_raid gym_name latitude longitude expiration`
    * `expiration` must be of the format "mm/dd/yy 24H"