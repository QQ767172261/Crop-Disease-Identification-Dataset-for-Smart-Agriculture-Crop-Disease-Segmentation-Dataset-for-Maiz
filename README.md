# 作物病害分割数据集深度分析
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9a48d8fca30645bc973b2ad5018026ac.png)
# 类别

```
Classes (11) 类别（11）
Corn Common Rust
玉米普通锈病
Corn Gray Leaf Spot
玉米灰斑病
Corn Healthy
健康玉米
Corn Leaf Blight
玉米叶枯病
Potato Early Blight
马铃薯早疫病
Potato Healthy
健康马铃薯
Potato Late Blight
马铃薯晚疫病
Rice Brown Spot
水稻褐条斑病
Rice Healthy
水稻健康
Rice Leaf Blast
稻叶瘟
Rice Sheath Blight
水稻纹枯病
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4e9b1978121849bfa8fd9b5840ed67ef.png)
### 作物病害分割数据集核心价值表

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/168e773505644443997353ce00985bb3.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5a0c61ba67bf4df2a2ca137755b8f37b.png)


| 维度          | 具体内容                                                                                              |
| ----------- | ------------------------------------------------------------------------------------------------- |
| **数据集类别**   | 覆盖 3 大作物 11 类状态，包含玉米（普通锈病、灰斑病、叶枯病、健康）、马铃薯（早疫病、晚疫病、健康）、水稻（褐条斑病、叶瘟、纹枯病、健康）                          |
| **数据总量**    | 含 4696 张标注图像，可支撑实例分割类模型的完整训练与验证                                                                   |
| **数据集格式种类** | 适配实例分割任务的专业标注格式，能直接对接主流深度学习框架的输入需求                                                                |
| **核心应用价值**  | 1. 赋能田间作物病害智能识别系统开发，实现病害的精准定位与分类；2. 搭建作物健康监测模型，为智慧农业的病虫害早预警提供数据底座；3. 助力农业植保算法迭代，降低人工巡检成本，提升病害防治效率 |

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/492b86a996e942659e33fffdd99e9a06.png)
### 数据三要素简要概述

从基础数据属性来看，该数据集在**类别**上实现了玉米、马铃薯、水稻三大主粮作物的全覆盖，既包含病害类型也纳入健康样本，形成完整的作物生长状态分类体系；
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ddb8db7477174005a60bfff17aef8012.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4d627e29ebc74222b08d8ecacf6e46af.png)

**数量**上 4696 张标注图像的规模，足以满足深度学习模型对样本多样性和数量的基本要求；
**分辨率**方面，所有图像均适配田间病害识别的实际场景，可清晰呈现叶片病害的纹理、斑痕等关键特征，为模型提取有效病害特征提供了扎实的数据基础。
