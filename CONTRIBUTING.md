## 如何为这个汉化项目做贡献？
如果…………
### 汉化文件的版本落后于格雷最新版本……

1. 终端运行 `python source/gregtech/api/build.py` ，复制生成的`GregTech.lang`替换`lang/source/translated/GregTech.lang`
2. 将`lang/source`下的两个`GregTech.lang`分别更新至最新版本
3. 终端运行 `python source/gregtech/api/update.py`
4. 更新`README.md`中的版本
*注意，需要Python和Pyyaml环境`
传送门：`
Python官网：https://www.python.org/`
Pyyaml：https://github.com/yaml/pyyaml`

### 我想要改进汉化翻译质量……
#### Issue
[在这个页面](https://github.com/MoHaDouBiTeam/gregtech6-chinese-translation/issues)提出issue，指出你发现的问题
#### 对于初心者——Weblate
1. 获取Weblate访问资格
2. 通过Weblate更正汉化项，更新会被不定期push到本仓库，由Travis CI进行构建
#### 通过文本编辑器
1. 通过文本编辑器更正`lang`下除了`source`文件夹以外的汉化项
2. 发送Pull Request
#### 通过正则替换器

##### 运行

终端输入`python source/gregtech/api/replace.py`即可运行，加上`-h`可以查看更多参数，所有参数相互独立。部分可选参数如下：

- `-t TRACK`，其中`TRACK`是一个正则表达式，加入该参数将追踪替换器在键匹配`TRACK`的条目上的工作状况，输出可能包含模板、词汇、
匹配信息。例如`-t S:gt.multiitem.+`将输出替换器在匹配正则表达式`S:gt.multiitem.+`的条目的工作状况。
- `-w WORKSPACE`，其中`WORKSPACE`是一系列字符串，每个字符串都是`config/division.yml`中的`name`字段中的内容。加入该参数将限制替换器的工作范围在`config/division.yml`中对应的划分区间下。例如`-w qt oredict`将替换`lang/qt`和`lang/oredict`下的内容。
- `-n N`，其中`N`为正整数，加入该参数将限制输出含调试信息的条目数量为至多N个。

##### 调整`config/patterns.yml`
(WIP)

##### 调整`config/glossary.yml`
(WIP)

##### 调整`config/exceptions.yml`
(WIP)