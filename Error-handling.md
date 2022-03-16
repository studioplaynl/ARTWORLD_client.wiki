Errors are all handled by the error handler, that can be called by throwing an error as following:
```
if(codeworks){

} else{
  //code broken
 throw "explain error here"
}
```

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