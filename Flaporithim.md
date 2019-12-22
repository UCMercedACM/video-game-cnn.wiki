# Work Documentation 
## Displaying sprite values onto terminal:
* The mainGame function in the code, as the name implies, is where most of the game related events are handled. Here are variables such as `playerVelY`, `playerAccY`, `playerRot`, etc. 
```python
 # player velocity, max velocity, downward accleration, accleration on flap
    playerVelY    =  -9   # player's velocity along Y, default same as playerFlapped
    playerMaxVelY =  10   # max vel along Y, max descend speed
    playerMinVelY =  -8   # min vel along Y, max ascend speed
    playerAccY    =   1   # players downward accleration
    playerRot     =  45   # player's rotation
    playerVelRot  =   3   # angular speed
    playerRotThr  =  20   # rotation threshold
    playerFlapAcc =  -9   # players speed on flapping
    playerFlapped = False # True when player flaps
```
Here we can print values such as `playery`, `playerx`, `upperPipe`, `lowerPipe` which will continuously print these values for the duration the game is played.   

```python
while True:
        print("Y: ", playery)  # print y coord
        print("X: ", playerx)  # print x coord
        print("Upper pipe: ", upperPipes)  # prints upper pipe
        print("Lower pipe: ", lowerPipes)  # prints lower pipe
```
To display a circle around the bird model in the game, pygame.draw library is utilized. `pygame.draw.circle()` takes in parameters of `circle(surface, color, center, radius, width=0)` ([pygame site](https://www.pygame.org/docs/ref/draw.html#pygame.draw.circle)) 
In the code, a new variable named `spriteTracker` draws a circle over the SCREEN surface (the main surface of the playable game), with a color selection of red `(rgb (255,0,0))`. The coords of the circle are that of the player positions (x,y) respectively. the `+ 15` was added to surround the bird model better and the radius and width of 16 were chosen for the same reason. 
```python 
spriteTracker = pygame.draw.circle(SCREEN, (255,0,0),(playerx + 15,playery + 15),16,16) 
```