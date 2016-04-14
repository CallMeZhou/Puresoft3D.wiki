###栅格化  
假设我们有一个如下面左图所示的“坐”三角形（“坐”的意思是平顶或平底），那么栅格化可以通过下面五步实现：  
![](https://bxx6sg.dm2302.livefilestore.com/y3mnShabMJwAHpOI_WgTYil6tHWeAfKjnECLshk-F_p2Zwk5H4ubRbm8lVPhok1EYIs3Ou97X8I4H1u5qYXvXM_5vds6KYuflQ3xLqwXVWDSdGERFafX16wEvT1ClyhcRaq8M-MfrLVlf7CTJQoVYWpM_u-0oovKIpD7JDbkVS94TI?width=203&height=183&cropmode=none)
![](https://bxxeyq.dm2302.livefilestore.com/y3mrcVKJlrJLFyayr7V0n-bKprwsgy6Q_71W5rEiwzhxJ-hmYzQFd6yWosV8bjCqLT-s46LkHNPCzLrHM3xTSeqk-ueZKGTX926nM5TGjQjSBiM9Ra8yZ55asTL5r-TRx2tpr2tg6mtj3AjTtpp8ax3xorDnXcoBXkrqPDHQnL8IOY?width=203&height=183&cropmode=none)  
1. 输入三个顶点a，b，和c。  
2. 将它们的[-1,1]区间的所谓NDC空间坐标映射到[0, image-width/height)区间的设备坐标。  
3. 在三个Y坐标里找到Y_min和Y_max。  
4. 为ab边（见上图）和ac边建立两个直线方程。  
   我用的是两点式方程 ![](https://3schvq.dm2302.livefilestore.com/y3mwM-fQAyyG8JmopoDfEJPQp6VuY4NvZEkCAz5mGhCkQfMvXgLgU4ofrpgY9N_umQUnTR_3vjhB9ZP5y__IyIFAhO7ERiZi1LO6jrKq17dkvIi4SuH3u2sSFVmad2OaYHXaQv2NgCQjpYzx0n1Q8EyawVXTtx4RvWITkGTuJObEVs?width=213&height=37&cropmode=none)  
5. 利用上面两个方程，为Y_min和Y_max之间的每一个Y，算出一对X_min和X_max。  
  
用这种方法，一个输入三角形就转换成了一把扫描线。或者反过来看，把这一把扫描线的Y_min和Y_max之间的部分涂黑，就得到了栅格化的三角形图形。特别的，如果输入的三角形是“站立”的，如下图所示，则可以利用Y_min和Y_max所在的顶点之外的第三个顶点将“站立”三角形裁成两个“坐”三角形，而后用相同方法处理。  
  
![](https://qqyi6g.dm2302.livefilestore.com/y3m96mocMFUsVKCXwDyuhMO_W18lQKDDGg5gNMnszg_6C9HBwDJkr002EjHA0NjRcgJp-vc4eYpIAMUV789ellJW9tAZ2aVB95BEVzmDWIzawUPq7gFQPVdSYY308VnLJgIaI7TPPcZYULMm2O0i59z0jvzvbXQ1SaV1CyVfdXPVb0?width=414&height=165&cropmode=none)  
  
我还有最后一个没想太清楚的问题，就是如何处理“亚三角形”，即当一个三角形的三个顶点共线，或者它们挤在一起成为一个点，这条线或者这个点要不要画呢？在目前的程序里，这样的“亚三角形”被直接忽略。但我发现场景里那些非常纤细的物体会被画的特别难看，如下图所示（注意那个笔筒里的笔）。目前我不太清楚如果能更好的处理“亚三角形”效果会不会好一些？  
![](https://nb6lqq.dm2302.livefilestore.com/y3m5RHoFHfCJDC1gRnhMCjASK7CJPLAKLvKQrGfLP4MPx3nzaTULap1moc0X-6DbkVcba7YQgCwQNGoM10YsS8VBMBrVKBeEPbr-hA_8CuV3oRmPqhMc6B-hGCVCpe-BIsZPXWUf5RO05yIgzsCZ8IFrFNZbsAFmoDstzN1oicXlYQ?width=226&height=282&cropmode=none)  
  
  
[返回“我们的图形管线”](https://github.com/CallMeZhou/Puresoft3D/wiki/pipeline-in-Chinese)  
  
  
[返回“我们开始吧”](https://github.com/CallMeZhou/Puresoft3D/wiki/letssetoff-in-Chinese)  
[返回总目录](https://github.com/CallMeZhou/Puresoft3D/wiki/Home-in-Chinese)
