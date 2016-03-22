#PURESOFT3D
---
ZHOU (chzhoubj@cn.ibm.com)  
##What is it  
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
##Why do it  
It is obviously not a project of commercial intension. I do it neither for money, nor for real life problems, as we have powerful GPUs and we all can afford them. But just like what Fletcher said in Whiplash, “do not worry about what the other guys are thinking, you are here for a reason, have fun.” I build this project due to personal interest about 3D graphics technologies.  
Actually, besides having fun, I really learned numerous things about computer graphics, some of which is tough and mathematics intensive. I also experienced several advanced programming technologies, including but not limited to parallel computing and SIMD instructions. Playing with them is painful and amazing.  
When writing those test shaders, which I call ‘processor programme’ in Puresoft3D, it turns out to be much easier to write and debug shader programme on CPU side, no matter how complicated it is.  This is not a surprise as the processor programme in Puresoft3D is also written in C/C++ and debugged with the same local debugger that you are most familiar with. I guess maybe this is a tiny advantage of this project --- you can quickly test any graphics theories and ideas here. You can break and step-in the shader programme wherever you want and check whatever variables/buffers you want to check. After getting it work here, you can translate it to any other shading language for any other hardware without much pain, as far as I know, most shading languages are C-like, aren’t they?  
##Where to start  
If you are interested taking a tour in Puresoft3D, you may want to have a good starting point and an optimised routine for your journey. Well, here they are.  
Firstly, be sure to be very familiar with GLSL and OpenGL 2.0+ indirect mode APIs, because most Puresoft3D APIs are inherited from a subset of it, though most of them are notably simplified.  
Secondly, spend a little time on Puresoft3D APIs before proceeding. Although you would probably never use them in your own life, but understanding it helps you understand the demonstration programme, which in turn helps you understand the core module.  
After the APIs, you could open the demonstration programme and confirm your understanding and guessing about the APIs by seeing how they are used and what outcome they produce. It would be helpful to set break points, watch variables, and change some parameter to see what difference it makes.
The last thing to do in your journey is to go into the core module. I would suggest you ignore all other APIs and directly enter PuresoftPipeline::drawVAO() where the draw-call starts. For more details about the complete procedure of a draw-call, please go on reading.  
##Let's set off  
###The overview diagram
