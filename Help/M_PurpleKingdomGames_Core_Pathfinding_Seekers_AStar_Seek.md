# AStar.Seek Method 
 

Seek a target in a 2-dimensional grid

**Namespace:**&nbsp;<a href="N_PurpleKingdomGames_Core_Pathfinding_Seekers">PurpleKingdomGames.Core.Pathfinding.Seekers</a><br />**Assembly:**&nbsp;PurpleKingdomGamesCore (in PurpleKingdomGamesCore.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Point2D[] Seek(
	GridNode2D[,] grid,
	Point2D start,
	Point2D target
)
```


#### Parameters
&nbsp;<dl><dt>grid</dt><dd>Type: <a href="T_PurpleKingdomGames_Core_Pathfinding_GridNode2D">PurpleKingdomGames.Core.Pathfinding.GridNode2D</a>[,]<br />The grid to search</dd><dt>start</dt><dd>Type: <a href="T_PurpleKingdomGames_Core_Point2D">PurpleKingdomGames.Core.Point2D</a><br />The start point to seek from</dd><dt>target</dt><dd>Type: <a href="T_PurpleKingdomGames_Core_Point2D">PurpleKingdomGames.Core.Point2D</a><br />The target to seek to</dd></dl>

#### Return Value
Type: <a href="T_PurpleKingdomGames_Core_Point2D">Point2D</a>[]<br />An array of grid nodes needed to pass through to get to the target

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>If the start or target are out of range of the grid</td></tr></table>

## See Also


#### Reference
<a href="T_PurpleKingdomGames_Core_Pathfinding_Seekers_AStar">AStar Class</a><br /><a href="N_PurpleKingdomGames_Core_Pathfinding_Seekers">PurpleKingdomGames.Core.Pathfinding.Seekers Namespace</a><br />