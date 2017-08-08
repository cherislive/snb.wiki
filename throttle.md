### 管道节流
用于mouseover等调用频繁的优化处理
***
  * @param   {Function}  真正用于执行的方法
  * @param   {Integer}   延时
  * @return  {Function}  节流方法

```
var getUrl = 'XXX';
var t = snb.throttle(function(){
  getUrl="";
}, 3000);
t(); // 3秒后将getUrl设置为空

// 避免重复操作
var _lastState,
    _lastUrlTimeout = snb.throttle(function(){
      _lastState = "";
    },1500);
var handleClick = function (stateStr) {
  if (_lastState === stateStr) {
    return;
  }
  _lastState = stateStr
};
```