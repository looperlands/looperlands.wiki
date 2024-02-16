1. Copy main.tmx to your own .tmx. So for instance, mine would be hamster.tmx. Note that hamster is my **mapId**.
2. Copy tilesheet_main.png to tilesheet_mapId.png where mapId is your mapId. You must make the modification in every scale folder where n = a scale: client/img/n/tilesheet_main.png. Tilesheets can be shared among tmx files. This enables maps with a common look and feel.
3. Copy mobset_main.png to tilesheet_mapId.png where mapId is your mapId. The mobset should be under tools/maps/tmx where the main map one is.
4. Modify [config.json](https://github.com/looperlands/looperlands/blob/main/server/config.json) to include your mapId.
5. Modify the .tmx file to include the reference to your mobset and tileset pngs.
<img width="1148" alt="image" src="https://github.com/looperlands/looperlands/assets/128100383/62b83c0c-7a29-4b90-9695-aeea12ebfa1a">
<img width="601" alt="image" src="https://github.com/looperlands/looperlands/assets/128100383/156f2744-aa7e-462f-a088-4f13e7437058">

6. Build your map: `./build_maps.sh <mapId>.tmx`
7. Push a PR with your changes. 

Your .tmx and .pngs can be customized to what you need.
 