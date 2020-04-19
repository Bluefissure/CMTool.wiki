改变角色身体的方法有很多种，就像改变一些小特征一样简单，而改变种族，性别甚至是身体模型则更复杂。 让我们从简单的东西开始。

## 改变身体特征

首先，最好在进行任何更改之前保存当前角色的外观，这样您就可以轻松恢复到原始外观，而不会出现任何问题。 备份角色模型也很有用，因为某些更高级的技术要求您在返回原始外观之前先转换为其他种族和模型。

因此，要开始单击“保存外观”按钮（1），然后输入保存名称（2）。 完成后，按“确定”（3）保存。

![SavingAppearance](Changing%20The%20Actors%20Body.assets/SavingAppearance.png)

现在我们已经备份了您的角色。 这是我们进行任何更改之前我的角色的样子：

![StartingLook](Changing%20The%20Actors%20Body.assets/StartingLook.png)

现在我们可以更改某些功能，每个功能的过程都相同。 例如，让我们改变肤色。 单击“肤色”输入（1）旁边的“查看”按钮。 然后从侧面显示的菜单中选择一种颜色（2），然后单击“ Actor Refresh”（角色刷新）（3）。

如果您希望更好地保留更改，例如更改位置或进入Gpose模式时，请确保选中更改值旁边的复选框。 在某些情况下，您不需要这样做，但在其他情况下，则需要这样做。 只需确保在选择其他角色之前取消选中每个复选框即可。 主工具栏中的“全部解冻”非常有用。

![ChangingSkintone](Changing%20The%20Actors%20Body.assets/ChangingSkintone.png)

现在，我将角色的皮肤颜色更改为其他颜色，如果愿意，还可以修改其他值，这只是一个简单的示例。

![ChangedSkin](Changing%20The%20Actors%20Body.assets/ChangedSkin.png)

您也可以单击该子菜单底部的“随机外观”按钮，以获得完全随机的角色。

## 改变身体模型

在某些情况下，例如特定表情，您需要更改角色的模型类型才能使其正常工作。 假设您希望角色扮演一个摆放着饮料的金蝶女服务员。

您需要通过以下方法来更改模型类型：首先选中其旁边的复选框（1），通过单击具有相同名称的按钮（2）打开“模型列表”，然后选择993 Generic Person模型（3）。

> 请注意，我在这里使用女性猫魅族的身体。 此特定动画仅适用于女性人族和猫魅族。 参见  [[跨种族摆姿势 | Cross-Race Posing]] ，以获取有关如何将其转移到其他性别/种族的教程。

![ChangingModelToGeneric](Changing%20The%20Actors%20Body.assets/ChangingModelToGeneric.png)

现在转到“设备”选项卡并检查“主手”和“副手”（1）。 对于“主手”，您可以打开“道具视图”（2），然后选择“Serving Tray with Glasses”道具（3）。 对于“副手”，只需为所有值（4）输入0。 最后点击“角色刷新”以重新加载模型（5）。

![AddingProps](Changing%20The%20Actors%20Body.assets/AddingProps.png)

现在，我们为“兔女郎”摆了一个可爱的姿势，当然其他衣服也可以使用。

![FemaleBartender](Changing%20The%20Actors%20Body.assets/FemaleBartender.png)

***更改人体模型类型时请格外小心。 很容易导致角色破损甚至使游戏崩溃。*** 如果发生这种情况，请关闭CMTool并尝试将其传送到当前位置之外，但是在这种情况下，建议关闭游戏 。

## 怪物摆姿势

虽然某些野兽部落拥有自己独特的武器，但大多数早期的兽人都可以回收普通武器。 并非所有种族都能使用所有武器，因为它们的动画不存在。 大多数表情不适用于怪物角色，尽管少数表情（例如Hand Over）可以。 虽然我想添加CMTool可用的所有兼容表情的列表，但我自己想解决的太多了。 谈到emotes， **使用GPOSE时要格外小心。** 我尚未完全弄清楚触发它的原因，但有时您会陷入无尽的载入画面中，在虚幻世界和gpose之间转换。 您必须退出游戏才能逃脱游戏。 更重要的一点是，您可以根据需要混合和搭配零件来自定义！ 尽管尝试吧！

让我们从简单的事情开始。 我今天感觉有点笨拙，所以让我们这样做。 选中“语音类型”和“模型类型”框，并将它们设置为所需的值（2）。

![ChangingModelToMoogle](Changing%20The%20Actors%20Body.assets/ChangingModelToMoogle.png)

设置“主手”，“副手”，“头部”，“身体”，“手”，“腿”和“脚”的值（1）。 最后点击“角色刷新”按钮。

![ChangingEquipmentToMoogle](Changing%20The%20Actors%20Body.assets/ChangingEquipmentToMoogle.png)

歪？库啵！

![KUPO](Changing%20The%20Actors%20Body.assets/KUPO.png)

现在您可能会问我如何知道如何更改莫古力的语音和装备值。 每个野兽都有其正常使用所需的装备和声音的特定值。 图表可以在这里找到：  [Google Drive Link](https://docs.google.com/spreadsheets/d/1vS47II_pI7P9UVLO3lWdlktMLNk6L87UyHD2XBD0mFI/edit#gid=0), 或者: [BeastValues](Changing%20The%20Actors%20Body.assets/BeastValues.pdf)

