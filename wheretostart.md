##WHERE TO START  
If you are interested taking a tour in Puresoft3D, you may want to have a good starting point and an optimised routine for your journey. Well, here they are.  
  
Firstly, be sure to be very familiar with GLSL and OpenGL 2.0+ indirect mode APIs, because most Puresoft3D APIs are inherited from a subset of it, though most of them are notably simplified.  
  
Secondly, spend a little time on Puresoft3D APIs before proceeding. Although you would probably never use them in your own life, but understanding it helps you understand the demonstration programme, which in turn helps you understand the core module.  
  
After the APIs, you could open the demonstration programme and confirm your understanding and guessing about the APIs by seeing how they are used and what outcome they produce. It would be helpful to set break points, watch variables, and change some parameter to see what difference it makes.
  
The last thing to do in your journey is to go into the core module. I would suggest you ignore all other APIs and directly enter PuresoftPipeline::drawVAO() where the draw-call starts. For more details about the complete procedure of a draw-call, please go on reading.  
  
  
[RETURN TO INDEX](https://github.com/CallMeZhou/Puresoft3D/wiki/index)