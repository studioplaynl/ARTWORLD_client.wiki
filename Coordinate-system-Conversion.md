ARTWORLD needs to be able to grow from time to time. It is better to have worlds where 0, 0 is the center, because then coordinates remain valid when worlds become bigger. 0 , 0 is still the center etc

This means that there needs to be a conversion between what I call ARTWORLDcoordinates (0, 0 is center) and phaser2Dcoordinates(0,0 is top left)

It is a simple conversion when we know the worldSize. 

`class CoordinatesTranslator {`
    `constructor() {`
    `}`

    `artworldVectorToPhaser2D(worldSize, positionVector) {`
        `const worldSizeX = worldSize.x`
        `const worldSizeY = worldSize.y`

        `positionVector.x = positionVector.x + (worldSizeX / 2)`
        `positionVector.y = positionVector.y + (worldSizeY / 2)`
        `return positionVector`
    `}`

    `Phaser2DVectorToArtworld(worldSize, x, y) {`
        `// usage: `
        `// pass the worldSize and the coordinates you want to do the calculation on`
        `// output is a Vector`

        `const worldSizeX = worldSize.x`
        `const worldSizeY = worldSize.y`

        `positionVector.x = positionVector.x - (worldSizeX / 2)`
        `positionVector.y = positionVector.y - (worldSizeY / 2)`
        `return positionVector`
    `}`

    `//single value calculation`
    `artworldToPhaser2D(worldAxis, a) {`
        `// usage: `
        `// pass the worldSize.x or worldSize.y and the coordinate you want to do the calculation on`
        `a = a + (worldAxis / 2)`

        `return a`
    `}`

    `//single value calculation`
    `Phaser2DToArtworld(worldAxis, a) {`
        `// usage: `
        `// pass the worldSize.x or worldSize.y and the coordinate you want to do the calculation on`

        `a = a - (worldAxis / 2)`

        `return a`
    `}`
`}`

`export default new CoordinatesTranslator()`



So we need to define a wordSize(x,y) in each scene, this way our ARTWORLDcoordinates stay consistent.

ARTWORLDcoordinates are especially important when we think where to place 'houses', artworks, etc, and when we store the last position of the player.

