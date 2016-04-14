#仔细看看DEMO  
![](https://nb7p7q.dm2302.livefilestore.com/y3mqcrJzqwkkxN0cptwwXK3T33C837Hss-hMzs9l-seJdQQ3IaYhTZrwk_rxqojIOfrJdhdXmnPFa2-HWA0WfES-UGkTGyZnWPp5bolajT7KmZaNOTN0mucGX9EqN0W0_g18Sg-CJ9yLLS8RkvaBWIz6FYGqTaCPU9SyG8a26jEznA?width=455&height=284&cropmode=none)  
这是我们进入图形管线主模块**之前**的最后一站。我将简要分析一下DEMO程序，相信能够帮助你快速理解Puresoft3D的API。  
  
"地球"DEMO是slo里的“test”vcproj。70%与API交互的程序写在“main()”函数里，所以你可以从那里开始看。下面的序列表总结了这个DEMO程序调用API的主要步骤。  
  
*（下面的代码有些是经过简化的。如果需要查看完整版本请直接“test”里的“puresoft.cpp”。）*  
  
```CPP
/*
创建和初始化位块传送器实例。
*/
PuresoftRenderer* ddrawRender = new PuresoftDDrawRenderer;

try
{
	ddrawRender->startup((uintptr_t)hWnd, W, H);
}
catch(...)
{
	MessageBoxW(hWnd, L"Failed to initialize DDraw device…", L"…", MB_OK);
	ddrawRender = NULL;
}

/*
初始化图形管线主模块。需要三个参数：
1.  窗口句柄。场景将被画到该窗口上。
2.  画场景的长和宽。（像素单位）
3.  位块传送器实例指针。
*/
PuresoftPipeline pipeline((uintptr_t)hWnd, W, H, ddrawRender);

/*
加载场景，包括读取mesh、纹理，和创建着色器。这一步真正的代码在SceneObject类及其子类里，我们
稍后再看它们。
*/
SceneObject root(pipeline, NULL);
Earth earth(pipeline, &root);
Cloud cloud(pipeline, &root);
Moon moon(pipeline, &root);
Skybox skybox(pipeline, &root);

/*
准备绘制阴影图。包括：
1.  创建光源视角的视图和投影矩阵。
2.  创建阴影图buffer。
3.  创建绘制阴影图的着色器。
*/
mat4 light1View, light1Proj, light1pv, light1pvb;
mcemaths_make_proj_perspective(light1Proj, 0.1f, 10.0f, (float)SHDW_W / SHDW_H, 2*PI*(30.0f/360.0f));
mcemaths_make_view_traditional(light1View, lightPos, vec4(), vec4(0, 1.0f, 0, 0));
mcemaths_transform_m4m4(light1pv, light1Proj, light1View);
mcemaths_transform_m4m4(light1pvb, bias, light1pv);
PURESOFTIMGBUFF32 shadowBuffer;
shadowBuffer.width = SHDW_W;
shadowBuffer.height = SHDW_H;
shadowBuffer.elemLen = 4; // 1 float
shadowBuffer.scanline = SHDW_W * 4;
shadowBuffer.pixels = NULL;
int texShadow = pipeline.createTexture(&shadowBuffer);

SceneObject::m_defaultShadowProgramme = pipeline.createProgramme(
	pipeline.addProcessor(new VertexProcesserDEF05), 
	pipeline.addProcessor(new InterpolationProcessorDEF05), 
	pipeline.addProcessor(new FragmentProcessorDEF05));

/*
渲染循环从这里开始。
*/
while (true)
{
	/* 首先让所有场景物体计算各自的模型->世界空间变换矩阵 */
	root.update((float)highTimer.span() / 1000.0f, rootTransform);

	/* 然后绘制阴影图：
	设置光源视角的视图和投影矩阵，将默认深度缓存设置为阴影图buffer，
	设置忽略场景物体自己的着色器（使用阴影着色器），并绘制场景 */
	pipeline.setUniform(0, light1Proj, sizeof(light1Proj.elem));
	pipeline.setUniform(1, light1View, sizeof(light1View.elem));
	pipeline.setUniform(3, light1pv, sizeof(light1pv.elem));
	pipeline.setDepth(texShadow);
	pipeline.clearDepth();
	pipeline.setViewport(SHDW_W, SHDW_H);
	SceneObject::m_useShadowProgramme = true;

	earth.draw(pipeline);
	cloud.draw(pipeline);
	moon.draw(pipeline);

	/* 第三绘制真正场景：
	设置摄像机的视图和投影矩阵，恢复默认深度缓存，
	设置使用场景物体自己的着色器，并再次绘制场景 */
	pipeline.setUniform(0, proj, sizeof(proj.elem));
	pipeline.setUniform(1, view, sizeof(view.elem));
	pipeline.setUniform(3, proj_view, sizeof(proj_view.elem));
	pipeline.setDepth();
	pipeline.clearDepth();
	pipeline.setViewport(W, H);
	SceneObject::m_useShadowProgramme = false;
	SceneObject::m_shadowMaps[0] = texShadow;
	mcemaths_mat4cpy(SceneObject::m_shadowPVs[0], light1pvb);

	skybox.draw(pipeline);
	earth.draw(pipeline);
	cloud.draw(pipeline);
	moon.draw(pipeline);

	/* 最后翻转前后渲染目标。刚才使用的渲染目标被送往位块传送器，
	另一个渲染目标被设置为下一趟渲染使用 */
	pipeline.swapBuffers();
}
```  
  
最后我们再重复说一遍三种着色器的输入、输出，以及作用。  
  
| 着色器       | 输入                          | 输出                                         | 作用                                                                        |
|--------------|-------------------------------|----------------------------------------------|-----------------------------------------------------------------------------|
| 顶点着色器   | VBOs                          | 剪裁空间的顶点坐标                           | 类似于OpenGL的vertex shader                                                 |
|              |                               | 顶点的其他属性数据                           |                                                                             |
| 插值“着色器” | 插值参数                      | 插值结果                                     | 辅助框架完成线性插值                                                        |
| 片元着色器   | 插值获得的片元的属性          | 片元颜色（或者用户自定义输出数据）           | 类似于OpenGL的fragment shader                                               |
  
关于Puresoft3D的着色器的更多细节请继续阅读WIKI或者查阅API手册文档。  
  
[返回“我们开始吧”](https://github.com/CallMeZhou/Puresoft3D/wiki/letssetoff-in-Chinese)  
[返回总目录](https://github.com/CallMeZhou/Puresoft3D/wiki/Home-in-Chinese)
