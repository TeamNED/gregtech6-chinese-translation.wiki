## 如何为这个汉化项目做贡献？
如果…………
### 汉化文件的版本落后于格雷最新版本……

1. 终端运行 `python source/gregtech/api/build.py` ，复制生成的`GregTech.lang`替换`lang/source/translated/GregTech.lang`
2. 将`lang/source`下的两个`GregTech.lang`分别更新至最新版本
3. 终端运行 `python source/gregtech/api/update.py`
4. 更新`README.md`中的版本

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
(WIP)
