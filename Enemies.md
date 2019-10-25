# Enemy Design
Enemies in Terra Tales share many common functionality. All enemy prefabs implement ICharacter interface. Furthermore, enemies are all implemented as spawnable objects.

## Cloud (City Level) Enemy
<img src="https://media.giphy.com/media/h46Z043nKhjC1YB80Z/giphy.gif" width="400"/>
The first enemy encountered in Terra Tales is the cloud enemy. This enemy causes player damage upon collision, and also periodically rains acid (which also damages the player). Both damage the player for one heart.

Movement for the cloud enemy consists of left and right movement. Direction is changed when the cloud enemy hits a boundary, which is defined by a invisible tilemap.
 
## Fire Level Enemy



## Ocean Level Enemy
