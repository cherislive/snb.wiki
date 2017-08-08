倒计时
***
   * @param   {Integer}  当前到结束的时间差
   * @param   {Integer}  唯一索引，当存在多个倒计时时区分
   * @param   {Function} 显示回调方法，将传入时分秒等信息
   * @param   {Function} 倒计时结束的回调方法

```
snb.countDown(1000 * 10, 99,
  function (day, hour, minute, second) {
    console.log(day, hour, minute, second); // 0 "00" "00" "06"
  },
  function (index) {
    console.log(index) // 99
  }
);
```