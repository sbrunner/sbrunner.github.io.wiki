
== Image ==

; crop :
 convert -crop wxh+x+y +repage src.png dest.png

; replace collor :
 convert -fill '#b5d0d0' -opaque '#000000' src.png dest.png

; compression :
 # not allways usefull
 convert img.png img.jng
 convert img.jng img.png
 rm img.jng

 # max -o3 dons usefull result with less than two times time
 optipng -q -o7 img.png

==Vidéo==

 ffmpeg -i video.avi -ab 40 -ar 44100 -b 60 -r 15 -s 160x120 -f flv video-100.flv
 ffmpeg -i video.avi -ab 56 -ar 44100 -b 200 -r 15 -s 320x240 -f flv video-256.flv
 ffmpeg -i video.avi -ab 96 -ar 44100 -b 400 -r 15 -s 320x240 -f flv video-496.flv

 ffmpeg -i video.avi -ab 56 -b 500 -r 15 -s 320x240 -f flv video.flv
 ffmpeg -i video.avi -ab 56 -b 200 -r 15 -s 320x240 -f flv video.flv

 mencoder video.mp4 -o video.flv -lavcopts vcodec=flv:vbitrate=512 -oac mp3lame -ovc lavc

Voir aussi :
* http://www.inlet-media.de/flvtool2

=== Transformer les images en film ===

mencoder "mf://*.png" -mf fps=10 -o output.avi -ovc lavc -lavcopts vcodec=mpeg4
