[nim-tiled](https://github.com/SkyVault/nim-tiled) is a useful library that imports the maps you create with the [Tiled software](https://www.mapeditor.org/) into the Nim language, parses them, and makes them available for your use. Don’t forget to star the GitHub repository to support the project.

In this article, we will explain how you can use **nim-tiled** with **kirpi**.

- First, add nim_tiled to the dependencies section of your project’s .nimble file.

![alt](https://github.com/erayzesen/kirpi-wiki-pages-media/blob/main/nim_tiled_wiki/requires_nim_tiled.png?raw=true)

- Then, in your project’s root directory, run the command ```nimble install --depsOnly``` in the terminal. This command will install the newly added dependency to your system for the project. You can now start using nim_tiled with kirpi.


- If you want a cleaner workflow in your projects, you can create a file named nim_tiled_kirpi.nim as shown below and add the procedures you need on top of it. In the example module below, we added a procedure that uses kirpi’s **spritebatch** feature to render tilemap layers with a single draw call. We also included a procedure for querying tiles based on given world coordinates.

```nim
#nim_tiled_kirpi.nim
import nim_tiled, math, kirpi


# Creating a SpriteBatch with a Tile Map Layer
## Note: This implementation supports Orthogonal maps only.
## For Isometric or Hexagonal maps, coordinate transformation math needs to be adjusted.
proc toSpriteBatch*(map: var Map, layerName: string, atlas: var Texture, 
                    beginX = 0, beginY = 0, endX = 0, endY = 0): SpriteBatch =
  ## Optional parameters: beginX, beginY, endX, endY.
  ## Highly recommended for Infinite Maps to batch only a specific area 
  ## (like the current camera view) for better performance.
  ## If endX and endY are 0, the entire layer will be batched.

  var batch = newSpriteBatch(atlas)
  let ts = map.tilesets[0] 
  let tw = ts.tilewidth.float
  let th = ts.tileheight.float

  # Check if a specific area filter is requested
  let useFilter = (endX - beginX > 0) and (endY - beginY > 0)

  for layer in map.layers:
    if layer.name == layerName and layer.kind == Tiles:
      if map.infinite:
        # Process only relevant chunks for infinite maps
        for chunk in layer.data.chunks:
          let chunkOffsetX = chunk.x.float * tw
          let chunkOffsetY = chunk.y.float * th
          let chunkEndX = chunkOffsetX + chunk.width.float * tw
          let chunkEndY = chunkOffsetY + chunk.height.float * th
          
          # Skip chunks that are completely outside the view area
          if useFilter:
            if chunkEndX < beginX.float or chunkOffsetX > endX.float or
               chunkEndY < beginY.float or chunkOffsetY > endY.float:
              continue

          for y in 0..<chunk.height.int:
            for x in 0..<chunk.width.int:
              let gid = chunk.tiles[y * chunk.width.int + x]
              if gid > 0:
                let tx = chunkOffsetX + (x.float * tw)
                let ty = chunkOffsetY + (y.float * th)
                
                # Further refine by checking individual tile boundaries
                if useFilter:
                  if tx < beginX.float or tx >= endX.float or 
                     ty < beginY.float or ty >= endY.float: continue

                let localId = gid - ts.firstgid
                let rx = (localId mod ts.columns).float * tw
                let ry = (localId div ts.columns).float * th
                
                let quad = newQuad(rx.int, ry.int, tw.int, th.int, atlas.width.int, atlas.height.int)
                discard batch.add(quad, tx, ty)
      else:
        # Optimized loop for fixed maps: only iterate over visible tiles
        var startCol = 0
        var startRow = 0
        var endCol = layer.width.int - 1
        var endRow = layer.height.int - 1

        if useFilter:
          # Clamp indices to map dimensions to prevent out-of-bounds errors
          startCol = max(0, (beginX.float / tw).int)
          startRow = max(0, (beginY.float / th).int)
          endCol = min(layer.width.int - 1, (endX.float / tw).int)
          endRow = min(layer.height.int - 1, (endY.float / th).int)

        for y in startRow..endRow:
          for x in startCol..endCol:
            let gid = layer.tileAt(y * layer.width.int + x)
            if gid > 0:
              let tx = x.float * tw
              let ty = y.float * th
              
              let localId = gid - ts.firstgid
              let rx = (localId mod ts.columns).float * tw
              let ry = (localId div ts.columns).float * th
              
              let quad = newQuad(rx.int, ry.int, tw.int, th.int, atlas.width.int, atlas.height.int)
              discard batch.add(quad, tx, ty)
      break 

  return batch

# Getting tile with a world position
## Note: This implementation supports Orthogonal maps only.
## For Isometric or Hexagonal maps, coordinate transformation math needs to be adjusted.
proc getTileAtPosition*(map: Map, layerName: string, worldX, worldY: float): int =
  ## Returns the GID of the tile at the given world pixel coordinates.
  ## Works for both fixed-size and infinite maps.
  ## Returns 0 if no tile is found or coordinates are out of bounds.

  let tw = map.tilewidth.float
  let th = map.tileheight.float

  # Convert world pixels to tile grid coordinates
  # floor() is crucial here to handle negative coordinates correctly
  let tileX = floor(worldX / tw).int
  let tileY = floor(worldY / th).int

  for layer in map.layers:
    if layer.name == layerName and layer.kind == Tiles:
      if map.infinite:
        # In infinite maps, find the chunk that contains these tile coordinates
        for chunk in layer.data.chunks:
          if tileX >= chunk.x.int and tileX < chunk.x.int + chunk.width.int and
             tileY >= chunk.y.int and tileY < chunk.y.int + chunk.height.int:
            
            # Calculate local position within this specific chunk
            let localX = tileX - chunk.x.int
            let localY = tileY - chunk.y.int
            
            # Return the GID from the chunk's tile array
            return chunk.tiles[localY * chunk.width + localX]
      else:
        # Fixed map: simple bounds check and direct access
        if tileX >= 0 and tileX < layer.width and
           tileY >= 0 and tileY < layer.height:
          return layer.tileAt(tileY * layer.width + tileX)
      
      break # Layer found, no need to check other layers

  return 0 # Return 0 (empty) if nothing was found


export nim_tiled

```

- Now, open the game.nim file in your project, import the nim_tiled_kirpi module, and start using it.

```nim
#game.nim
import kirpi
import nim_tiled_kirpi

var tiledMap:Map
var tileSet:Tileset
var atlas:Texture
var levelMap:SpriteBatch


proc config(settings:var AppSettings) =
  settings.window.resizeable = true


proc load() =
  try:
    tiledMap = loadTiledMap("src/resources/levels/level0.tmx")
  except TiledError as e:
    stderr.writeLine(e.msg) 
  tileSet=tiledMap.tilesets[0]
  atlas=newTexture("src/resources/tilesetAtlas.png")

  levelMap=tiledMap.toSpriteBatch("Platforms",atlas)


proc update( dt:float) =
  discard

proc draw() =
  clear(SkyBlue)
  draw(levelMap,0,0)

run("kirpi and nim_tiled sample",load,update,draw,config)


```

![alt](https://github.com/erayzesen/kirpi-wiki-pages-media/blob/main/nim_tiled_wiki/final_screen.png?raw=true)