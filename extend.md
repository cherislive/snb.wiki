### 对象的复制
将一个对象的所有属属性拷贝到另外一个对象上去
***
   * @param   {Object} 目标对象
   * @param   {...Object} var_args 源对象（将被复制的对象）.
   * @return  {Object}  合并后的对象

```
var o = {};
snb.object.extend(o, {a: 0, b: 1});
o; // {a: 0, b: 1}
snb.object.extend(o, {c: 2});
o; // {a: 0, b: 1, c: 2}
```