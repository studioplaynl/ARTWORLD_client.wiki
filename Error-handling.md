We are using this:    
```
scene.load.image(homeImageKey, rec)
                    .on(`filecomplete-image-${homeImageKey}`, (homeImageKey) => {
                        //create the home
                        this.createHome(element, index, homeImageKey, scene)
                    }, this)
                    .on(`loaderror`, (offendingFile) => { this.resolveLoadError(element, index, homeImageKey, offendingFile, scene) }, this)
                scene.load.start() // start loading the image in memory
```
But the .on('loaderror) callback is for the whole scene, so it is difficult to create a callback specific for a method.

On way to do it maybe is to only add to the queue when a method is finished. So to use to load queue per loading method/ sequence...

***


Async loader plugin:   
[https://pablo.gg/en/blog/games/how-to-load-assets-asynchronously-with-phaser-3/](https://pablo.gg/en/blog/games/how-to-load-assets-asynchronously-with-phaser-3/)


***
Maybe a useful methode:    
[https://phaser.discourse.group/t/loading-audio/1306/4](https://phaser.discourse.group/t/loading-audio/1306/4)

```
async create() {

  const asyncLoader = loaderPlugin => {
    return new Promise(resolve => {
      loaderPlugin.on('filecomplete', () => resolve()).on('loaderror', () => resolve())
      loaderPlugin.start()
    })
  }

  await asyncLoader(this.load.audio('song', ['assets/sounds/0781.ogg']))
  this.sound.add('song').play()
}
```