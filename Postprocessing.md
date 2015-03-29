This page explains the integration of postprocessing effects into the stereo output pipeline of ARLibOgre.

#[GlowRenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib_Samples/RemoteGame/src/GlowRenderTarget.cpp)
As you can see in [GlowRenderTarget.cpp](https://github.com/ands/OculusMeetsAR/blob/master/ARLib_Samples/RemoteGame/src/GlowRenderTarget.cpp),
attaching [RenderTargets](https://github.com/ands/OculusMeetsAR/wiki/Ogre-Module) to the [RiftSceneNode](https://github.com/ands/OculusMeetsAR/blob/master/ARLib/include/ARLib/Ogre/RiftSceneNode.h) can be intercepted (or decorated/wrapped as in the "decorator pattern") by inserting a custom RenderTarget in between the RiftSceneNode and the actual RenderTarget.
In [GlowRenderTarget.cpp](https://github.com/ands/OculusMeetsAR/blob/master/ARLib_Samples/RemoteGame/src/GlowRenderTarget.cpp), the latest viewports for both eye cameras are accessed after they were attached to add a glow effect compositor.

#[NPRWatercolorRenderTarget](https://github.com/ands/OculusMeetsAR/blob/master/ARLib_Samples/Common/src/NPRWatercolorRenderTarget.cpp)
[NPRWatercolorRenderTarget.cpp](https://github.com/ands/OculusMeetsAR/blob/master/ARLib_Samples/Common/src/NPRWatercolorRenderTarget.cpp) demonstrates a more advanced example for postprocessing.
Instead of just directly rendering and compositing into the destination RenderTarget, the eye camera images are passed both blurred and unchanged to an OGRE MultiRenderTarget.
The blurred images are used to make voronoi-like tilings of the input image (the brushstrokes), while edges detected in the original images are subtracted from the voronoi tilings (sharp outlines).
The results are presented in separate scenes, which are seen by another set of cameras.
Those cameras are finally passed to the destination RenderTarget.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/NPRWatercolorRenderTarget.png">
    <img src="https://raw.githubusercontent.com/wiki/ands/OculusMeetsAR/images/NPRWatercolorRenderTarget.png" alt="OculusMeetsAR - NPRWatercolorRenderTarget"/>
  </a>
</p>

The whole process is a simplified version of a [technique by Chen, Turk and MacIntyre from 2008](http://csnotes.upm.edu.my/kelasmaya/web.nsf/0/d82e709c4661ce464825766400365c4d/$FILE/p231-chen.pdf).
The idea was that if both, real images and rendered objects are postprocessed to look like stylized watercolor paintings, it might be more difficult to tell them apart.