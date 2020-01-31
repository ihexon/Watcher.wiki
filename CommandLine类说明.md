> 这篇源码解析文档尽量做到废话少且通俗易懂，减少专业词汇的使用。

## 首先明确两个概念


**概念:参数的形式**

WatchMe 是一个命令行程序，WatchMe 接受的有效参数列表为

`--help，-h，-r，-d [directory]`

命令参数大概分为两类，**单身狗参数**，**非单身狗参数**。

`-help，-h，-r`这类单独存在的参数为**单身狗参数**，

`-d [directory]`这类需要成对出现的参数叫**非单身狗参数**

**概念二: 参数的存储形式**

单身狗和非单身狗参数都存储在一个HashTable容器中，变成符合Java HashTable标准的`[Key，Value]`组合，

如在
`--help`存入HashTable时，它会以`[Key，Value]`形式存入HashTable，也就是`[--help，true]`

有如`-r`在HashTable中的表示的是`[-r，true]`

而非单身狗则不变，如`-d /tmp/zzh`在Hashtable里变成`[-d，/tmp/zzh]`

## CommandLine 要做的事情

而 [CommandLine](https://github.com/ihexon/Watcher/blob/master/src/io/github/ihexon/CommandLine.java) 类要做的事就是**收集参数列表，并且把它们存入HashTable里**。[CommandLine](https://github.com/ihexon/Watcher/blob/master/src/io/github/ihexon/CommandLine.java)类还提供`getArgument(String keyword)`方法用于查询参数列表。


`parseArgs()`方法用于解析并存储参数列表。

[parseArgs()](https://github.com/ihexon/Watcher/blob/dfd55fa80853ecbab8378dcef389df748c4767cb/src/io/github/ihexon/CommandLine.java#L24)又调用[`parseSwitchs(args, i)`](https://github.com/ihexon/Watcher/blob/dfd55fa80853ecbab8378dcef389df748c4767cb/src/io/github/ihexon/CommandLine.java#L45)和[`parseKeywords(args, i)`](https://github.com/ihexon/Watcher/blob/dfd55fa80853ecbab8378dcef389df748c4767cb/src/io/github/ihexon/CommandLine.java#L33)解析**单身狗参**数和**非单身狗参数**，最后存入[**Hashtable<String, String> keywords**](https://github.com/ihexon/Watcher/blob/dfd55fa80853ecbab8378dcef389df748c4767cb/src/io/github/ihexon/CommandLine.java#L16)中。

基本上就是这样，具体如何解析就看代码描述。
