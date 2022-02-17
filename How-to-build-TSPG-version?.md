## Grabbing git link and changing branch to TSPG
* `git clone https://github.com/doomjoshuaboy/Q-Zandronum.git`
* `cd ./Q-Zandronum`
* `git checkout TSPG`

## Creating a server folder/directory
* `mkdir ./buildserver && cd ./buildserver`

## Building Up
When it Comes to building there's a addiction to the cmake called `TSPG_BLACKLIST` this prevents anyone in servers and clients from putting unsafe rcon and servers commands into their servers.
* `cmake .. -DCMAKE_BUILD_TYPE=Release -DSERVERONLY=ON -DRELEASE_WITH_DEBUG_FILE=ON -DTSPG_BLACKLIST=1 && make -j4` 

A/N: if you have more than 4 core it will go really fast to compile depending on your computer.

## Running the program:
* `./q-zandronum-server`

There you have it a working TSPG server.
 
![EtnTaABnRU](https://user-images.githubusercontent.com/22404668/154428916-fdb9b310-6c05-4d82-a8cd-593f226a3369.png)

