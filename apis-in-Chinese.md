#APIs  
Puresoft3D的API就是10个类，以及它们的共有成员函数。客户程序会用到的API，90%在PuresoftPipeline“主模块”类里，所以你可以先快速浏览一下这个类的共有成员函数。实际上，只要你熟悉OpenGL的API，我估计你就能够一眼便知道大部分函数的作用。如果你需要更详细的API解释，请查看API手册文档。  
  
下表罗列了所有作为API的类：  
  
| 分类                 | 类名                               | 作用                                                                                                            |
|----------------------|------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| 主模块类             | PuresoftPipeline                   | 主模块类，提供所有与draw-call直接相关的函数。                                                                   |
| 其他API类            | PuresoftVBO                        | 顶点属性数据buffer类，类似OpenGL的VBO。                                                                         |
|                      | PuresoftVAO                        | 顶点属性数据buffer类的集合类，类似OpenGL的VAO。                                                                 |
|                      | PuresoftFBO                        | 二维图像buffer类。主要用于渲染目标，类似于OpenGL的FBO。但在这里纹理对象也借用了这个类。                         |
|                      | PuresoftVertexProcessor            | 顶点着色器的基类。                                                                                              |
|                      | PuresoftInterpolationProcessor     | 插值“着色器”的基类。                                                                                            |
|                      | FragmentProcessorOutput            | 片元着色器程序用于读写渲染目标的适配器类。                                                                      |
|                      | PuresoftFragmentProcessor          | 片元着色器的基类。                                                                                              |
|                      | PuresoftDDrawRenderer              | 现成的基于DirectDRAW的位块传送类，用于把渲染目标buffer送到屏幕上。                                              |
|                      | PuresoftDefaultPictureLoader       | 基于Gdiplus的图片读取辅助类。帮助加载纹理图片。                                                                 |
  
  
[返回“我们开始吧”](https://github.com/CallMeZhou/Puresoft3D/wiki/letssetoff-in-Chinese)  
[返回总目录](https://github.com/CallMeZhou/Puresoft3D/wiki/Home-in-Chinese)
