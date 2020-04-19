# 跨种族摆姿势

首先，如果您想摆姿势，请先单击以下按钮并保存，以保存其外观。 稍后您将需要它，所以不要忘记这样做！ 单击“保存外观”按钮（1），为其命名（2），然后单击“确定”按钮（3）进行确认。

![SaveOutfit](Cross-Race%20Posing.assets/SaveOutfit.png)

保存角色的外观后，请使用CMTools将角色更改为您要摆姿势的种族。 因此，举例来说，如果您想扮成女性猫魅做肥宅城中 Pole Dance 姿势，将您的角色换成女性猫魅。 这可以通过将种族更改为想要的种族（1），随机化外观直到获得想要的种族（2）或从“装备”选项卡中选择特定的“NPC外观”来完成（3）。 它们中的任何一种都取决于您的工作方式，如果您使用第一个选项，请确保选中种族旁边的框，您可能还需要更改其下面的种族和性别。

![ChangeRaceAndGender](Cross-Race%20Posing.assets/ChangeRaceAndGender.png)

然后摆姿势。 首先在主屏幕上选中“Idle Animation”旁边的框（1），使用“查看”按钮打开动画列表（2），然后选择所需的动画（3）。

![SelectPose](Cross-Race%20Posing.assets/SelectPose.png)

完成更改种族和为角色设置动画后，请停止在要构成的特定动画帧上进行操作（例如，我认为这两者都停在FFXIV或使用CMTools均可）：

![PoseFemale](Cross-Race%20Posing.assets/PoseFemale.png)

然后转到“姿势矩阵”选项卡。在这里，您有两种保存姿势的方法，既可以将姿势保存在工具中，也可以将其保存到文件中。 将其保存在工具中可让您轻松修改某些值或组合其他姿势，而将其保存到文件中可使您永久保持姿势并重新加载，即使关闭工具也是如此。

要将姿势保存在工具中，请单击每个选项卡上的每个保存按钮（1、2、3）（默认选项卡以及4,5,6）

![SavePose](Cross-Race%20Posing.assets/SavePose.png)

如果要将其保存到文件中，请转到“姿势矩阵”（1）中的“保存并加载”子菜单，单击“检测第三级骨骼”按钮（2），以确保正确保存了尾巴和发型，并且 最后单击“保存CMP文件”按钮（3）进行保存。 给它起一个有意义的名称并确认保存。

![SaveFile](Cross-Race%20Posing.assets/SaveFile.png)

现在，切换回您要摆姿势的种族，方法是选择保存位置旁边的“加载外观”按钮，然后从列表（1）中选择“加载所有角色”选项，然后选择保存的文件（2）。

![LoadOutift](Cross-Race%20Posing.assets/LoadOutift.png)

确保禁用您使用过的表情，将其重新设置为“3”是一个空闲的站立姿势，见（1）。然后单击“Actor Refresh”（角色刷新）按钮（2）重新加载您的正常外观。 当角色准备就绪时，输入“/gpose”并立即停止运动，`2'是其默认的快捷键。

![DisableEmote](Cross-Race%20Posing.assets/DisableEmote.png)

现在返回“ Posing Matrix”菜单，并加载您保存的姿势。 根据您的操作方式，加载方式会有所不同。 如果将姿势保存在CMTool中，则必须首先“启用编辑”（1），然后单击“检测第三级骨骼”按钮（2）。 然后在每个子菜单（当前菜单以及6,7,8）上单击每个加载按钮（如果没有保存姿势，它们将亮起，分别为3、4、5和灰色）。 最后，您可能需要打开和关闭“启用物理”（9）才能固定头发，尾巴或乳房。

![LoadSaved](Cross-Race%20Posing.assets/LoadSaved.png)

如果已保存到文件，则首先要“启用编辑”（1），然后转到“姿势矩阵”（2）中的“加载&保存”子菜单。 在那里，您将单击“加载CMP文件”按钮（3），然后选择已保存姿势的文件。 您可能需要单击“检测三次骨骼”按钮（4），然后打开和关闭“启用物理”（9），以固定头发，尾巴或乳房。

![LoadFile](Cross-Race%20Posing.assets/LoadFile.png)

就这样！ 您的角色应该使用其他种族的姿势，而不会进行任何正常的挤压或拉伸。 当前的过程并不完美，如果角色骨骼和骨骼之间存在巨大差异，则可能需要进行一些调整。 这是我的猫男在（1）摆姿势（2）之后的例子。

![PoseMale](Cross-Race%20Posing.assets/PoseMale.png)

为了进行比较，这里是使用此方法完成的姿势，以及使用“数据路径”选项对骨骼进行了直接覆盖，差异非常明显。 在这里，我展示了男肥的装死表情。 左侧为“数据路径”，右侧为“骨架编辑”。

![PoseMatrixAndDataPathComparison](Cross-Race%20Posing.assets/PoseMatrixAndDataPathComparison.png)

