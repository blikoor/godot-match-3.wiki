**[Home](https://github.com/blikoor/godot-match-3/wiki)>Notes>[Part-2](https://github.com/blikoor/godot-match-3/wiki/Part-2)**

# Part-2: The Piece scenes

## Deviations

__~Piece.tscn~ ➨ Tile.tscn__
1.  Make a new scene, use *Node2D* as the root node and name it 'Tile'.

2. Add a child node of type *Sprite*, and change the Transform/Scale settings: (0.5, 0.5). Save the scene in the assets folder.
---
3. Use *TexturePacker* to make a sprite sheet for the tiles, using *PNG-8* texture format, reducing the sprite sheet file size by 52% (19KB to 9KB). Combine 'Blue Piece.png', 'Green Piece.png', 'Light Green Piece.png', 'Orange Piece.png', 'Pink Piece.png', 'Yellow Piece.png' and publish the sprite sheet named 'tiles.png' and the data file named 'tiles.tpsheet'.

4. Copy 'tiles.png' and 'tiles.tpsheet' into the 'assets' folder within the *FileSystem dock*.
---
__~blue_piece.tscn~ ➨ BlueTile.tscn__

5. Drag & drop 'Blue Piece.tres' ('res://assets/tiles.sprites' folder) to the texture of the sprite node. Save the scene as 'BlueTile.tscn' in the 'assets' folder.
---
__~green_piece.tscn~ ➨ GreenTile.tscn__

6. Drag & drop 'Green Piece.tres' ('res://assets/tiles.sprites' folder) to the texture of the sprite node. Save the scene as 'GreenTile.tscn' in the 'assets' folder.
---
__~light_green_piece.tscn~ ➨ LightGreenTile.tscn__

7. Drag & drop 'Light Green Piece.tres' ('res://assets/tiles.sprites' folder) to the texture of the sprite node. Save the scene as 'LightGreenTile.tscn' in the 'assets' folder.
---
__~orange_piece.tscn~ ➨ OrangeTile.tscn__

8. Drag & drop 'Orange Piece.tres' ('res://assets/tiles.sprites' folder) to the texture of the sprite node. Save the scene as 'OrangeTile.tscn' in the 'assets' folder.
---
__~pink_piece.tscn~ ➨ PinkTile.tscn__

9. Drag & drop 'Pink Piece.tres' ('res://assets/tiles.sprites' folder) to the texture of the sprite node. Save the scene as 'PinkTile.tscn' in the 'assets' folder.
---
__~yellow_piece.tscn~ ➨ YellowTile.tscn__

10. Drag & drop 'Yellow Piece.tres' ('res://assets/tiles.sprites' folder) to the texture of the sprite node. Save the scene as 'YellowTile.tscn' in the 'assets' folder.
---
