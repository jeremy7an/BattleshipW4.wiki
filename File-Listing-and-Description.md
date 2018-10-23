# File Listing and Description
## 1. bin folder

**Debug folder**
- Resources Folder (Refer to Resources Folder below)
- battleships.exe - Battleship Game application file
- battleships.pdb - File created from source files during debugging of battleships
- jpeg.dll - Application extension file used by the operating system
- libfreetype.dll - Application extension file used by the operating system
- libogg-0.dll - Application extension file used by the operating system
- libpng12-0.dll - Application extension file used by the operating system
- libpng13.dll - Application extension file used by the operating system
- libtiff-3.dll - Application extension file used by the operating system
- libvorbis-0.dll - Application extension file used by the operating system
- libvorbisfile-3.dll - Application extension file used by the operating system
- mikmod.dll - Application extension file used by the operating system
- ogg.dll - Application extension file used by the operating system
- SDL.dll - Application extension file used by the operating system
- SDL_gfx.dll - Application extension file used by the operating system
- SDL_image.dll - Application extension file used by the operating system
- SDL_mixer.dll - Application extension file used by the operating system
- SDL_net.dll - Application extension file used by the operating system
- SDL_ttf.dll - Application extension file used by the operating system
- SGSDK.dll - Application extension file used by the operating system
- smpeg.dll - Application extension file used by the operating system
- SwinGame.dll - Application extension file used by the operating system
- zlib.dll - Application extension file used by the operating system

## 2. lib folder

**godly folder** 
- libSGSDK.dylib - Swingame file extension from mac os x

**mac folder**
- libSGSDK.dylib - Swingame file extension from mac os x

**sdl13 folder**
- libSGSDK.dylib - Swingame file extension from mac os x

**win folder**
- jpeg.dll - Application extension file used by the operating system
- libfreetype.dll - Application extension file used by the operating system
- libogg-0.dll - Application extension file used by the operating system
- libpng12-0.dll - Application extension file used by the operating system
- libpng13.dll - Application extension file used by the operating system
- libtiff-3.dll - Application extension file used by the operating system
- libvorbis-0.dll - Application extension file used by the operating system
- libvorbisfile-3.dll - Application extension file used by the operating system
- mikmod.dll - Application extension file used by the operating system
- ogg.dll - Application extension file used by the operating system
- SDL.dll - Application extension file used by the operating system
- SDL_gfx.dll - Application extension file used by the operating system
- SDL_image.dll - Application extension file used by the operating system
- SDL_mixer.dll - Application extension file used by the operating system
- SDL_net.dll - Application extension file used by the operating system
- SDL_ttf.dll - Application extension file used by the operating system
- SGSDK.dll - Application extension file used by the operating system
- smpeg.dll - Application extension file used by the operating system
- swingame.rc - swingame resource script file
- zlib1.dll - Application extension file used by the operating system

**cygpath file** - Converts Windows native filenames to Cygwin POSIX-style pathnames and vice versa

**SwinGame.dll** - SwinGame application extension file used by operating system

**SwinGame.mdb** - SwinGame databases

## 3. Resource folder

**animations**
- splash.txt - Contains information regarding splash and explosion animation and how many frames its under.
- startup.txt - Contains information of SwinGame splash screen in frames. 

**bundles**
- FileDialog.txt - Contains information on images, sound effect error sound. 
- splash.txt - Contains information on loading all resources used by the splash screen.

**fonts**
- arial.ttf - Arial font
- cour.ttf - Cour font
- ffaccess.ttf - ffaccess font		
- maven_pro_regular - Maven regular font

**images**
- deploy.jpg - Ship deploy image
- deploy_button_hl.jpg - Deploy button image
- deploy_dir_button_horiz.jpg - deploy button image
- deploy_dir_button_vert.jpg - deploy button image	
- deploy_play_button.jpg - Play button image
- deploy_randomize_button.jpg - Randomize button image
- discover.jpg - Discovery image 
- explosion.png - Explosion image
- fdFile.png - File looking image
- fdFolder.png - Folder looking image
- FileDialog_Active.png - Active dialog image
- FileDialog_Background.png - Background dialog image
- FileDialog_Inactive.png - Inactive dialog image
- FileDialog_Scroll.png - Scroll dialog image
- FileDialog_ScrollSmall.png - Small scroll dialog image
- loader_empty.png - Empty loader image
- loader_full.png - Full loader image
- main_page.jpg - Main page image
- ship_deploy_horiz_1.png - Deploying ship image
- ship_deploy_horiz_2.png - Deploying ship image
- ship_deploy_horiz_3.png - Deploying ship image
- ship_deploy_horiz_4.png - Deploying ship image
- ship_deploy_horiz_5.png - Deploying ship image
- ship_deploy_vert_1.png - Deploying ship image
- ship_deploy_vert_2.png - Deploying ship image
- ship_deploy_vert_3.png - Deploying ship image
- ship_deploy_vert_4.png - Deploying ship image
- ship_deploy_vert_5.png - Deploying ship image
- splash.png - Splash image
- Splashback.png - Splashback image
- Swinburne.jpg - Swinburne logo image
- SwinGameAni.jpg - Swingame image
- SwinGameAni.png - Swingame pattern image
- mute.png - Mute icon
- unmute.png - Unmute icon

**panels**
- FileDialog.txt - Contains information related to code and fonts loading and images

**sounds**
- error.wav - Error warning sound
- hit.wav - explosion sound when hit 
- horrordrone.mp3 - Drone sound
- lose.wav - Loser sound effect
- sink.wav - Ship sink sound
- SwinGameStart.vlc - Starting game sound
- SwinGameStart.wav - SwinGame intro sound
- watershot.wav - Water shots sound
- winner.wav - Winner sound effect
- airhorn.mp3 - new Winner sound effect
- oof.mp3 - new hit sound effect
- pirates_background_music.mp3 - new background music for the game
- trombone.mp3 - new lose sound effect

**highscores.txt** - List of highscores in Game

**SwinGame.icns** - SwinGame ios macintosh os x resource file

**SwinGame.ico** - SwinGame icon

## 4. src folder

**Model Folder**
- AIHardPlayer.vb - Source code for AI vs player  difficulty level Hard. Includes actions performed by AI
- AIMediumPlayer.vb - Source code for AI vs player difficulty level Medium. Includes actions performed AI player.
- AIOption.vb - Source code for selection of AI difficulty levels
- AIPlayer.vb - Basic source code with actions mounted on for AI player.
- AttackResult.vb - Source code for result of shot has been made in the game
- BattleShipsGame.vb - Source code for the game where it adds two players to the game and make sure that both players ships are deployed before starting the game. Allows players to shoot and swap turns. Check if players are destroyed.
- Direction.vb - Source code for orienting ship direction
- ISeaGrid.vb - Source code which defines read only interface of gird. Allows player to see and attack opponents grid
- Player.vb - Source code for player to have own grid and see enemy grid.Also to check if ships are deployed or destroyed.
- ResultofAttack.vb - Source code to initialize result of attack.
- SeaGrid.vb - Source code to define the grid which the ships are deployed.
- SeaGridAdapter.vb - Source code to allow change of sea grid view. Allows presented ship to change view into sea tile instead of ship tile.	
- Ship.vb - Source code of all ship details.
- ShipName.vb - Source code in enum of ship names. 
- Tile.vb - Source code for tile to know its location on the grid, if it is a ship or if it has been shot before.
- TileView.vb - Source code in enum of the values visible for a given tile.

**DeploymentController.vb** - Source code to get the ship that the mouse is currently over in the selection panel.

**DiscoveryController.vb** - Source code which hanldes the battle phase.

**EndingGameContrller.vb** - Source code responsible for managing the interactions at the end

**GameController.vb** - Source code responsibe for controlling the game, managing user input and displaying the current state of the game.

**GameLogic.vb** - Source ceode which defines flow of the game or logics.

**GameResources.vb** - Source code declaring and managing all resources used throughout game.

**GameState.vb** - Source code which represents the state of te Battleships game play.

**HighScoreController.vb** - Source code which controls displaying an collecting high score data.

**MenuController.vb** - Source code which handles the user interactions from the menus in the game.

**UtilityFunctions.vb** - Source code which includes a number of utility methods for drawing and interacting with the Mouse.

## 5. tmp folder (empty/redundant?)
## 6. no folder files

**.gitignore** (redundant file?)

**build.sh** - Shell Script file which builds all compiled files together

**clean.sh** - Cleans out all debugged folders which were previously run on previous build

**contributors.txt** - List of contributors of the project

**out.log** - Output log

**README.md** - Instructions to run project program

**run.sh** - Runs the built files and debugs the game

 