
## Structure

### Game global arrays
`let objects = [];` - Every entity like Bullet, Granate, Block, Flag ...

`let players = [];` - Stores only other players on server

### Game global objects

`let player;` - Instance of MyPlayer class, its your player

`let chat;` - Instance of Chat class

`let chunkSystem;` - Instance of ChunkSystem class

`let volumeMusic;` - Music volume (0 - 1.0)

`Howler.volume();` - Returns master volume, or ' Howler.volume(volume); ' sets the volume

`let SERVER_URL = 'localhost:3031/client';` - Stores server ' IP : PORT / namespace '
