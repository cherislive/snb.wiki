检测数据类型
***
  * @param {*} 任意字符类型
  * @return {string} 数据类型.

```
snb.typeOf();  // "undefined"
snb.typeOf('ss');  // "String"
snb.typeOf([]);   // "array"
snb.typeOf({});  // "object"
```

***
  * @param {*} 任意字符类型
  * @return {string} 数据类型是否undefined.
```
  snb.isDef(val);       // 判断undefined
  snb.isNull(val);      // 判断null
  snb.isArray(val);     // 判断array
  snb.isArrayLike(val); // 判断looks like an array
  snb.isEmpty(val);     // 检测空字符
  snb.isString(val);    // 检测String
  snb.isAlpha(val);     // 检测字母（大小写）
  snb.isNumber(val);    // 检测数字
  snb.isFunction(val);  // 检测function
  snb.isObject(val);    // 检测Object
  snb.isAlphaNumber(val); // 检测字母+数字
  snb.isSpace(val);     // 检测空格
```
