# Paper Reading

## GraFrank - Snapchat www21 paper
[Graph Neural Networks for Friend Ranking in Large-scale Social Platforms](https://nshah.net/publications/GrafRank.WWW.21.pdf)  
refer: https://zhuanlan.zhihu.com/p/360465329


### Summary
GraFrank employs **modality-specifc neighbor aggregators** and **cross-modality attentions** to learn multi-faceted user representations.  
modality-sepcific neighbor aggregation用于在聚合邻居信息时对不同模态分别聚合邻居信息，和cross-modality attention layer用于在组合时模态特征时增加attention机制。  
Loss function选择为[hinge loss](https://zhida.zhihu.com/search?content_id=168232724&content_type=Article&match_order=1&q=hinge+loss&zhida_source=entity)，通过最大化正负样本对triplet的margin训练得到模型参数。  
最后，模型通过两个阶段来训练和评估：用户召回（从全量池子里召回100个用户）和精排（精挑细选10个可能好友推荐给用户）。这里由于两个阶段对模型准确度的要求不同，模型会先用随机负采样在用户召回阶段训练一遍，再在精排阶段选取hard negatives（3-4阶邻居）来作为负采样进一步训练模型。  
  
* Personal opinion: 所谓的modal就是简单的区分Profile/Content/Activity，并非狭义上的不同体裁。建模过程中对四个模态每个单独学习了一个attention，而非将他们简单concat成一个向量统一学习。  


#### Graph
<img width="936" height="567" alt="image" src="https://github.com/user-attachments/assets/4b2728a0-93a9-4052-833a-5e0f38bce6fb" />
  
Node:  
* Profile attributes，即用户的基础画像，例如年龄、性别、地点、语言等等  
* Content interests，指用于描述用户在平台上喜欢交互的内容的[特征向量](https://zhida.zhihu.com/search?content_id=168232724&content_type=Article&match_order=1&q=%E7%89%B9%E5%BE%81%E5%90%91%E9%87%8F&zhida_source=entity)（比如他喜欢看的stories主题，应该是提前训练好的）
* Friending activity，即交友倾向，指用户累计收发过的好友请求，观看好友推荐的次数（天级，月级累加）等等信息  
* Engagement activity，即在app内的参与行为，例如使用聊天的频率等等  
[特征组合](https://zhida.zhihu.com/search?content_id=168232724&content_type=Article&match_order=1&q=%E7%89%B9%E5%BE%81%E7%BB%84%E5%90%88&zhida_source=entity)：由于图谱需要学习新增的好友请求，因此需要做成continous-time dynamic graph动态图来学习不同snapshots的图谱的变化。这里训练集7天，评估集4天，训练时提取每天特征后concat得到七天连续特征。  
  
Edge:  
表征用户之间的连接程度。link的特征分为两类，直接联系（conversations）即好友间收发消息的统计，和间接联系比如回复了好友的视频动态等。这些边的信息同样也会以不同时间窗口进行累计，共6维。
  
<img width="1440" height="542" alt="image" src="https://github.com/user-attachments/assets/00f9e34e-defe-4cf9-8952-06f886077507" />


#### Evaluation
<img width="1498" height="454" alt="image" src="https://github.com/user-attachments/assets/37ad76b2-386e-4339-ae87-042d23299a49" />
