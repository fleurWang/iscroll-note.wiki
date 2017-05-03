学习 iScroll 的笔记
*###  iScroll注意
   1. scrolling 区域外部一定要有wrapper， dom结构尽量简洁。
   2. **box-shadow, opacity, text-shadow**， 这几个属性尽量不要用了，会影响scroll 效果。
   3. scroll 区域的宽和高一定要提前指定好，尤其是图片要注意。
   4. scroll 的 wrapper 要设置为 position:relative || absolute

* ### iScroll 核心
   iScroll 会使用很多种方法来 scroll，单纯使用的话其实不需要关心这些到底是怎么回事，iScroll已经做得很好了。
   1. 基本上会用到 transform  transition  硬件加速……
  选项 
* bounce：开启bounce 会使 scroll 的元素在触碰到边界时有一个弹跳的效果。如果是低端设备，关了会更流畅。  
*         click： 为了覆盖原始的scroll，iScroll不得不屏蔽掉一些原生的事件，比如 click。如果一定要用请显式的指定为 true。
*              官方建议使用 tap。
*         disableMouse：
*         disablePointer：
*         disableTouch：
*         eventPassthrough：如果想保留原生的水平滚轴和 iScroll 的垂直滚轴。设置这个属性为 true
*         freeScroll：如果既想开启水平滚动也想开启垂直的。（通常一边滚动另一边就locked）。设置这个属性 true
*         keyBindings：开启键盘事件
*         invertWheelDirection： 开启转换轮子的方向（鼠标事件）
*         momentum： 开启动量模式
*         mouseWheel：开启鼠标滚轮
*         preventDefault： 阻止默认事件，一般都保持为true。请不要关，除非真的明白。
*         scrollbars：是否开启 scrollbars
*         startX：默认 scroll 的初始位置是（0，0），也可以自己设置。
*         startY：
*         tap： 开启tap
     

