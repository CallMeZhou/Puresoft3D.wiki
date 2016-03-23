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
  
  
[RETURN TO PIPELINE](https://github.com/CallMeZhou/Puresoft3D/wiki/pipeline)  
  
  
[RETURN TO LETS-SET-OFF](https://github.com/CallMeZhou/Puresoft3D/wiki/letssetoff)  
[RETURN TO INDEX](https://github.com/CallMeZhou/Puresoft3D/wiki)