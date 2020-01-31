## 首先明确一个概念

Control类内的变量(Fields)是实际上控制WatchMe运行行为的参数变量

Control类需要传入ControlOverrides类进行初始化。

## Control类做的事情

[Control](https://github.com/ihexon/Watcher/blob/master/src/io/github/ihexon/utils/control/Control.java)类内的变量(Fields)实际上控制WatchMe运行行为。

[`initSingleton(ControlOverrides overrides)`](https://github.com/ihexon/Watcher/blob/dfd55fa80853ecbab8378dcef389df748c4767cb/src/io/github/ihexon/utils/control/Control.java#L20)方法使用ControlOverrides类的getXXX方法设置Control类内的控制变量。


如
```
this.dir = overrides.getPath();// 
得到dir变量
this.recursive = overrides.getRecurse();// 得到recursive变量

```

静态[`public static Control getSingleton()`](https://github.com/ihexon/Watcher/blob/dfd55fa80853ecbab8378dcef389df748c4767cb/src/io/github/ihexon/utils/control/Control.java#L16)方法用于获取Control类的静态实例。

具体看代码.....
