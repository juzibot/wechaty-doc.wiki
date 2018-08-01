docsify对于竖线|在表格中的转义解析有问题，因为markdown的表格分割也是靠竖线，jsdoc2md默认的转义是\|

解决方法是换成html的coded character &#124;

docsify的sidebar，如果两个不同路径产生了同样的sidebar（或者说TOC目录？），则，第二次加载的就会失败

复现：中文api是copy的英文的api，所以目录结果一样，但是路径不同/api/ vs /zh/api/，所以如果点开了其中一个（英文后者中文），然后再点开第二个的api，则sidebar就加载不出来

解决方法（暂时）是修改了所有中文的页面的标题，例如Contact叫Contact类，API改叫API文档

#8 docsify不会出现表格的空单元（github可以）