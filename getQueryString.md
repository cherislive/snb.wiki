获得URL中以GET方式传输的参数
***
  * @param {String} 要获得的参数名 不传返回json数据 传值 返回key对应的Value
  * @return {String} 指定参数名的值

```
snb.getQueryString(); // 返回json数据
snb.getQueryString("name"); //  返回key对应的Value
```