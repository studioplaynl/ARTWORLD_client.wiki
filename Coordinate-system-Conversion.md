ARTWORLD needs to be able to grow from time to time. It is better to have worlds where 0, 0 is the center, because then coordinates remain valid when worlds become bigger. 0 , 0 is still the center etc

This means that there needs to be a conversion between what I call ARTWORLDcoordinates (0, 0 is center) and phaser2Dcoordinates(0,0 is top left)

It is a simple conversion when we know the worldSize. 


    artworldVectorToPhaser2D(worldSize, positionVector) {
        const worldSizeX = worldSize.x
        const worldSizeY = worldSize.y

        positionVector.x = positionVector.x + (worldSizeX / 2)
        positionVector.y = positionVector.y + (worldSizeY / 2)
        return positionVector
    }

    Phaser2DVectorToArtworld(worldSize, x, y) {
        // usage: 
        // pass the worldSize and the coordinates you want to do the calculation on
        // output is a Vector

        const worldSizeX = worldSize.x
        const worldSizeY = worldSize.y

        positionVector.x = positionVector.x - (worldSizeX / 2)
        positionVector.y = positionVector.y - (worldSizeY / 2)
        return positionVector
    }

So we need to define a wordSize(x,y) in each scene, this way our ARTWORLDcoordinates stay consistent.

ARTWORLDcoordinates are especially important when we think where to place 'houses', artworks, etc, and when we store the last position of the player.


***

### Conventions to make this system work

* import CoordinatesTranslator from "../class/CoordinatesTranslator.js"

* define globally: this.worldSize = new Phaser.Math.Vector2(3000, 3000)

* define locations with ARTWORLDcoordinates

`this.location1 = this.add.isotriangle(CoordinatesTranslator.artworldToPhaser2D(this.worldSize.x, -200), CoordinatesTranslator.artworldToPhaser2D(this.worldSize.y, 200), 150, 150, false, 0x8dcb0e, 0x3f8403, 0x63a505)`

* When the player avatar is loaded from the server, the last know position is also retreived

> in Player.js attachAvatarToPlayer   
> //*place the player in the last known position   
> scene.player.x = translateCoordinates.artworldToPhaser2D(this.worldSize.x, this.player.posX)   
> scene.player.y = translateCoordinates.artworldToPhaser2D(this.worldSize.y, this.player.posY)   

    