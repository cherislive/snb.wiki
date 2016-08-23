### 数组的复制
将一个数组的所有属性拷贝到另外一个数组象上去
***
   * @param   {Array} 目标数组
   * @param   {...*} var_args 源数组（将被复制的数组）.
   * @return  {Array}  合并后的数组

```
var a = [];
snb.array.extend(a, [0, 1]);
a; // [0, 1]
snb.array.extend(a, 2);
a; // [0, 1, 2]
```