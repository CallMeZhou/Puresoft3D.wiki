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
This is the last stop before entering the software pipeline. I will briefly analyse a demonstration programme, through which I am sure that you will understand the APIs easily and quickly.  
  
The ‘earth’ demo is called ‘test’ in the VS solution. 70% of the code interacting with the APIs is in the ‘main()’ function, so you can start from there. The following sequence tables summaries the main steps about how the demo calls the APIs.  
  
*(The code snippet in the table below is simplified. For a complete version, you can open the source code.)*  
  
