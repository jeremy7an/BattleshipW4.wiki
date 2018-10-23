* where errors like
	./src/GameResources.cs(271,16): error CS1525: Unexpected symbol `in'
	./src/GameResources.cs(271,32): error CS1525: Unexpected symbol `)', expecting `;' or `}'

Fix:

 "foreach" issues (type must be specificed in the (), remove line above each) as needed

So,

		Font obj = default(Font);
		foreach ( obj in _Fonts.Values) {
becomes

		foreach (Font obj in _Fonts.Values)

* where you see errors like

	./src/DeploymentController.cs(6,14): error CS0234: The type or namespace name `Data' does not exist in the namespace `System'. Are you missing `System.Data' assembly reference?

remove "using System.Data;" from all files

* Where you see this error, fix the GameController constructure by
	./src/GameController.cs(54,9): error CS0710: `GameController': Static classes cannot have instance constructors
Change (line 54)
	public GameController()
to
	static GameController()

* Where you find errors like
  ./src/UtilityFunctions.cs(27,26): error CS0246: The type or namespace name `Color' could not be found. Are you missing `SwinGameSDK' using directive?
add "using SwinGameSDK;"

* For errors like
	./src/DeploymentController.cs(50,33): error CS0117: `SwinGameSDK.KeyCode' does not contain a definition for `VK_ESCAPE'
You'll need to replace with the appropriate keycode (find replace, such as)
	- replace .VK_ with .vk_
	- replace .vk_R for vk_r
	- replace .vk_C for vk_c

* For errors like
	./src/DeploymentController.cs(51,4): error CS0103: The name `AddNewState' does not exist in the current context

Add static using clause to give access to other controller's functions (where needed)

* For "Conversion" errors like
	./src/DeploymentController.cs(182,8): error CS0103: The name `Conversion' does not exist in the current context

replace the Conversion function with a int type cast.
Example
 i = Conversion.Int(sn) - 1;
with
 i = ((int) sn) - 1;

* Where errors like:
	./src/GameResources.cs(72,10): error CS0118: `GameResources._Fonts' is a `field' but a `method group' was expected

Look for () replace with  [], such as
  replace _Font(...) with _Font[...] in etc in GameResources.cs

* Where errors like
	./src/HighScoreController.cs(142,16): error CS1061: Type `System.Collections.Generic.List<HighScoreController.Score>' does not contain a definition for `Item' and no extension method `I

Look for "Item(...)", remove ".Item" and replace (...) with [...]. For example
  replace _Scores.Item(...) with _Score[...] in HighScoreController

* Where errors like
	./src/MenuController.cs(129,21): error CS1955: The member `MenuController._menuStructure' cannot be used as method or delegate

Look for and change
	_menuStructure(menu) to _menuStructure[menu]
	_menuStructure(menu)(i) to _menuStructure[menu][i]

* Where error like
	./src/UtilityFunctions.cs(145,18): error CS1061: Type `ISeaGrid' does not contain a definition for `Item' and no extension method `Item' of type `ISeaGrid' could be found. Are you missing an assembly reference?

Look for "Item(...)", remove ".Item" and replace (...) with [...]. For example
  replace grid.Item(row, col) with

* Find and delete duplicate case label in UtilityFunctions.cs
	
case TileView.Ship:

* For an error like
	./src/UtilityFunctions.cs(299,10): error CS1061: Type `SwinGameSDK.Sprite' does not contain a definition for `animationHasEnded' and no extension method `animationHasEnded' of type `SwinGameSDK.Sprite' could be found. Are you missing an assembly reference?

Rename animatedHasEnded to AnimationHasEnded

* Some syntax errors not shown but in errors and need to find yourself and change it such as or syntax

Change "|" to "||" 

* Ai difficulty is all set to Hard

Change them appropriately

* Allignment bug

row = Convert.ToInt32(Math.Floor((mouse.Y) / (CELL_HEIGHT + CELL_GAP))); missing minus field top. Add it in to fix

* Hit count error

 Number of shots doesn’t add up in game (Shots=Splashes+Shots) Fix: Remove _shots += from method and add in into the switch case for miss and hit

* Hit animation is splash animation instead of hit animation

Change Splash.png to Explosion.png from GameResources LoadImage Method

* High score not recorded 

Add in SaveScores() in ReadHighScore()
