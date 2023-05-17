# Python Flappy Bird Documentation

## class main.Background
Class representing and controlling the game’s background.

### change_background_left()
Change the chosen baackground to the left side background on the screen (cyclically).

### change_background_right()
Change the chosen baackground to the right side background on the screen (cyclically).
### get_image()
Return current background image.

## class main.Barrier
Class representing and controlling a barrier’s sprite in the game.

### change_barrier_left()
Change the chosen barrier to the left side barrier on the screen (cyclically).
### change_barrier_right()
Change the chosen barrier to the right side barrier on the screen (cyclically).
### get_center_position()
Return the barrier’s current center coordinates.
### reset()
Reset the barrier’s position to initial.
### set_position(x, y)
Set barrier’s coordinates.

_Parameters:_
* x (int) – Horizontal coordinate value to set.
* y (int) – Vertical coordinate value to set.

### update()
Imitate the bird moving towards the bird.

## class main.Bird
Class representing and controlling a bird’s sprite in the game.

### change_bird_down()
Change the chosen bird to the bird below on the screen (cyclically).
### change_bird_left()
Change the chosen bird to the left side bird on the screen (cyclically).
### change_bird_right()
Change the chosen bird to the right side bird on the screen (cyclically).
### change_bird_up()
Change the chosen bird to the bird up on the screen (cyclically).
### fly()
Change the bird’s picture to a picture depicting the next position of the bird.
### jump()
Imitate the bird’s jump up.
### reset()
Reset the bird’s position to initial and stop the bird from falling.
### set_position()
Set initial bird’s coordinates corresponding to settings.
### update()
Imitate the bird moving forward and falling.

## class main.Coin
Class representing and controlling a coin’s sprite in the game.

### reset()
Reset the coin’s position to initial.
### set_position(x, y)
Set coin’s coordinates.

_Parameters:_

* x (int) – Horizontal coordinate value to set.
* y (int) – Vertical coordinate value to set.

### update()
Change the coin’s to a picture depicting the next position of the coin. Move the coin towards the bird.

## class main.CoinScore
Class representing and controlling the player’s coin score.

### increase()
Increase the player’s coin score by one.
### reset()
Reset the player’s coin score to zero.
### update(screen)
Display current coin score on the screen.

_Parameters:_

screen – Game’s screen.

## class main.Frame
Class representing and controlling the game’s frame. Frame is a thin line at the bottom of the screen, which is needed to control the fall of the bird to the ground.

## class main.Score
Class representing and controlling the player’s score.

### increase()
Increase the player’s score by one.
### reset()
Reset the player’s score to zero.
### show(screen)
Display final score on the screen.

_Parameters:_

* screen – Game’s screen.

### update(screen)
Display current score on the screen.

_Parameters:_

* screen – Game’s screen.

## class main.Screen
Class representing and controlling the game’s screen.

### blit(image, offset)
Display an image on the scrren.

_Parameters:_

* image (pygame.Surface) – Image to display.
* offset (list) – Horizontal and vertical screen offset to display the image.

## class main.ScreenState
Enum representing all possible game screen states.

MENU = 0

BACKGROUND_SETTINGS = 1

BIRD_SETTINGS = 2

BARRIER_SETTINGS = 3

GAME_OVER = 4

PLAY = 5

## main.background_settings_screen()
Display background settings screen and listen for keydown events.
## main.barrier_settings_screen()
Display barrier settings screen and listen for keydown events.
## main.bird_settings_screen()
Display bird settings screen and listen for keydown events.
## main.game_over()
Display game over screen and listen for keydown events.
## main.run_game()
Start the game and update every game component on clock tick or keydown event.
## main.welcome_screen()
Display game start screen and listen for keydown events.
