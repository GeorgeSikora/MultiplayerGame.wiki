# Engine Wiki

<img src="https://seeklogo.com/images/O/open-source-logo-55C3B4FF7B-seeklogo.com.png" width="8%">
<img src="https://upload.wikimedia.org/wikipedia/commons/9/99/Unofficial_JavaScript_logo_2.svg" width="7%">
<img src="https://seeklogo.com/images/N/nodejs-logo-FBE122E377-seeklogo.com.png" width="6%">
<img src="https://cdn.pixabay.com/photo/2017/08/05/11/16/logo-2582748_960_720.png" width="7%">

Everything important from code you can search here, you can use CTRL+F to find some variables, names, functions.
This project is open-source,uses

## Game structure

### Arrays
`let objects = [];` - Every entity like Bullet, Granate, Block, Flag ...

`let players = [];` - Stores only other players on server

### Objects

`let player;` - Instance of MyPlayer class, its your player

`let chat;` - Instance of Chat class

`let chunkSystem;` - Instance of ChunkSystem class

`let volumeMusic;` - Music volume (0 - 1.0)

`Howler.volume();` - Returns master volume, or ' Howler.volume(volume); ' sets the volume

`let SERVER_URL = 'localhost:3031/client';` - Stores server ' IP : PORT / namespace '

## Server structure
