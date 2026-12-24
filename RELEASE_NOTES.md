# Release notes

## Ver.3.4.31

- Replaced town interior signboard graphics with animated modern resident sprites.
- Preserved the existing town interaction points, labels, and learning flows.

## Ver.3.4.33

- Replaced water, environment, safety, daily-life learning center, and future-planning marker graphics with animated residents.
- Kept progress indicators and learning entry points available.

- Fixed the rendering script newline detected during automated deployment validation.

## Ver.3.4.35

- Matched resident sprites to Minami and Yama's display size.
- Removed overhead markers from resident, learning center, and future planning graphics.

## Ver.3.4.38

- Town residents and service guides now move one grid tile at a time along passable town tiles.
- Movement pauses during dialogue and learning screens. Residents avoid the player, companion, buildings, and one another; interaction follows their current position.

## Ver.3.4.39

- Kept both the starting and destination cells reserved while a resident is walking, preventing the player or companion from stepping through the moving character.

## Ver.3.4.41

- Fixed the sprite direction mapping so residents face the direction they step: up, right, down, and left.

## Ver.3.4.42

- Removed the small marks above resident sprites and hid labels such as tourist information and logistics offices.
- Residents keep facing the direction of their last step after they stop.

## Ver.3.4.43

- Added 2×2 residential and townscape tiles near each municipal office based on the 2020 population, targeting one tile per 5,000 residents.
- Kept these residential tiles walkable and limited placement to the existing town-center area. Nagoya fills available capacity; other municipalities follow their population ratio as closely as space allows.
