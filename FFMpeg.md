### 1.截取Mp3片段 （从12分10秒开始，截取20秒时长的音频）
`ffmpeg -i replay.mp3 -vn -acodec copy -ss 00:12:10 -t 00:00:20 outputname.mp3`

### 2.m3u8转mp3
`ffmpeg -i http://xxxx.m3u8 -acodec mp3 -ab 257k replay.mp3`