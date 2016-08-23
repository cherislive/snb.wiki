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
  /**
   * 判断undefined
   * @param {*} 任意字符类型
   * @return {string} 数据类型是否undefined.
  */
  snb.isDef(val);

  /**
   * 判断null
   * @param {*} 任意字符类型
   * @return {boolean} 数据类型是否null
  */
  snb.isNull(val);


  /**
   * 判断array
   * @param {*} 任意字符类型
   * @return {boolean} 数据类型是否array.
  */
  snb.isArray(val);

  /**
   * 判断looks like an array
   * @param {*} 任意字符类型
   * @return {boolean} 数据类型是否array.
  */
  snb.isArrayLike(val);

  /**
   * 检测空字符
   * @param {string} 要检测的字符串
   * @return  {Boolean}  返回结果
  */
  snb.isEmpty(val);

  /**
   * 检测String
   * @param {string} 要检测的字符串
   * @return  {Boolean}  返回结果
  */
  snb.isString(val);

  /**
   * 检测字母（大小写）
   * @param {string} 要检测的字符串
   * @return  {Boolean}  返回结果
  */
  snb.isAlpha(val);

  /**
   * 检测数字
   * @param {string} 要检测的字符串
   * @return  {Boolean}  返回结果
  */
  snb.isNumber(val);

  /**
   * Returns true if the specified value is a function.
   * @param {*} val Variable to test.
   * @return {boolean} Whether variable is a function.
   */
  snb.isFunction(val);


  /**
   * Returns true if the specified value is an object.  This includes arrays and
   * functions.
   * @param {*} val Variable to test.
   * @return {boolean} Whether variable is an object.
   */
  snb.isObject(val);


  /**
   * 检测字母+数字
   * @param {string} 要检测的字符串
   * @return  {Boolean}  返回结果
  */
  snb.isAlphaNumber(val);


  /**
   * 检测空格
   * @param {string} 要检测的字符串
   * @return  {Boolean}  返回结果
  */
  snb.isSpace(val);
