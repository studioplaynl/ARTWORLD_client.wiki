home object:    
```
collection: "home"
create_time: "2022-01-19T16:31:43Z"
key: "Amsterdam"
permission_read: 2
permission_write: 1
update_time: "2022-01-19T16:32:27Z"
user_id: "4c0003f0-3e3f-4b49-8aad-10db98f2d3dc"
value:    
    posX: 184.83
    posY: 312.66
    url: "home/stock/portalBlauw.png"
    username: "user22"
    version: 0

version: "0579e989a16f3e228a10d49d13dc3da6"
```

1. Get array of home objects => create home array **scene.homes** //  **scene.homesRepresented = []**
2. filter by key = location (eg Amsterdam) => **scene.homes**
3. A download the images
3. B if image can't be downloaded, use a placeholder (should we also send a noticifation to admin?)
4. create the home in an array **scene.homesRepresented** and in the scene with the image key, and posX posY from scene.homes, with the class **GenerateLocation**

***

In Phaser we get a global download error event, so we are handling that in a special way:

```
  await convertImage(url, "128", "png")
            .then((rec) => {
                //console.log("rec", rec)
                // load all the images to phaser
                scene.load.image(homeImageKey, rec)
                    .on(`filecomplete-image-${homeImageKey}`, (homeImageKey) => {
                        //delete from this.resolveErrorObjectArray
                        this.resolveErrorObjectArray = this.resolveErrorObjectArray.filter((obj) => obj.imageKey !== homeImageKey)
                       // console.log("this.resolveErrorObjectArray", this.resolveErrorObjectArray)
                        //create the home
                        this.createHome(element, index, homeImageKey, scene)
                    }, this)

**                // put the file in the loadErrorCache, in case it doesn't load, it get's removed when it is loaded successfully**
                **this.resolveErrorObjectArray.push({ loadFunction: "getHomeImage", element: element, index: index, imageKey: homeImageKey, scene: scene })**

                scene.load.start() // start loading the image in memory
            })
```
