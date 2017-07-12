Welcome to the 3DMM_edges wiki!<br>
这里是可有可无的3DMM_edges中文维基，我只是把代码思路梳理一下而已！<br><br><br><br>



### Implementation
* ZR2BFM 先进行特征点（landmarks）检测，68个landmarks只选择其中53个。<br>
* FitSIngleSOP 根据1中得到的特征点优化shape parameter和R，t，s几个参数<br>
  - 对主成份矩阵、均值向量和标准差呀向量进行降维<br>
  - 迭代执行以下三步，直至最大迭代次数<br>
  - 根据landmarks估测SOP，即R，t，s，输入为landmarks在图片的像素坐标及对应的三维网格坐标<br>
  - 根据SOP优化shape parameter<br>
  - 更新shape，即更新landmarks的位置<br>
  - 以上三步是线性优化，最后再进行一次非线性优化<br>
* FitEdges 根据2中得到的三维网格landmarks和图片Canny边缘及图片landmarks优化shape parameter和R，t，s几个参数（_**Iterated Closest Edge Fitting**，**ICEF**_）<br>
  - FitSingleSOP，详细参见步骤2，输入的是landmarks对应点，根据shape parameter初始化shape<br>
  - 找出图像中的边缘像素<br>
  - 迭代执行以下步骤，直至最大迭代次数<br>
  - occludingBoundaryVertices 找出shape的边缘点，将这些点投影到图像平面<br>
  - knnsearch 找出与shape投影点对应的图像像素点<br>
  - 对边缘进行滤波<br>
  - FitSingleSOP 输入的是landmarks和edges的两组对应点<br>
  - 根据shape parameter更新shape<br>
* 最后进行全局优化，最小化Hard Edge Cost<br>
  - 找出图像边缘像素<br>
  - 重复执行以下四步，直至最大迭代重复次数或差值小于阈值<br>
  - 更新shape并找出shape的边缘点<br>
  - 将shape的边缘点投影到图像平面<br>
  - 找出shape边缘点对应的图像边缘像素，并进行滤波<br>
  - optimiseHardEdgeCost 最优化能量项 Hard Edge Cost<br>
  - 最后再执行一次optimiseHardEdgeCost，不限迭代次数，即直至能量收敛<br>