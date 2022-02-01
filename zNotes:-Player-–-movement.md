We want to let the user be both able to move their Avatar with both the keyboard or by clicking with the mouse or by touch on a screen.

Combining these modes of input proofs to be a bit tricky. Not in the least because moving by clicking proofs the be tricky in itself. Phaser has automatic camera following that can interfere, or tilemap bounds.

***
I want to update player movement, and send movement command over the network instead of position updates.
That is why I will take out move with keyboard, because it relies more on updating x and y, instead of moveTo commands.



Methods in our Player.js class

**moveByCursor()**    
- _Sets .cursorKeyIsDown to true or false when either one of the **keyboard** moving keys is down_    

movingAnimation()    
 - _Plays the appropiate animation according to the movement flag that is set **maybe better with events!**_    

moveByKeyboard()    
 - _moves player with keyboard commands_    

**MoveObjectToTarget()**    
 - _General method to move the player to a goal and detect when it has arrived_    

moveBySwiping()    
 - _move by swiping with mouse or finger_    

moveByTapping()    
 - _move by tapping with finger_    

moveByClicking()    
 - _move by double clicking_    

sendMovement()    
 - _send movement over the network_    

identidySurfaceOfPointerInteraction()    
 - _is the player clicking on an interactive field or on the back ground?_

moveScrollablePanel()    
 - _move the ScrollablePanel with the Player - the scrollablePanel cannot be placed in a container_

movePlayerContainer() - 

**Should we place the player, playerShadow, playerItemsBar in here, set the container to have a physics body do all the movement, the rest will automatically follow the container. Except the ScrollablePanel can't do it.**    

For the onlinePlayer we could place the onlinePlayerItemsbar in the selected onlinePlayer




***


Links with information:

physics.moveto example: https://phaser.io/examples/v3/view/physics/arcade/move-to

scroll camera example: https://phaser.io/examples/v3/view/camera/scroll-view

World Camera example: https://labs.phaser.io/edit.html?src=src/camera/world%20camera.js&v=3.55.2

* config parameters for the camera (acceleration, drag, maxSpeed)

Get world point from camera:
http://labs.phaser.io/edit.html?src=src/camera/get%20world%20point.js

Move And Stop At Position:
https://phaser.io/examples/v3/view/physics/arcade/move-and-stop-at-position

Virtual Joystick
https://codepen.io/rexrainbow/pen/oyqvQY

Swipe discussion
https://www.html5gamedevs.com/topic/39661-creating-swiping-mechanism/

Swipe example
https://www.thepolyglotdeveloper.com/2020/09/include-touch-cursor-gesture-events-phaser-game/

---
## Swipe movement (works really well!)
```
playerMovingBySwiping() {
    if (!this.input.activePointer.isDown && this.isClicking == true) {
      const playerX = this.player.x
      const playerY = this.player.y

      const swipeX = this.input.activePointer.upX - this.input.activePointer.downX
      const swipeY = this.input.activePointer.upY - this.input.activePointer.downY
      // console.log("swipeX:")
      // console.log(swipeX)
      // console.log("swipeY:")
      // console.log(swipeY)
      this.swipeAmount.x = swipeX
      this.swipeAmount.y = swipeY

      const moveSpeed = this.swipeAmount.length()
      console.log("moveSpeed:")
      console.log(moveSpeed)

      // console.log("this.swipeAmount:")
      // console.log(this.swipeAmount.x)
      // console.log(this.swipeAmount.y)
      // console.log("")
      //if (Math.abs(swipeX > 10) || Math.abs(swipeY > 10)) {
      this.playerIsMovingByClicking = true; // trigger moving animation


      this.target.x = playerX + swipeX
      this.target.y = playerY + swipeY
      this.physics.moveToObject(this.player, this.target, moveSpeed * 1.5);
      this.isClicking = false;


      //     if (this.input.activePointer.upY < this.input.activePointer.downY) {
      //       this.swipeDirection = "up";
      //     } else if (this.input.activePointer.upY > this.input.activePointer.downY) {
      //       this.swipeDirection = "down";
      //     }

    } else if (this.input.activePointer.isDown && this.isClicking == false) {
      this.isClicking = true;
    }
    this.distance = Phaser.Math.Distance.Between(this.player.x, this.player.y, this.target.x, this.target.y);
    //  4 is our distance tolerance, i.e. how close the source can get to the target
    //  before it is considered as being there. The faster it moves, the more tolerance is required.
    if (this.playerIsMovingByClicking) {
      if (this.distance < 10) {
        this.player.body.reset(this.target.x, this.target.y);
        this.playerIsMovingByClicking = false
      } else {
        this.sendPlayerMovement();
      }
    }
  }

```
