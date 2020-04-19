## 下载并安装CMTools

确保始终使用最新版本的CMTools，因为它通常具有大多数错误修复且最稳定。 对于北美，欧洲和日本用户，建议使用 https://github.com/imchillin/CMTool/releases 来获取最新版本，而中国用户则可以在这里通过Bluefissure的站点下载： https://file.bluefissure.com/FFXIV/ 

无论如何，除非您知道自己在做什么，否则请确保下载`CMTool.zip`而不是`SourceCode.zip`。

有了zip文件后，将其解压缩并放在计算机上的某处。**不要将CMTool放在“桌面”或“程序文件”文件夹中。我的文档可能还可以，但有些防病毒软件可能会撒了它。**最好将其放在另一个文件中 驱动器或直接在C驱动器中，或者，如果您已经通过Steam安装了FFXIV，则可以将其放在Steam安装文件夹中。

登录游戏并加载角色之前，请勿启动CMTool。

## 启动CMTools时出现白屏

如果CMTools启动，但是您看到的只是一个白屏，则应转到解压CMTools的文件夹，然后删除其中的所有内容，然后再从上面的链接重新下载该工具。

请记住，所有保存的服装将保留在“我的文档”文件夹中，但可能会丢失您的收藏夹等。

Keep in mind that all your saved outfits will be kept as they are saved in „My Documents“ folder, and other setup is saved in AppData folder.

## 启动或使用CMTools时出现错误消息

If that didn’t help you might have to completely clean your CMTool setup. To do that, clear your installation folder same way as before. Then navigate to `C:\Users\ {USERNAME} \AppData\Roaming\ConceptMatrix` and `C:\Users\ {USERNAME} \AppData\Local\ConceptMatrix` and delete both folders. This will lead to you losing some stuff, but it should fix the white screen problem.

## Error Message When Starting Or Using CMTools

## CMTools要求我找到FFXIV目录

首次启动CMTools时，显示该信息表示您需要查找FFXIV游戏的位置。 您应该导航到安装游戏的文件夹。 默认情况下，如果您直接从SE安装游戏，包含游戏数据的目录在`C:/Program Files (x86)/Square Enix/FINAL FANTASY XIV - A Realm Reborn`中，若在Steam上安装时则会在您的Steam库文件夹：`C:/Program Files (x86)/Steam/steamapps/common/FINAL FANTASY XIV - A Realm Reborn`

![InstallationLocationPicker](Set%20Up%20And%20Troubleshooting.assets/InstallationLocationPicker.png)

## 进入Gpose时黑色载入画面

您有可能在“装备”选项卡中为角色指定了“主武器”或“副手武器”无效的值。请确保对它们使用有效值，并在已经处于正常状态时尝试更改它们。

> 没有主武器就无法进入Gpose，但是副手可以是空的。

> 对于空的主副手，该值需要为0,0,0

![image-20191109181026867](Set%20Up%20And%20Troubleshooting.assets/MainAndOffhandWeapons.png)



## 加载角色配置文件时出错

当您加载字符配置文件并收到以下错误消息：

![ErrorLoadingAProfile](Set%20Up%20And%20Troubleshooting.assets/ErrorLoadingAProfile.png)

您没有正确保存配置文件。 按下工具右上角的“重新加载过程”按钮（1），再次保存配置文件（2）。 然后尝试再次加载它以确保已正确保存它（3）。

![image-20191109182731231](Set%20Up%20And%20Troubleshooting.assets/ReloadAndSaveProfile.png)

> 游戏客户端关闭后，您无法保存配置文件。