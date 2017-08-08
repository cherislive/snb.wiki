判断是否为空对象，与jQuery.isEmptyObject功能相似
***
   * @param   {Object}  要检测的对象
   * @return  {Boolean} 是否为空对象

```
var o = {};
var o1 = {a: 1};
snb.isEmptyObject(o); // true
snb.isEmptyObject(o1); // false
```