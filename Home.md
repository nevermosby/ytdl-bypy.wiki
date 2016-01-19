# 开发团队
来自惠普公司(HPE) R&D Lab的The Whale Pirate团队, 热衷Docker技术及应用的研究与探索。

开发者
- [李文权(@nevermosy)](https://github.com/nevermosby)
- [林箐(@summerQLin)](https://github.com/summerQLin)

# 作品介绍
作为程序员，常常会通过各种途径观看youtube视频，了解最新行业资讯，或学习新技术，可是免不了受到些限制，比如youtube视频下载速度慢，不是每个设备都安装代理访问youtube，等等问题。我们开发这个项目正是为了解决这些问题。基于hubot，你可以把youtube视频网址以聊天的形式发给它，启动下载，并且把下载好的视频保存到百度云盘。用户通过Hubot的推送信息，追踪视频下载情况。这样的过程速度很快，分分钟便可完成，借助百度盘的客户端，任何设备便可随时播放查看。

# 实现方式
- 下载YouTube视频
  
  选取了[youtube-dl](https://rg3.github.io/youtube-dl/)作为下载视频的工具，只要传入YouTube视频地址，即可下载到MP4格式的视频文件。把这个过程Docker化，即写了相应的[Dockerfile](https://github.com/nevermosby/ytdl-bypy/blob/download/Dockerfile-download)，bulid出相应的image，包含了youtube-dl,直接可以调用。
- nfs
- swarm/overlay
- youtube-dl
- bypy

# 如何使用
- hubot to send request
- service to trigger download/upload docker container

# 实现功能
[实现功能及示例截图](https://github.com/nevermosby/ytdl-bypy/wiki/%E5%AE%9E%E7%8E%B0%E5%8A%9F%E8%83%BD)

# 重点难点
- docker machine with gic bare metal
- container communication across hosts
- data sharing across hosts 