# Pyramid Shader

    Java -jar PyramidShader.jar

## ffmpeg

### Add white space to video
    ffmpeg -i outputVideos/output_smoke_0327_0328.mp4 -filter_complex "[0]pad=h=374+ih:x=187:y=187:color=white" outputAdd.mp4
