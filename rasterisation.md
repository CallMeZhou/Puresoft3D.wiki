###RASTERISATION  
Suppose we have a ‘sitting’ triangle like the below left picture (by ‘sitting’ I mean flat top/bottom), then rasterization is done in this way:  
![](https://bxx6sg.dm2302.livefilestore.com/y3mnShabMJwAHpOI_WgTYil6tHWeAfKjnECLshk-F_p2Zwk5H4ubRbm8lVPhok1EYIs3Ou97X8I4H1u5qYXvXM_5vds6KYuflQ3xLqwXVWDSdGERFafX16wEvT1ClyhcRaq8M-MfrLVlf7CTJQoVYWpM_u-0oovKIpD7JDbkVS94TI?width=203&height=183&cropmode=none)
![](https://bxxeyq.dm2302.livefilestore.com/y3mrcVKJlrJLFyayr7V0n-bKprwsgy6Q_71W5rEiwzhxJ-hmYzQFd6yWosV8bjCqLT-s46LkHNPCzLrHM3xTSeqk-ueZKGTX926nM5TGjQjSBiM9Ra8yZ55asTL5r-TRx2tpr2tg6mtj3AjTtpp8ax3xorDnXcoBXkrqPDHQnL8IOY?width=203&height=183&cropmode=none)  
1. Input three vertices a, b, and c in screen space.  
2. Translate their coordinates from [-1, 1] to [0, image-width/height].  
3. Find Y_min and Y_max among the three Y coordinates.  
4. Find two line equations E_1 to E_2 for edge ab and ac.  
   The line equation is: ![](https://3schvq.dm2302.livefilestore.com/y3mwM-fQAyyG8JmopoDfEJPQp6VuY4NvZEkCAz5mGhCkQfMvXgLgU4ofrpgY9N_umQUnTR_3vjhB9ZP5y__IyIFAhO7ERiZi1LO6jrKq17dkvIi4SuH3u2sSFVmad2OaYHXaQv2NgCQjpYzx0n1Q8EyawVXTtx4RvWITkGTuJObEVs?width=213&height=37&cropmode=none)  
5. For each Y from Y_min to Y_max, find X_min to X_max using the above equations.  
  
In this way, the input triangle is converted to a bunch of scanlines. Specially, if the input triangle is not ‘sitting’ but ‘standing’ like the following picture shows, it will be split into upper and lower sitting triangles so that we can rasterise them in the same way.  
![](https://qqyi6g.dm2302.livefilestore.com/y3m96mocMFUsVKCXwDyuhMO_W18lQKDDGg5gNMnszg_6C9HBwDJkr002EjHA0NjRcgJp-vc4eYpIAMUV789ellJW9tAZ2aVB95BEVzmDWIzawUPq7gFQPVdSYY308VnLJgIaI7TPPcZYULMm2O0i59z0jvzvbXQ1SaV1CyVfdXPVb0?width=414&height=165&cropmode=none)  

There is one last problem that I am not quite sure. That is how I should rasterise a sub-triangle that all of its vertices are in a line, or at one point? Currently I just ignore such triangles but I found out that it does not work well for slim meshes. Such as a bunch of pencils in a penholder as in the following picture.  
![](https://nb6lqq.dm2302.livefilestore.com/y3m5RHoFHfCJDC1gRnhMCjASK7CJPLAKLvKQrGfLP4MPx3nzaTULap1moc0X-6DbkVcba7YQgCwQNGoM10YsS8VBMBrVKBeEPbr-hA_8CuV3oRmPqhMc6B-hGCVCpe-BIsZPXWUf5RO05yIgzsCZ8IFrFNZbsAFmoDstzN1oicXlYQ?width=226&height=282&cropmode=none)  
  
  
[RETURN TO PIPELINE](https://github.com/CallMeZhou/Puresoft3D/wiki/pipeline)  
  
  
[RETURN TO LETS-SET-OFF](https://github.com/CallMeZhou/Puresoft3D/wiki/letssetoff)  
[RETURN TO INDEX](https://github.com/CallMeZhou/Puresoft3D/wiki)