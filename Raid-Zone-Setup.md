# Raid Zones
This bot supports the concept of a Raid Zone which is an area where raid messages will be sent to based on filter criteria. Zones are currently represented as circles where users provide a latitude and longitude for the center and can then adjust the radius of the circle.

## Setup
Here are the commands used to create and updated raid zones.
* `!setup latitude longitude` Creates or moves a raid zone for the coordinates provided.
* `!rename name` Changes the name of the raid zone.
* `!radius xxx.x` Changes the radius of the zone. Measured in kilometers. **Default:** 5km
* `!zone on/off` Toggles if this zone is active and thus if it will receive raid notifications. **Default:** on
* `!level <space-separated-integers>` Allows a user specify which raid levels will be sent to the zone. Provide 0 to clear the current configuration. **Default:** all levels
* `!filter <space-separated-pokemon-numbers>` Allows a user to specify if particular raid bosses will be filtered into the zone. Generally used when only a subset of a raid level will be sent to the zone. Provide 0 to clear the current configuration. **Default:** all pokemon
* `!eggs on/off` Toggles if raid eggs will be sent to this zone. **Default:** on
* `!monlevels on/off` Toggles if raid levels will be used when filtering 'hatched' raids. Generally used when a zone should only include pokemon numbers configured.

## Details
### Egg Interation
When the raid is in an egg state the only filter criteria that can be used is the raid level of the egg.

### Pokemon Interaction
When the raid leave the egg state and the pokemon is revealed then both the raid level and the pokemon number filtering can be used.