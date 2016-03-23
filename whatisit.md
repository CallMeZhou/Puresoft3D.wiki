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
  
  
[RETURN TO INDEX](https://github.com/CallMeZhou/Puresoft3D/wiki/index)