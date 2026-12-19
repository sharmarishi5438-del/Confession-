The adaptive video (what the "Quality" button in the player uses)

hls/                 made by the "Build adaptive HLS" GitHub Action from the video: 1080p, 720p, 480p and 360p, cut into 4-second pieces.
                     Do not edit by hand; run the Action again if the video changes.
master-native.m3u8   the same four sharpnesses as hls/master.m3u8, but with 480p listed first. iPhones and Safari start with the first one
                     listed, so this makes them start at 480p and climb. It sits outside hls/ so the Action does not delete it.
                     If the sharpnesses in the Action ever change, update this file to match, or delete it (the page then uses hls/master.m3u8).
vendor/              the small streaming library (hls.js) that other browsers use. See vendor/README.txt.

In index.html, under YOUR SETTINGS, the line  hls: 'streaming/hls/master.m3u8'  turns this on.
Empty it (hls: '') and the page goes back to playing the plain video only. If streaming ever fails for any reason,
the page plays the plain video from the same second by itself.
