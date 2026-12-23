# FFmpeg README

FFmpeg 是一个用于处理音频、视频、字幕及相关元数据等多媒体内容的库和工具集
FFmpeg is a collection of libraries and tools to process multimedia content
such as audio, video, subtitles and related metadata.

## Libraries 库

* `libavcodec` provides implementation of a wider range of codecs.提供了更广泛的编解码器实现。 
* `libavformat` implements streaming protocols, container formats and basic I/O access.实现了流媒体协议、容器格式（封装格式）以及基础的 I/O（输入/输出）访问。
* `libavutil` includes hashers, decompressors and miscellaneous utility functions.包含哈希器、解压缩器以及各种杂项实用工具函数。
* `libavfilter` provides means to alter decoded audio and video through a directed graph of connected filters.提供了通过相互连接的滤波器构成的有向图，来修改和加工已解码的音频与视频数据的手段。
* `libavdevice` provides an abstraction to access capture and playback devices提供了用于访问音视频采集（输入）和播放（输出）设备的抽象层。
* `libswresample` implements audio mixing and resampling routines.实现了音频混音和重采样（改变采样率）的例程。
* `libswscale` implements color conversion and scaling routines.实现了色彩空间转换和图像缩放的例程。

## Tools

* [ffmpeg](https://ffmpeg.org/ffmpeg.html) is a command line toolbox to
  manipulate, convert and stream multimedia content.
* [ffplay](https://ffmpeg.org/ffplay.html) is a minimalistic multimedia player.
* [ffprobe](https://ffmpeg.org/ffprobe.html) is a simple analysis tool to inspect
  multimedia content.
* Additional small tools such as `aviocat`, `ismindex` and `qt-faststart`.

## Documentation

The offline documentation is available in the **doc/** directory.

The online documentation is available in the main [website](https://ffmpeg.org)
and in the [wiki](https://trac.ffmpeg.org).

### Examples

Coding examples are available in the **doc/examples** directory.

## License

FFmpeg codebase is mainly LGPL-licensed with optional components licensed under
GPL. Please refer to the LICENSE file for detailed information.

## Contributing

Patches should be submitted to [Forgejo](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls) or the [ffmpeg-devel mailing list](https://lists.ffmpeg.org/mailman3/lists/ffmpeg-devel.ffmpeg.org/) using `git format-patch` or `git send-email`. Github pull requests should be avoided because they are not part of our review process and **will be ignored**.

See [https://ffmpeg.org/developer.html](https://ffmpeg.org/developer.html) for more information.
