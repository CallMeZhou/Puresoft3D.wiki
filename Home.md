#PURESOFT3D
---
ZHOU (chzhoubj@cn.ibm.com)  
##What IS IT  
Puresoft3D is a software 3D graphics renderer. It imitates the way modern GPU works, including the OpenGL style API design as well as the so called programmable graphics pipeline structure.  
  
It runs totally on CPU. Under the help of SSE/SSE2 instructions and multicore processor, it renders 3D scene containing some ten thousands of vertices in frame rate of no lower than 10 ~ 15 f/s. Besides, it can also handle some common and useful 3D graphics effects. For a list of features, take a glance at below screenshots and go through the following features list.  
  
![](https://bxxlqa.dm2302.livefilestore.com/y3mIOuENxR4EnZXbQT2eIR2U9lsGP0hfLnFk5_5vznBIdh_1R5eHLUMmfGBEElgCeoCP97HKWVBOi9KgOI0gTOfDUDcN3yvtjhWkTO3o1ITyU8yPbjbvgAWHFlIqb8m1Q10IbJdUk1k_TfHy_Lzyht8_A/image002.jpg?download&psid=1)
![](https://bxxlqa.dm2302.livefilestore.com/y3mYx4RDWskkcMhuy1aQmVoIGa8dcD2jA2RBZ2IlepuFDB2mfKsK8dDgwZVEzA3Ld1RqoH_U10akrQLxB67Ee6bSrhmPGDRvGbLngUE58rfmHsMbZ-FGw8wFFpTmL91XZVs6yWgoIAqT89HGsuxfaJ27A/image004.jpg?download&psid=1)  
  
Here is a list of features that Puresoft3D implements or is able to implement. ‘Being able’ means it can do it as long as certain ‘processor programme’ is designed. Like modern GPU using shaders to do special effects, Puresoft3D does not implement all effects on framework level either, instead, it uses ‘processor programme’ to do the work GPU shader programme does.  
  
|Category              | Feature                                                      |Implemente     |
|:--------------------:|--------------------------------------------------------------|---------------|
|  Framework features  | Vertex/Fragment processor programme and Uniforms             | yes           |
|                      | Rasterization                                                | yes           |
|                      | Interpolation                                                | yes           |
|                      | Bit Blitter                                                  | yes           |
|                      | VAO / VBO                                                    | yes           |
|                      | FBO                                                          | yes           |
|                      | 2D Texture and sampler                                       | yes           |
|                      | Cube texture and sampler                                     | yes           |
|                      | Projection sampler with PCF                                  | yes           |
|                      | Parallel fragment processing                                 | yes           |
|                      | Parallel vertex processing ?                                 | no            |
|                      | Alpha blending ??                                            | no            |
|                      | Polygon clipping                                             | planned       |
|                      | Post processing support                                      | planned       |
|  Shader abilities    | Real-time Phong lighting                                     | yes           |
|                      | texture / multi-texture blending                             | yes           |
|                      | Bump mapping                                                 | yes           |
|                      | Skybox mapping                                               | yes           |
|                      | Shadow mapping                                               | yes           |
|                      | Environment reflection mapping ???                           | no            |
|                      | Volume shadow ???                                            | no            |
|                      | Deferred rendering ???                                       | no            |
|                      | AA (depend on post processing support)                       | planned       |
|                      | Focus and depth of field (depend on post processing support) | planned       |
|                      | Bloom (depend on post processing support)                    | planned       |
|  Misc. features      | Complex scene management                                     | planned       |
|                      | FBX support (probably requires a complicated converter)      | planned       |
? *Because I do not have a multi-way XEON system to test it even if I implement it.*  
?? *Puresoft3D’s fragment processor can both read and write frame buffer during processing, so actually it can do alpha blending but just a bit more inconvenient. The cloud surface in the left screenshot above is implemented by alpha blending.*  
??? *Not quite feasible on CPU as the throughput of the main memory is too low.*  
  
##WHY DO IT  
It is obviously not a project of commercial intension. I do it neither for money, nor for real life problems, as we have powerful GPUs and we all can afford them. But just like what Fletcher said in Whiplash, “do not worry about what the other guys are thinking, you are here for a reason, have fun.” I build this project due to personal interest about 3D graphics technologies.  
  
Actually, besides having fun, I really learned numerous things about computer graphics, some of which is tough and mathematics intensive. I also experienced several advanced programming technologies, including but not limited to parallel computing and SIMD instructions. Playing with them is painful and amazing.  
  
When writing those test shaders, which I call ‘processor programme’ in Puresoft3D, it turns out to be much easier to write and debug shader programme on CPU side, no matter how complicated it is.  This is not a surprise as the processor programme in Puresoft3D is also written in C/C++ and debugged with the same local debugger that you are most familiar with. I guess maybe this is a tiny advantage of this project --- you can quickly test any graphics theories and ideas here. You can break and step-in the shader programme wherever you want and check whatever variables/buffers you want to check. After getting it work here, you can translate it to any other shading language for any other hardware without much pain, as far as I know, most shading languages are C-like, aren’t they?  
  
##WHERE TO START  
If you are interested taking a tour in Puresoft3D, you may want to have a good starting point and an optimised routine for your journey. Well, here they are.  
  
Firstly, be sure to be very familiar with GLSL and OpenGL 2.0+ indirect mode APIs, because most Puresoft3D APIs are inherited from a subset of it, though most of them are notably simplified.  
  
Secondly, spend a little time on Puresoft3D APIs before proceeding. Although you would probably never use them in your own life, but understanding it helps you understand the demonstration programme, which in turn helps you understand the core module.  
  
After the APIs, you could open the demonstration programme and confirm your understanding and guessing about the APIs by seeing how they are used and what outcome they produce. It would be helpful to set break points, watch variables, and change some parameter to see what difference it makes.
  
The last thing to do in your journey is to go into the core module. I would suggest you ignore all other APIs and directly enter PuresoftPipeline::drawVAO() where the draw-call starts. For more details about the complete procedure of a draw-call, please go on reading.  
  
##LET'S SET OFF  
###THE OVERVIEW DIAGRAM  
Puresoft3D’s system structure is very straight forward, so system diagram and class diagram do not seem to make much sense for this project. How about a pipeline diagram?  
  
![](https://bxxlqa.dm2302.livefilestore.com/y3mg6pqOb5hpMgmi1mQsDNnREWMSKdbYbLeLNUqJzp2T4OVnbc5ALeveKJMk5dXQ6di9Q6MMxgUgqWeGSyG3ctr2SN7RNk0dCFCzTukiNm6vazHWw9O1-YN4eV7bxpCJQIS8omA3ekT-w_YZf3SYbBneQ/image005.png?download&psid=1)  
  
This is a very simple graphics pipeline, much simpler than those modern graphics APIs and GPUs, so I will skip those commonsense and only explain something special in this project.  
  
###INTERPOLATION PROCESSOR  
The first special thing is the interpolation processor (again, ‘processor’ here means shader). OpenGL has vertex, geometry and fragment shader, but it does not have interpolation shader, because it has its own GLSL compiler and it can automatically generate interpolation codes based on the ‘out’ declarations in the vertex shader. However, because making a shader language compiler does not make sense to my project at least for now, I have to let processor developers write parts of interpolation code on their own. If you are not clear of what I mean, let me give you an example.  

Suppose we have a vertex processor that takes a vertex as input and gives two output: a clip space vertex position, and a vertex colour data, usually 4 floats, right? Now, we call the ‘clip space vertex position’ ‘standard output’, because every vertex processor outputs it. However, we have to call the ‘vertex colour data’ ‘user data’, meaning that the pipeline does not know the purpose, size, and structure of the data, only the processor’s author knows it. On the other hand, the pipeline cannot assume vertex processors outputs colour data --- a vertex processor would output anything but it is impossible for the pipeline to guess. So to interpolate everything output from the vertex processor, the pipeline has to leave some work for the processor’s author. This is what the interpolation processor does. More details about how to write Puresoft3D processor programme can be found in API readme document.  
  
###THREAD MODEL  
Another thing worth mention here is the threads. As illustrated in the above diagram, there are multiple fragment processing threads but only one vertex processing thread. Actually the vertex processing is in the caller’s thread. The reason for this is probably much simpler than you would guess --- my poor developing environment only has 4 CPU cores installed, one obvious choice is to give 2 threads to vertex processing and 2 for fragment. But this fair play is not as fair as it looks like, as in most cases fragment processing is much heavier than vertex. One of the reasons is that memory throughput is much lower on CPU side than GPU, which is specially designed to fit for graphics work --- intensive buffer reading and writing. But unfortunately, both texture sampling (reading) and frame buffer writing is in fragment processing stage, which makes fragment processing almost always slower than vertex. So finally my design is to give only one thread to vertex processing and except that, leave as many threads as possible for fragment processing.  
  
###THE APIs  
Puresoft3D’s APIs are 10 classes, and their public member functions. 90% of the API functions a client programme will call are in the class PuresoftPipeline, which is the ‘core module’ mentioned several times above. You can quickly go through the declarations of the public member functions first. Actually I guess you could understand most of them at the first glance without any further explanation, as long as you are enough familiar with the indirect mode OpenGL APIs. But if you want explanation of any certain API, you can find it in API readme document.  
  
Besides the core module, there are some other classes exposed to the client programme as part of the API. The following table listed all the classes as APIs.  
  
| Category             | Class Purpose                      |                                                                                                                 |
|----------------------|------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Core module class    | PuresoftPipeline                   | Core module. Implements all draw-call related APIs.                                                             |
| Other public classes | PuresoftVBO                        | Data buffer for vertex attributes. Represents OpenGL’s VBO.                                                     |
|                      | PuresoftVAO                        | Collection of a bunch of PuresoftVBOs. Represents OpenGL’s VAO.                                                 |
|                      | PuresoftFBO                        | Frame buffer. In Puresoft3D, frame buffer is used as render target as well as texture. Similar to OpenGL’s FBO. |
|                      | PuresoftVertexProcessor ?          | Vertex processor base class. Similar to OpenGL’s vertex shader.                                                 |
|                      | PuresoftInterpolationProcessor ?   | Interpolation processor base class. We will talk about its details later.                                       |
|                      | FragmentProcessorOutput            | Interface that receives output from fragment processor.                                                         |
|                      | PuresoftFragmentProcessor ?        | Fragment processor base class. Similar to OpenGL’s fragment shader.                                             |
|                      | PuresoftDDrawRenderer              | An out of box blitter class using DirectDRAW to accelerate.                                                     |
|                      | PuresoftDefaultPictureLoader       | Helper class to facilitate texture loading. It uses Gdiplus.                                                    |
? *These three base classes are interface classes for the client programme to implement.*  
  
###A CLOSER LOOK AT THE DEMO  
![](https://bxxlqa.dm2302.livefilestore.com/y3mmraR-dFl5dlhEjps9XzABkKlRKLwoAx7Mr9mY_vyFwxefVt9-m5bO3nhzg3_T0roih83bkrBd-x1ZDQWispB85-PR2Z67yX226HHgc-_6vq9PntQ7O47SQQsngA38bHOY-fBuHLaVIkacpe6qMkTBA/image002.jpg?download&psid=1)  
This is the last stop before entering the software pipeline. I will briefly analyse a demonstration programme, through which I am sure that you will understand the APIs easily and quickly.  
  
The ‘earth’ demo is called ‘test’ in the VS solution. 70% of the code interacting with the APIs is in the ‘main()’ function, so you can start from there. The following sequence tables summaries the main steps about how the demo calls the APIs.  
  
*(The code snippet in the table below is simplified. For a complete version, you can open the source code.)*  
  
```CPP
/*
Create and initialize the DirectDraw based blitter, and use it to initialize the core 
module. The core module only needs 3 things to start working, they are:
1.	The handle of the window where your scene will be drawn.
2.	The width and height of the area on the window will be drawn.
3.	The blitter the core module will use to transfer the content in frame buffer 
        onto screen.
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

PuresoftPipeline pipeline((uintptr_t)hWnd, W, H, ddrawRender);

/*
Prepare the scene, including loading meshes, textures, and creating processor programme 
instances. For this step, the real code is wrapped in the class SceneObject, and its derives.
We will show them in the next table.
*/
SceneObject root(pipeline, NULL);
Earth earth(pipeline, &root);
Cloud cloud(pipeline, &root);
Moon moon(pipeline, &root);
Skybox skybox(pipeline, &root);

/*
Preparation for drawing shadow map include:
Creating view and projection matrices for the light source’s viewpoint.
Creating a texture as the shadow map.
Creating dedicated processors for shadow map drawing.
(Please ignore the mcemaths_xxx functions for now as they are not important at this moment)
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
The rendering loop begins here.
Firstly, let the scene objects calculate their model space to world space transform 
matrices.
*/
while (true)
{
	// update objects' positions
	root.update((float)highTimer.span() / 1000.0f, rootTransform);

/*
Secondly, draw shadow map.
Apply view and projection matrices representing the light source’s viewpoint, and 
then issue draw-call.
*/
	// create shadow map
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

/*
Thirdly, draw real scene.
Apply view and projection matrices representing the observer’s viewpoint, and then 
issue the second draw-call.

There is one more important step here. Do you see the last statement in the rendering 
loop? It calls the swapBuffers() function to show the scene content created by the above 
steps onto screen. This function swaps the front and back buffers, wait for the blitter 
to finish the previous blitting and give it the front buffer for the next blitting. 
While the new blitting starts off, the function returns immediately so that the next scene 
drawing can run simultaneously.
*/
	// draw scene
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

	pipeline.swapBuffers();
}
```
  
One last thing we have not mentioned yet is the processor programme (similar to shaders in OpenGL). There are 3 types of them, and they are listed below.  
  
|Processor programme     | Input                          | Output                                         | Purpose                                                                        |
|------------------------|--------------------------------|------------------------------------------------|--------------------------------------------------------------------------------|
|Vertex Processor        | VBOs                           | Vertex in clip space                           | Similar to GPU’s vertex shader                                                 |
|                        |                                | Vertex attributes                              |                                                                                |
|Interpolation Processor | Vertex in clip space           | Interpolated depth and vertex attributes       | Complete interpolation by applying interpolation factors to vertex attributes  |
|                        | Vertex attributes              |                                                |                                                                                |
|                        | Interpolation factors          |                                                |                                                                                |
|Fragment Processor      | Interpolated vertex attributes | Fragment colour (or other user-defined output) | Similar to GPU’s fragment shader                                               |
  
More details about how to write Puresoft3D processor programme can be found in API readme document.  
  
###THE PIPELINE  
I will just analyse some key parts of this software graphics pipeline in this section and leave other trivial things for you to read the source code on demand.  
  
####POLYGON CLIPPING AND BACK FACE CULLING  
It is a shame. Puresoft3D does not have a polygon clipper.  I did not realize I do need a polygon clipper until, days ago, I implemented camera-moving in a demo programme. When camera got very close to a silly small sphere, the damn ball suddenly became a huge monster like a transformer. I spent quite a lot of time on investigating the issue, finally I figured out that, when one or more vertices moves to ‘the back’ of the top point of the projection frustum, the projection matrix, together with the perspective division, would probably make wrong calculation result. If a triangle stands across that top point, after projection, parts of it would still be inside the frustum. But due to the wrong projection position(s) of its out-side-of-frustum vertex(ices), the triangle part standing inside the frustum would be in wrong shape. So only the depth removal mechanism cannot save me from such case, I do need a polygon clipper.  
  
It is too late for me to implement it prior to the planned publish date of this project, so I have to put this function in the wish list. In the current code, I just simply throw a triangle away as long as one of its three vertices is found outside the frustum. In most scene where triangles are usually tiny, this approach seems suffice. Yet I know that if I move camera towards a giant triangle, the triangle will disappear at wrong time.  
  
The poor ‘clipping’ code currently used is like below.  
  
```CPP
// vertex transformation
if(!processVertices(vaoObj->getVBOs(), m_vertOutput, . . .))
{
	// done with all vertices
	break;
}

// cull back-face
if((m_behavior & BEHAVIOR_FACE_CULLING) 
    && isBackFace(m_vertOutput[0].position, m_vertOutput[1].position, m_vertOutput[2].position))
{
	continue;
}

// an arbitrary polygon clipper 
if(m_vertOutput[0].position[2] < -1.0f || m_vertOutput[0].position[2] > 1.0f)
	continue;
if(m_vertOutput[1].position[2] < -1.0f || m_vertOutput[1].position[2] > 1.0f)
	continue;
if(m_vertOutput[2].position[2] < -1.0f || m_vertOutput[2].position[2] > 1.0f)
	continue;
```
  
I know checking z toward (-1, 1) makes it even more silly, because the check should better happen before perspective division, right? But just leave it here until I implement real clipper some day. Checking z towards (-w, w) prior to perspective division will not make it less silly I guess.  
  
Well, the following is my back face detection code. Not optimised but intuitive.  
  
```CPP
bool PuresoftPipeline::isBackFace(float* vert0, float* vert1, float* vert2)
{
	// determine back face in naive way :-(
	__declspec(align(16)) float vec0[4], vec1[4], cross[4], test[4] = {0, 0, 1.0f, 0};
	mcemaths_sub_3_4(vec0, vert1, vert0);
	mcemaths_sub_3_4(vec1, vert2, vert1);
	mcemaths_cross_3(cross, vec0, vec1);
	mcemaths_norm_3_4(cross);
	return (mcemaths_dot_3_4(test, cross) < 0);
}
```
*(I have not yet explained the mcemath_XXX functions, please guess their purpose by the names)*  
  
###RASTERISATION  
Suppose we have a ‘sitting’ triangle like the below left picture (by ‘sitting’ I mean flat top/bottom), then rasterization is done in this way:  
![](https://bxxlqa.dm2302.livefilestore.com/y3mC6OXwFGqIp193Ff2p_SMEKtN_lfz0VfGnjm0vG35ByuBvSRS1Mz47qmj0wQS8JbXyUW_Mp6EH0SrKcUdWgHHRA8i1RF3RnALqZtdzpTHqNaeqgxF8OTuLI5e_hsrKmzyxXgwfK3MZxyaGkHBKt-Z9g/image008.png?download&psid=1)
![](https://bxxlqa.dm2302.livefilestore.com/y3mbP_beRhIkY52y9OpEWt8enulHZ2VcBBPhj8CQqCKJ8kaDTuT2NnS57M5nyEJIVEscWq-In_XHpHTkXHDGt_tZddbQyVAGgcvhpKlAD6EtCEpsNK3ItyGJyh5By9qJ2_Ee9noRE9hCBnmL5rBEWO5rg/image009.png?download&psid=1)  
1. Input three vertices a, b, and c in screen space.  
2. Translate their coordinates from [-1, 1] to [0, image-width/height].  
3. Find Y_min and Y_max among the three Y coordinates.  
4. Find two line equations E_1 to E_2 for edge ab and ac.  
   The line equation is: ![](https://bxxlqa.dm2302.livefilestore.com/y3mxogCESZ1JkgVTFObQQrMbLFeeCSMwHnFTrEO1jOYoGqqv-FyUXJMEm2_MfzAD6sOJ3ghlM8ks6VBt2SPozDlmehygvFh4rTM30pPBcOQVGB6iKY9ZDtOoxKvdSaD3jdL-zSGKHs9rhBdkibP1SzEzA/image018.png?download&psid=1)  
5. For each Y from Y_min to Y_max, find X_min to X_max using the above equations.  
  
In this way, the input triangle is converted to a bunch of scanlines. Specially, if the input triangle is not ‘sitting’ but ‘standing’ like the following picture shows, it will be split into upper and lower sitting triangles so that we can rasterise them in the same way.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mtRSWk91aaLvmBuj5_poHH-bY3quI4pkEyCImwiJMggAoAjSWnswaI__vT7UzUWnzBWPs4Net6bwOayowclF_lDrSafPMQMbik0PKyVpPetAPm1bDSH8vpvX1HvNTJQqjZn1s6ZIGpIdiyxaAwaEHJg/image024.png?download&psid=1)  

There is one last problem that I am not quite sure. That is how I should rasterise a sub-triangle that all of its vertices are in a line, or at one point? Currently I just ignore such triangles but I found out that it does not work well for slim meshes. Such as a bunch of pencils in a penholder as in the following picture.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mpR-SlV-D7IvoQNl4fabBCBctcO4VGWJZJUnsfCkrukjhlz0gKJ6UFKxIcPXSv4LviE31hjPr-MjmlPmJCo18YDYi0co7GpYvWDYwrL3TFymvdb21wY-h5IH5tAjiUnSDAEL1xjgHSuowEDDsXEg4FA/image025.png?download&psid=1)  
  
###INTERPOLATION
Interpolation includes two major points: fundamental interpolation method, and perspective correction.  
###THE FUNDAMENTAL METHOD  
Given a triangle abc, and its inner point p, as the below picture shows.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mfuknCS6TySZTYmFHVyOy0f_jskMyyBQ_UQfEe8UJzF-WII_phE8nAPwC3xkl1Y5mGbhqmTc4w8xntaIwENje_UjfB4cAJIkG-aex8Lrtx_z8uMsKtT3VUJXPZidDnl9p8f5vR7uBO6VvciuGQUSBGw/image026.png?download&psid=1)  
For any one of p’s attributes that can be linearly interpolated from related attribute of a, b, and c, we can define their linear relationship as below.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mcXMBi0TMerIn1FbSa-vqJCd9XE2CZY4VJE-U2HoYw5hYv5L1z5Jsa2lvZeDGtP2psculXQFE4Wf8BiRhbxtyH_DyIpMStedLvhnwY9_GDFDpPgJwyviE4uApMNzkNMPWNMfA_eLQV1BzR8YVlvQfKQ/image027.png?download&psid=1)  
Where P, P_a, P_b, and P_c are interpolate-able attributes of the 4 points. C_a and C_b are contributes of vertex a and b.  
Because coordinate is a typical interpolate-able attribute, and we know their coordinates, we can substitute their coordinates into the above equation and figure out the three vertices’ contribute values.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mkAPvEnaezGtFcxbVY_QSNasM_YL5Dz70z0Fw5D9A9YSMJcTo_yFvldi1AV5u9hrBDknvXg4xSVcvavDNlZkigM4wibSR4AJIJvkPDtUlCpK6AXCHIv_FGnrEe0_tHZzC9b5irfIZQPh27X5CV952Ow/image041.png?download&psid=1)  
Resolve the above equation system and we can find C_a, C_b. After that, for any interpolate-able attributes, we can easily find its value. Generally, the three contributes can be found by the following way.  
![](https://bxxlqa.dm2302.livefilestore.com/y3m0nPeVZZmXR5jXCkzHZ7TkcdJqmTcBxh1-EbEn6zkdKMMCa1em8_4lfaMY3dsEJ6gOSztyGmnOkYbQTT-itUf_DXMe1nqZ2mG7PiQ6j9JsQy8FGvBjFFKDOi5WzrQR4cO73zbn6d-mR_aAJSmmmurdA/image045.png?download&psid=1)    =>    ![](https://bxxlqa.dm2302.livefilestore.com/y3mp3eDO7selmgulFXE-5eRRD145bEsFvKmSU8S3lfyiI-ejCz7ZQdaMY2wf8UipVlMS-hY13aYwlRwEgADPKm63bVPzYIp15tATxij2QkLv25Kl5kNudZGmEgCc0paPpnYlz8KVfjXdB_dCWTEDcK7oQ/image047.png?download&psid=1)    =>    ![](https://bxxlqa.dm2302.livefilestore.com/y3mACb5OvEWYabaiS9sGvSsHkuVhzoS8HEe9Py7HhH63E3dk8UzxsHD0jAGVNg26ah6qa2EINrv9aZug_Psvbv57wfHXuVFGLhbZc_nGNF-SweHWakqYnxwkTq_EOn4G8-h47UKzSGKxWVQuvtBnvRoZQ/image049.png?download&psid=1)  
But in fact, neither do we have to resolve the equation system, nor do we have to calculate the reversed matrix, because we do not want to do interpolation in this way --- it is not fast enough! Do not forget that, if we interpolate in this way, we not only have to calculate (C_a  C_b  C_c) for every inner point p, we also have to calculate P= (C_a  C_b  C_c) dot (P_a  P_b  P_c) for every attribute! That would be a great deal of computation.
Hence we will do interpolation by the following simplified way.  
  
1. For each scanline that a triangle covers (remember we get the scanlines through rasterisation), we interpolate for the attributes only for the 1st and last points of the scanline. See the following picture.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mjsikcidfa4aSghOO6-3L1Y0jzKPu97dTFd0eyrn0G7cR5Jtf8icIoGAyF6DOTwP36UKGAMjTCNW3No-L-2MuLji72bGLwMldt2lpqsHXWRF68ksLqJ8uUThXB8J-9aavGgwIAo5Sy0Mfyp4tN5QRhw/image055.png?download&psid=1)  
It can be proved that, for points on edges of a triangle, the vertex that is not on the edge where the point resides contributes nothing to the point. For example, on the above picture, the vertex c does not contribute to the left end of the scanline in back colour, only a and b are related to it. The situation is the same for the other end. Knowing this fact, we can simply the contribute calculation to the following form:  
![](https://bxxlqa.dm2302.livefilestore.com/y3mVqoO2ZAerkVQ6W6gYy5Nm0FE_uEAZQ3XGAoQiuaKmJWDHquhSsbg_tDTs6WdiXH4tFATzOjsHD2Dhmf3NCCJ_kDHzosf3VAw5GjzXG1gHf8z_BCwVRmsgqaIKBr6ir7YmpfUu9xkzN98S4MkaToBNQ/image056.png?download&psid=1)    =>    ![](https://bxxlqa.dm2302.livefilestore.com/y3miy_72ic3aVws0KUrzYyeICnsTkTh3bGjfSalxS5GbOhvGPmvFCvM1mt-MJO9myL50qBMSr0d6hZC7vx7Kb_cRosvuO4EE0RqC81ObfroOFY8cc5JAwKDSVbm47J46GGJ157RvCAj9TfUSJ_M5dXJbw/image058.png?download&psid=1)  
The following code snippet represents the above simplified calculation.  
```CPP
void PuresoftInterpolater::lineSegmentlinearInterpolate(const float* verts, int vert1, 
int vert2, float x,  float y, float* contributes)
{
	const __POINT& p1 = *(((const __POINT*)verts) + vert1);
	const __POINT& p2 = *(((const __POINT*)verts) + vert2);

	float dx = p1.x - p2.x, dy = p1.y - p2.y;
	contributes[vert1] = fabs(dx) > fabs(dy) ? ((x - p2.x) / dx) : ((y - p2.y) / dy);
	contributes[vert2] = 1.0f - contributes[vert1];
	contributes[3 - vert1 - vert2] = 0;
}
```  
  
2. After interpolated for the two ends of a scanline, we calculate the ‘interpolation step’ for every attribute.
attributeStep = (attributeRight – attributeLeft) / scanlineLength;  

3. Then, start from the left end point, every point next to the previous point on the scanline can be interpolated by adding the step value.  
attribute = attributeLeft;  
for(point = leftEnd; point <= rightEnd; point++)  
{  
    process(point, attribute);  
    attribute += attributeStep;  
}  
In this way, we can interpolate for every fragment with minimum cost.  
  
###PERSPECTIVE CORRECTION  
The world could have been a wonderful place if the above were all we need to care, but the truth is we have to take the effect that perspective projection makes to the contribute calculation. In other word, we have to do perspective correction to every interpolated value.  
  
Well… I have to admit that the proving procedure for the method of perspective correction is a bit painful. I will skip it and directly give my approach here.  
  
The base theory of perspective correction is that we divide the attribute of each vertex by its z value (in world space), then put them into the linear interpolation equation. After we get result, we multiply it by the point’s interpolated z (in world space). See the following modified equation:  
![](https://bxxlqa.dm2302.livefilestore.com/y3mgrXhfW8H-Nq9dTfXzXD1PUN1Xcv2snz8hd7GiV_kMoLh3iGWI3BFIwVLBbwHCcA0hv7R4Y8xh6zIuaP07vA73ug7vwYJJkOWlkCReqAEfx9g3xq-g-rdEtYCo89KHb944KpFnONfOtOC5Pveoh1fZg/image060.png?download&psid=1)  
Where W_a, W_b, and W_c are the z value of the triangle’s three vertices in world space, and W is the interpolated z value of the inner point being interpolated. Here we use W to denote the z values in world space is to avoid confusion with the z values in screen space. Remember that? After projection transformation, the W component is the -Z.  
  
One last thing we have to notice is that actually we only have the W_(a,b,c) values of the triangle’s vertices, but we do not have the W in the above equation --- we also have to interpolate it. However, unfortunately, we cannot directly interpolate the W value as it is not linear at all, we have to interpolate reciprocal W! For the two ends of a scanline, we will do the following interpolation.  
![](https://bxxlqa.dm2302.livefilestore.com/y3mcHoLfo9_K4sS3eeLVL5DevsAVNDVVg7-TBx-tnBUCxP2KNAS3n8H7rWT0k1RxjqRvfuzAGdW94IxpObaIAd6nbFe9TuRi0hROm19Y3TWRAFms1xdTMn2krnkaOLODsm1v7D1FZoKJgf2MZVwIlUQ4Q/image070.png?download&psid=1)  
After that, when we do interpolation for every fragment by adding step value to the attributes of the previous fragment, we must complete the perspective correction by multiply the W_end.  
  
What? I hear you said ‘WTF’...? Alright, surely I understand you.  
  
###INTERPOLATION PROCESSOR  
Interpolation processor is something special among the three types of processor programme. I have explained why Puresoft3D has it but OpenGL does not. Click this link to review it if necessary.  
  
Due to its particularity, I guess it is necessary to explain more about it here.  
  
Interpolation processor is like the interpolator’s plug-in module written by the processor’s developer. When a vertex processor wants to output something more than vertex position to a fragment processor, the extra output has to be interpolated too. Because, in a vertex processor’s output, the interpolator framework can only understand the vertex position data --- it knows it must be there, and it must be 4 floats, the framework needs a plug-in to do actual calculation to part of the vertex processor’s output which is not understandable by the framework.  
  
Therefore, the interpolation processor is usually simple and routine. I will go on to introduce an interpolation processor’s routine job here. If you are reading the project’s source code and confused by it, or if you are interested in writing your own graphics programme based on this project, you may want to read this introduction. Otherwise if you are just skimming the pages, you can surely skip this section because it is too detailed to you.  
  
Suppose you are writing your own vertex and fragment processers. You must also write an interpolation processor which must inherit from the interface class PuresoftInterpolationProcessor, and in the child class you must implement 4 functions which are listed and briefly described in the below code snippet.  
  
```CPP
class PuresoftInterpolationProcessor : public PuresoftProcessor
{
public:
	……
/*
Puresoft3D requires vertex processor programme to pack its extra output in one block of 
memory (i.e., in a structure). I will call it ‘user data’ in the following paragraph.
Suppose a vertex processor outputs the following user data:

struct MYDATA
{
	vec4 normal;
	vec2 texcoord;
};

The input parameter vertexUserData will be (const MYDATA*) [3]. It is the user data blocks 
of the three vertices of the current triangle. The output parameter interpolatedUserData 
will be MYDATA*. It is the ‘half-interpolated’ user data. The interpolation processor should 
do the following calculation.

const MYDATA* input0 = (const MYDATA*)vertexUserData[0];
const MYDATA* input1 = (const MYDATA*)vertexUserData[1];
const MYDATA* input2 = (const MYDATA*)vertexUserData[2];
MYDATA* output = (MYDATA*)interpolatedUserData;
Output->normal = input0->normal * correctedContributes[0] + 
                 input1->normal * correctedContributes[1] + 
                 input2->normal * correctedContributes[2];
Output->texcoord = input0->texcoord * correctedContributes[0] + 
                   input1->texcoord * correctedContributes[1] + 
                   input2->texcoord * correctedContributes[2];
*/
	virtual void interpolateByContributes(void* interpolatedUserData, 
                                              const void** vertexUserData, 
	                                      const float* correctedContributes) const = 0;

/*
The framework will call this function to calculate ‘step’ user data block. The interpolation 
processor should do the following calculation.

MYDATA* step = (MYDATA*)interpolatedUserDataStep;
const MYDATA* start = (const MYDATA*)interpolatedUserDataStart;
const MYDATA* end = (const MYDATA*)interpolatedUserDataEnd;
step->normal = (end->normal – start->normal) / stepCount;
step->texcoord = (end->texcoord – start->texcoord) / stepCount;
*/
	virtual void calcStep(void* interpolatedUserDataStep, 
                              const void* interpolatedUserDataStart, 
	                      const void* interpolatedUserDataEnd, int stepCount) const = 0;

/*
The framework will call this function to complete interpolation for user data block. 
The interpolation processor should do the following calculation.

MYDATA* output = (MYDATA*)interpolatedUserData;
const MYDATA* input = (const MYDATA*)interpolatedUserDataStart;
output->normal = input->normal * correctionFactor2;
output->texcoord = input->texcoord * correctionFactor2;
*/
	virtual void correctInterpolation(void* interpolatedUserData, 
                                          const void* interpolatedUserDataStart, 
	                                  float correctionFactor2) const = 0;

/*
The framework will call this function to accumulate the step user data block to the current 
user data block. The interpolation processor should do the following calculation.

MYDATA* current = (MYDATA*)interpolatedUserDataStart;
const MYDATA* step = (const MYDATA*)interpolatedUserDataStep;
current->normal += step->normal * stepCount;
current->texcoord += step->texcoord * stepCount;
*/
	virtual void stepForward(void* interpolatedUserDataStart, 
                                 const void* interpolatedUserDataStep, 
                                 int stepCount) const = 0;
};
```  
  
It is really difficult for me to explain why the above interpolation ‘plug-in’ is designed in this way, whereas I believe the underlying theory is indeed not difficult to guess. So I have explained what each ‘plug-in’ function should do in human’s language as well as in pseudo code, and I will leave it to you to guess.  
  
###VERTEX THREAD AND FRAGMENT THREADS  
I said in the above paragraph that I used one vertex processing thread and multiple fragment processing threads, and I gave my reason. If it does not ring a bell, please go back and read it again.  
  
The vertex processing phase starts from the PuresoftPipeline::drawVAO() function, and runs in the caller’s thread. After it gets all the scanline information from the rasteriser, and prepared interpolation start and step data for all scanlines, it makes fragment processing tasks for each scanline (one scanline per task) and dispatch the tasks into the task queues of the fragment threads. The following diagram shows this relationship.  
  
![](https://bxxlqa.dm2302.livefilestore.com/y3m2v5aXyHDr68cZTVmBJx9bF1Zomxo1EoUSf8TwfEiTo8Hdz4lvQF33X-0fvE2ohNoIbPvN3unxhSaCGMGeoQfv-Pji99oYeSyz6iSKIRrwkALWQPmyrvTdQSKwoHonDA1WbBhmtNVUj4Gd5dI-z8b9w/image074.png?download&psid=1)  
One fragment processing task contains drawing information for only one scanline. For example, if a triangle is rasterised into 10 scanlines, the vertex thread will send 10 fragment tasks to the fragment threads.  
  
In order maximum parallelism, when thinking of the thread model, I have three considerations in my mind. (or least three I can remember at this moment)  
  
####MINIMUM SYNCHRONIZATION  
No two fragment threads can work on the same fragment (pixel) at the same time. Because if so, the fragment must be exclusively locked by one thread at one time, or the depth test undoubtedly will not correctly work. But if the threads are synchronized, at least at the fragment-updating point, they have to work in turn. The parallelism will be hurt.  
  
####AVOID FALSE SHARING  
No two fragment threads should update two fragments that are too close to each other. In other word, two fragments being updated at the same time must have a distance between them of at least 64 bytes. Otherwise, false sharing would probably happen, hurting parallelism.  
  
####MINIMUM KERNEL-MODE SLEEPING  
Although it is not very likely to happen during an on-going draw-call, but when a fragment thread has no task to do due to empty queue, the fragment thread should avoid kernel-mode sleep as much as possible, at least during a draw-call. You must know the reason --- switching to kernel-mode sleep costs thousands of CPU cycles, which is too expensive. (not sure how it would be on Linux, but It is so on Windows)  
  
The first two concerns are quite easy to resolve. The tasks are dispatched according to their scanline number --- their y coordinate in screen space. To which thread a task is sent is determined by:  
![](https://bxxlqa.dm2302.livefilestore.com/y3m1lBZFQvLuscM6XKhRW6q8QU_G0kdAGzH5CE4DfGfg779IZM3MXiDuOGhmjOj_fGZ0rQCftyBftKq4w7OdVfnwh4tgJPG6VBwXULHq05u_ymcetRssQibHa5GshCtvcOZ4LbnDi134ZshkOgTMC6Uzg/image075.png?download&psid=1)  
Thus, tasks on a certain scanline will only be sent to one certain fragment thread. In other word, different fragment threads are sure to be working on different scanlines. As a result, fragment threads are totally unnecessary to be synchronized at any time, and the possibility is very low that two threads update two fragments that are too close. (but it still could happen when one thread is updating fragment near to the right end of scanline y while another thread is updating fragment near to the left end of scanline y+1)  
  
For the third concern, I guess you know how I would do it --- using spin-wait instead of synchronization object. The queue’s pop code is like below.  
```CPP
T* beginPop(void)
{
	while(true)
	{
		if(0 == m_len)
		{
		}
		else
		{
			break;
		}
	}

	return m_queue + m_out;
}

void endPop(void)
{
	if(LEN == ++m_out) // it’s a ring queue…
	{
		m_out = 0;
	}

	InterlockedDecrement(&m_len);
}
```
  
Please notice that spin-wait is also the reason why I have to leave one thread exclusive to vertex thread instead of sharing it --- spin-wait never yield CPU core, making other thread who tends to share that core hang forever (well the truth is not hanging, but having very small chance to get a time slice to run).  
  
However, the reality is always complicated. There are some cases that the vertex thread wastes much CPU resource while it is exclusively occupying a CPU core. It is not difficult to think of such case --- suppose you are drawing a rectangle filling large portion of the scene. For example, how about drawing a skybox? In such case, a big rectangle is usually formed by only two big triangles, which lets the vertex thread finish its work too early. See the following chart.  
![](https://bxxlqa.dm2302.livefilestore.com/y3maGquaNp5ASRszTABJinYRjRnk-JesfrFkeQ6GrKAvmh-_lK9XvO1_Ysy9PkYefi5wk_Yfen2o6u8hAerGqJoBWVlkoopp3BBMZ__ATdG_H1V0gQsl-aguV-GZZIf0k3tENXLD1nDwc5_e3PbixLAUA/image077.png?download&psid=1)  
To resolve this problem, I designed an optional work mode for the vertex processing thread. When the vertex thread is dispatching fragment tasks, it takes its own thread into account and sends a same share of tasks into its own task queue. After the vertex thread finishes its job, it continues to process the tasks in its own queue --- re-dispatch to a free fragment thread or process the task by itself.  The behavior is like the following pseudo code.  
```CPP
Vertex_thread()
{
    For each scanline
    {
        Dispatch fragment tasks to the queues of fragment threads, including the extra queue of its own.
    }

    For each tasks in the extra queue
    {
        Dispatched = false
        For each fragment thread
        {
            If the thread is free
            {
                Dispatch fragment tasks to the thread
                Dispatched = false
            }
        }

        if(not Dispatched) // if all fragment threads are still busy
        {
            Process the task
        }
    }
}
```
I tested several scenes and found out that this work mode does benefits for the ‘big-rectangle’ case, but for some cases it introduces overhead. So I finally added an option argument to the draw-call and let the client programme’s developer make choice. And they can choose by workload analysis as well as by experiment.  
  
##WHAT IS NEXT  
As you might have seen, the source code is still a little bit messy indeed. I know it. But this project started on 17 December 2015, and not it is 21 March 2016. It has been only around 3 months. I really need more time to do more work.  
  
I will temporarily stop working on this project for a couple of months and will probably return in May this year, as my first baby will be delivered next week, so I have to spend all of my time taking care of my wife and my baby.  
  
When I return, I will firstly refine the existing code to make it more tidy. Meanwhile I will run profiler on the two pieces of demonstration programme, and see if there is anything that could be optimised. After that I will go on implementing the feature items marked as ‘planned’ in the first table of this document.