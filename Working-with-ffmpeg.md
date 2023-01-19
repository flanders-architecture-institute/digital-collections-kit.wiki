# Reduce size of mp4-file

Supposing that the videocodec is in AVC (h264)

`ffmpeg -i input.mp4 -vcodec libx265 -crf 28 output.mp4`

Used it to upload high res mp4 in our Vimeo account

Full explanation: https://unix.stackexchange.com/questions/28803/how-can-i-reduce-a-videos-size-with-ffmpeg

Speed: 50 minutes over LAN cable on a NAS for mp4 video of 3,52 GB