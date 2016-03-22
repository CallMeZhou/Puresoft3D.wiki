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
Create and initialize the DirectDraw based blitter, and use it to initialize the core module.
The core module only needs 3 things to start working, they are:
1.	The handle of the window where your scene will be drawn.
2.	The width and height of the area on the window will be drawn.
3.	The blitter the core module will use to transfer the content in frame buffer onto screen.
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
Prepare the scene, including loading meshes, textures, and creating processor programme instances.
For this step, the real code is wrapped in the class SceneObject, and its derives.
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
Firstly, let the scene objects calculate their model space to world space transform matrices.
*/
while (true)
{
	// update objects' positions
	root.update((float)highTimer.span() / 1000.0f, rootTransform);

/*
Secondly, draw shadow map.
Apply view and projection matrices representing the light source’s viewpoint, and then issue draw-call.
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
Apply view and projection matrices representing the observer’s viewpoint, and then issue the second draw-call.
There is one more important step here. Do you see the last statement in the rendering loop? It calls the 
swapBuffers() function to show the scene content created by the above steps onto screen. This function swaps 
the front and back buffers, wait for the blitter to finish the previous blitting and give it the front buffer 
for the next blitting. While the new blitting starts off, the function returns immediately so that the next scene 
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
|Vertex Processor VBOs   | Vertex in clip space           |                                                | Similar to GPU’s vertex shader                                                 |
|                        | Vertex attributes              |                                                |                                                                                |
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