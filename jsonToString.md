将Json数据转为String
***
   * @param   {Object}  要转化的json对象
   * @param   {Boolean} 是否要进行转码以备URL传输
   * @return  {String}  转化后的字符串

```
var o = {a: 1, b: 2};
snb.jsonToString(o); // a=1&b=2
```