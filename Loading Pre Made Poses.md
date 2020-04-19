随着新版本的CMTool的出现，可以保存和加载Posing Matrix姿势。 本指南将尝试说明如何将它们加载到您的游戏中。

## 设定

如果您还没有摆姿势，或者已经重新安装了CMTool，则必须在“我的文档”文件夹中为它们创建一个文件夹。 默认路径如下: `C:\Users\ {USERNAME} \Documents\CMTool\Matrix Saves` 其中用{USERNAME}替代PC的用户名, 而 **CMTool\Matrix Saves** 是一个CMTool用来保存姿势的文件夹。

> **如果“Matrix Saves”文件夹不存在，则需要您自己创建。** 您也可以打开CMTool并保存姿势，其将为您自动创建该文件夹。

您可以在工具的“自定义”标签中更改保存位置，但通常无需更改默认保存文件夹。

当您拥有该文件夹时，可以将姿势文件放在其中，它们具有`cmp`扩展名，请参见下文。 您可以从我们的Discord服务器或从中获取姿势[XIV Mod Archive](https://www.xivmodarchive.com/search/advanced/?sortby=time_posted&sortorder=desc&type=11).

![SaveLocation](Loading%20Pre-Made%20Poses.assets/SaveLocation.png)

## 加载姿势

首先，将您的角色大致定位在您想要他们摆姿势的区域，然后在游戏中启用GPose模式并通过按“2”或使用游戏中菜单冻结它们。

然后打开CMTool，转到“Posing Matrix”选项卡，然后从左侧打开“Save & Load”子菜单。 现在切换“Enable Editing”选项（1）。 然后单击“Load CMP File”按钮（2）。

![SetupAndLoad](Loading%20Pre-Made%20Poses.assets/SetupAndLoad.png)

选择姿势（1），然后将其打开（2）。

![LoadScreen](Loading%20Pre-Made%20Poses.assets/LoadScreen.png)

在那里，您的角色现在正在使用预制的姿势。图为改变前后的图像。

![SimpleLoad](Loading%20Pre-Made%20Poses.assets/SimpleLoad.png)

> 如果您的角色的发型很快炸了，则启用并禁用物理（在“启用编辑”按钮下方）会解决该问题。

## 进阶载入

通常，面部/头部姿势在不同种族和性别的角色之间转移很差，因为固定面部非常繁琐，您可以通过不从姿势中加载头部骨骼来避免这种情况。

为此，您需要首先按照自己的意愿摆姿势，使用游戏内菜单或参考 [[基本姿势 | Basic Posing]] 有关如何摆姿势的信息的指南。 当您感到满意时，冻结角色并再次打开CMTool。

在“Posing Matrix”的“保存和加载”选项卡中，单击“高级加载”子菜单（1）下的“全选”按钮。 然后取消选择“Head”（头）（2）选项，然后单击“Advanced Load CMP File”（高级加载CMP文件）（3）。 与以前一样选择姿势。

![AdvancedAutism](Loading%20Pre-Made%20Poses.assets/AdvancedAutism.png)

现在，您已经加载了一部分姿势而头部没有变形，可以简单地比较加载姿势前后的姿势。 可能需要对脖子进行一些细微的改动才能使其看起来自然。

![LoadWithoutHead](Loading%20Pre-Made%20Poses.assets/LoadWithoutHead.png)

## 移动和旋转角色

您可能需要移动或旋转角色以将其固定到位，为简单起见，这里简要回顾一下其完成方式。

在“角色数据”菜单中，您可以使用提供的位置选项（1）举起和移动角色。 为了旋转角色，请使用旋转立方体（2）或其下方的旋转滑块（**单击“冻结旋转”按钮以启用旋转滑块**）。

![MoveAndRotate](Loading%20Pre-Made%20Poses.assets/MoveAndRotate.png)

![MoveActor](Loading%20Pre-Made%20Poses.assets/MoveActor.png)