# 开发团队
来自惠普公司(HPE) R&D Lab的The Whale Pirate团队, 热衷Docker技术及应用的研究与探索。

开发者
- [李文权@nevermosy](https://github.com/nevermosby)
- [林箐@summerQLin](https://github.com/summerQLin)

# 作品介绍
作为程序员，常常会通过各种途径观看youtube视频，了解最新行业资讯，或学习新技术，可是免不了受到些限制，比如youtube视频下载速度慢，不是每个设备都安装代理访问youtube，等等问题。我们开发这个项目正是为了解决这些问题。基于hubot，你可以把youtube视频网址以聊天的形式发给它，启动下载，并且把下载好的视频保存到百度云盘。用户通过Hubot的推送信息，追踪视频下载情况。这样的过程速度很快，分分钟便可完成，借助百度盘的客户端，任何设备便可随时播放查看。

# 实现方式
- 整体设计
  - 在**`首都在线`**上，创建两个Linux VM，一个在美国地区，另一个在国内（我们使用了北京），并且把它们置于**`首都在线`**提供的**`GPN`**直连网络里。
  - 在美国地区的VM上下载YouTube视频，通过Docker和**`GPN`**连接北京地区的VM，上传下载好的视频到国内网盘，这样就可以随时随地观看了。
  - 整个过程，通过hubot在flowdock上，浏览器和手机客户端都可以触发，支持并发请求。

- 下载YouTube视频
  
  选取了[youtube-dl](https://rg3.github.io/youtube-dl/)作为下载视频的工具，只要传入YouTube视频地址，即可下载到MP4格式的视频文件。

  把这个下载过程Docker化，即写了相应的[Dockerfile](https://github.com/nevermosby/ytdl-bypy/blob/download/Dockerfile-download)，bulid出相应的image，包含了youtube-dl,直接可以调用。为了能够正常下载，使用在美国地区的VM，运行`Docker Run`这个image。

- 上传YouTube视频到国内网盘

  有了视频源文件，想要随时随地观看，比较好的方法就是保存在网盘里，最好是国内的，这样能保证下载速度。这次选择了百度网盘（容量大，比较稳定），配合[bypy](https://github.com/houtianze/bypy)这个python客户端，这样能通过编程方式上传视频到百度盘，使自动化整个上传过程变成可能。

  也把这个上传过程Docker化，写了相应的[Dockerfile](https://github.com/nevermosby/ytdl-bypy/blob/upload/Dockerfile-upload)，build出相应的image，包含了bypy工具，就可以直接使用。为了能够获取更好的上传速度，使用在北京地区的VM，运行`Docker Run`这个image。

- 通过Docker Machine/Swarm建立跨host的通信

  Docker在1.9之后，重新实现了network组件，提供了Overlay的网络模式，配合Docker Swarm可以实现跨host的通信，详情参见[link](https://docs.docker.com/engine/userguide/networking/get-started-overlay/)。
  
  为了方便管理Docker Swarm，我们使用Docker Machine来创建Docker Swarm，即直接在首都在线提供的VM上，使用Docker Machine创建Docker Host(安装Docker Engine，以及配置它使用TLS验证来运行Docker Engine，这样，可以远程访问这台VM上的Docker Engine)以及Docker Swarm。

  将上面两个Docker Container（下载和上传）配置在通过一个Overlay的network下，这样他们就可以在service层互相通信了。
  
- 通过hubot接受请求

  以上为后端的实现，为了方便地触发下载-上传任务，我们选择使用hubot来接受前台请求，用户可以直接在具有hubot的聊天协作平台（我们使用了flowdock）上，以发消息的方式提交请求。我们使用docker+nodejs搭建了一个[web server](https://github.com/nevermosby/start-to-know)接受请求并触发下载-上传任务。

# 如何使用
- hubot to send request
- service to trigger download/upload docker container

# 实现功能
[实现功能及示例截图](https://github.com/nevermosby/ytdl-bypy/wiki/%E5%AE%9E%E7%8E%B0%E5%8A%9F%E8%83%BD)

# 重点难点
- docker machine with gic bare metal
- container communication across hosts
- data sharing across hosts 