# Reduce size of mp4-file

Supposing that the videocodec is in AVC (h264)

`ffmpeg -i input.mp4 -vcodec libx265 -crf 28 output.mp4`

Used it to upload high res mp4 in our Vimeo account

Full explanation: https://unix.stackexchange.com/questions/28803/how-can-i-reduce-a-videos-size-with-ffmpeg

Speed: 50 minutes over LAN cable on a NAS for mp4 video of 3,52 GB --> result 196 MB

![image](https://user-images.githubusercontent.com/47601554/213457499-3c00eae5-d9b4-4f40-a485-1a00dcb83dd0.png)
