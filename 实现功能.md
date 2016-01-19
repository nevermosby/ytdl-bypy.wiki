1. 以一定格式发送消息给hubot

   ```
   @<your hubot name>, gm <youtube video url> <your comments>
   ```
2. 下载完成后，hubot将会发消息给请求者，告知下载完成，例如

   ```json
   {
      "DownloadResult":"201-Request has been created",
      "Message":""
   }
   ```
   Hubot交互实例截图：

   ![Hubot交互过程](https://github.com/nevermosby/ytdl-bypy/blob/master/images/hubot-interaction.JPG)

3. 下载，上传整个流程结束后，hubot推送一条关于下载视频的消息，包括url，标题，文件大小，保存位置等。截图如下：

   ![下载完成后hubot推送消息截图](https://raw.githubusercontent.com/nevermosby/ytdl-bypy/master/images/video-summary.JPG)