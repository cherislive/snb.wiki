欢迎使用SNB！

## 配置 & 准备工作
> 正常使用需要一个配置文件

> 当第一次访问页面时会下载 snb.config.js 文件并进行相应配置，此后config会被永久缓存，除非更改snb.js中的版本号后会再次下载 。也可以将config放在snb后面一同加载，但不建议这么操作。

> 需要注意的是，自动引入配置文件时，配置文件必须存在


可以用以下四种方式来设置配置文件

**1、直接引入**
```
<script src="{your path}/snb.config.js"></script>
```

**2、自动引入（没有任何操作）**
```
// snb根据页面第一个js文件的src 自动引入配置文件 '{your path}/snb.config.js'
<script src="{your path}/{your js file}.js"></script>
```

**3、设置参数***
插件会查找属性为“snb-main”的js文件，并获取该js文件的“snb-main”值或者“src”路径从而引入“snb.config.js”文件。
```
// 自动引入配置文件 '{your path}/snb.config.js'
<script snb-main src="{your path}/{your js file}.js"></script>

// 自动引入配置文件 '{setting path}/snb.config.js'
<script snb-main="{setting path}" src="{your path}/{your js file}.js"></script>
```

**4、手动配置参数***
```
<script>
snb.config.baseUrl = ''
</script>
```




## 更多功能
请在右侧page区查询你要使用的功能

