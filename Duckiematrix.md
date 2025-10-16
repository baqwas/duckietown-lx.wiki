* [Installation](#Installation) 
* [Run](#Run) 
* [Remote Engine](#Remote-Engine) 
* [Custom Map](#Custom-Map])

## Installation 

```
dts matrix install
```

## Run 

```
dts matrix run --standalone --embedded --map sandbox
```

The maps are: 
* sandbox 
* demo 
* empty 
* intersections 
* loop 

The flags are: 
* **`--standalone`** to run the engine locally
* **`--embedded`** to choose a default map listed above 


## Remote Engine 
Specify the hostname or IP address using the **`engine`** flag. A map is unnecessary because the session will use the map in the remote engine:

`dts matrix run --engine ENGINE_HOSTNAME` 

### Connecting Duckiebot to a Remote Engine 

`dts matrix attach [--engine ENGINE_HOSTNAME] DUCKIEBOT_NAME ENTITY_NAME` 
where the engine parameter can be omitted if the solution will run locally. The default name for a Duckiebot is _map\_0/vehicle\_0_.

## Custom Map 
To be documented later... 

<[home](https://github.com/baqwas/duckietown-lx/wiki)> <[prev](https://github.com/baqwas/duckietown-lx/wiki)>