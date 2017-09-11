# js属性操作
属性名   属性值   读 写
## get元素的css  
1、ele.style  只能得到行内样式 得不到<style></style>和通过link的样式

2、ele.getComputedStyle   可以得到元素的最终的样式  包括<style></style>和通过link的样式

3、IE独有的  ele.currentStyle  来得到样式

