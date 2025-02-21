This documation is for volunteers who joined digitalization of _中国歌谣集成福建卷・福州市鼓楼区分卷_ (福州鼓楼区民间文学三集成编委会, 1989).

___

## 报名

如果有兴趣参与本书的电子化，请在本库的[issue区](https://github.com/MindongLab/foochow-idioms-data/issues)留言，或联系项目统筹人[山月](https://github.com/Guanchishan)。

## 项目内容

感谢参与本书电子化。除本文档外，还会分发四个文件：

![两份录入必需的文件。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250103332.png)

以及所分配页面的图片版及其OCR识别文字。如果浏览图片会比浏览pdf文件更方便，则可以利用图片。

需要做的，便是将pdf文件内分工的内容录入xlsx文件内。

打开xlsx文件，会看到栏头如下：

![录入表单的栏头。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250105976.png)

以下逐项解释。

## 录入表单格式

### 标题

![此图意在说明标题在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250109253.png)

可见“赞农曲”为标题，如图，则录入`赞农曲`。

### 副标题

![此图意在说明副标题在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250251795.png)

有时在标题下方，可见被括弧括起来的副标题。则略去括号，将副标题录入。

如果出现被括弧括起来的文本有一个以上的情况，如图。

![被括弧括起来的文本有一个以上的情况。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202109050049479.png)

则舍弃“二首”。因为通过合理填写[节标题](https://github.com/MindongLab/foochow-idioms-data/wiki/Digitalization-of-Gu-Lau-folk#%E8%8A%82%E6%A0%87%E9%A2%98)，读者能够明白该题目下有两首歌谣。

### 节标题

有时会有同题的多节独立歌谣，如图。

![数字编号的同题的多节歌谣。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250322880.png)

则将`节标题`填为`一`、`二`等。

注意，有时有些长篇歌谣有分节，但是各节之间有承接关系，如下图。

![各节之间有承接关系的长诗。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250335906.png)

则不视为同题的多节独立歌谣，正文全部内容都录进同一个单元格内。“（一）”“（二）”等视为空行，无须录入，只需留一个空行。

一个简单的判断方式是，看标题旁边的括弧文本有没有写“五首”之类的文字。如果一则歌谣的标题是“渔船花烛结姻缘（五首）”，而下文有“（一）”“（二）”“（三）”“（四）”“（五）”的分节，则可以把它们看作五条同题的多节独立歌谣，它们的`标题`为`渔船花烛结姻缘`，副标题为`五首`，`节标题`填为`一`、`二`等。

如果不知道如何判断同题的多节独立歌谣，则在本库的[issue区](https://github.com/MindongLab/foochow-idioms-data/issues)留言，或联系项目统筹人。

### 正文

![此图意在正文在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250128792.png)

在标题下方可以看到该歌谣的正文，如图。则录入。

分行按照原书的排版。在Excel软件中，单元格内文字的分行操作方式如下：

![未分行的表格文字示意图。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250129339.png)

光标定位到需要分行的文字后边，按快捷键`Alt`+`Enter`即可。

![完成分行的表格文字示意图。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250131359.png)

有时正文中有分节的空行，如图。

![分节的空行。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250249705.png)

则同样遵照原文敲出空行。

### 方言注释

![此图意在说明方言注释在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250157496.png)

在正文下方可以看到该歌谣的方言注释，如图。若有，则录入。

录入时**不需要**按照原书的排版分行。全部录入为一行，注意正确录入编号与标点即可。

有时原书编号不作阿拉伯数字，如图。

![编号不作阿拉伯数字的例子。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250308330.png)

录入时则直接写为带圈的阿拉伯数字。

### 附记

![此图意在说明附记在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250136393.png)

在正文下方可以看到该歌谣的附记，如图。若有，则录入。

有时一些扩展信息的文段不会以“附记：”打头，如图。

![被放到末尾的附记。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250302531.png)

则仍然将对应文本录入至`附记`。

### 作者

![此图意在说明作者在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250126427.png)

在标题旁可以看到该歌谣的作者，如图。若有，则录入。

### 创作时代

![此图意在说明创作时代在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250117753.png)

在标题旁可以看到该歌谣的创作时代，如图，则录入为`唐末`。不需要录入空格。

### 采录年、月、日

![此图意在说明采录年、采录月在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250200061.png)

在方言注释、附记的下方，可以看到该歌谣的采录信息，包括采录年、月、日，如图，则分别将`采录年`录入为`1988`，`采录月`录入为`6`，`采录日`留空。

有时采录时间并不具体，如“1989年初”，则`采录年`录入为`1989`，`采录大约时间`录入为`初`，`采录月`、`采录日`留空。

### 采录地点、采录文献

![此图意在说明采录地点在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250202708.png)

在方言注释、附记的下方，可以看到该歌谣的采录信息，包括采录地点、单位等，如图，则将`采录地点`录入为`鼓楼区曲艺团`。

有时采录信息不是写为地点、单位，而是写为文献名，则`采录地点`留空，将相关信息填入`采录文献`栏。

![此图意在说明采录文献在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250244641.png)

如图，则录入`《福州民歌．1981、11》`。书名号亦一并录入。

![“民间手抄传本”。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250246436.png)

如图，则录入`民间手抄传本`。

### 供稿人

在正文、采录信息下方，有时有供稿人名氏，则录入。

### 演唱人/讲述人/口述者

![此图意在说明演唱者/讲述人/口述者在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250212532.png)

在采集信息的下方，为演唱人信息，如图，则录入其姓名。

需要注意的是，有时该信息不写为“演唱人”，而写为“演唱者”，甚至“讲述人”，或类似的名义。则同样录入于此栏。

### 讲/唱者性别、地域、年岁、学历、职业

![此图意在说明讲/唱者性别、年岁、学历、职业在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250211716.png)

在采集信息的下方，为演唱人信息，如图，则录入其`讲/唱者性别`为`男`、`讲/唱者年岁`为`47`、`讲/唱者学历`为`初中`、`讲/唱者职业`为`艺人`。

其中`讲/唱者年岁`栏只填写阿拉伯数字。

有时，学历的分句不会只写“高中”或“初中”之类的两个字，而会写为“高中毕业”等。则按照原文，录入为`高中毕业`。

如果对象被描述为“文盲”，则将`文盲`填入`讲/唱者学历`，如图。

![文盲信息的示意图。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250306255.png)

有时，地域信息会被写为“福州郊区”，如图。

![“福州郊区人”。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250233914.png)

注意，郊区是福州过去曾存在过的一个区。`讲/唱者地域`按原文填写为`福州郊区`。

有时，在讲/唱者的地域信息后，会多出一些上述未有的信息，如以下二图。

![此图意在说明讲/唱者性别、年岁、学历、职业信息的不同胪列方式。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250227698.png)

![此图亦意在说明讲/唱者性别、年岁、学历、职业信息的不同胪列方式。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250241977.png)

则录入`讲/唱者出身或职称`为`农民出身`或`副研究员`，其他如常。

### 搜集人及其性别、地域、年岁、学历、职业

在采集信息的下方，能找到搜集人及其相关信息，如图。

![此图意在说明搜集人及其性别、地域、年岁、学历、职业在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250221337.png)

则参考前文所述[演唱人/讲述人/口述者](https://github.com/MindongLab/foochow-idioms-data/wiki/Digitalization-of-Gu-Lau-folk#%E6%BC%94%E5%94%B1%E4%BA%BA/%E8%AE%B2%E8%BF%B0%E4%BA%BA/%E5%8F%A3%E8%BF%B0%E8%80%85)与[讲/唱者性别等信息](https://github.com/MindongLab/foochow-idioms-data/wiki/Digitalization-of-Gu-Lau-folk#%E8%AE%B2/%E5%94%B1%E8%80%85%E6%80%A7%E5%88%AB%E3%80%81%E5%9C%B0%E5%9F%9F%E3%80%81%E5%B9%B4%E5%B2%81%E3%80%81%E5%AD%A6%E5%8E%86%E3%80%81%E8%81%8C%E4%B8%9A)的格式，录入`搜集人`为`郑郁`，`搜集人信息`为`男`，`搜集人地域`为`福州`，`搜集人年岁`为`55`，`搜集人学历`为`高中毕业`，`搜集人职业`为`鼓楼区文化局局长`。

### 再整理者

![此图意在说明再整理者在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250231375.png)

在搜集人信息的下方，有时有加注再整理者，如图。则录入。

### 是否为对话形式

![对话形式文本一例。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250310089.png)

有时，歌谣正文有“甲：”“乙：”的字样，甚至有一些对语言、动作的描述。则在本栏填`Y`，并在录入正文时遵照原文的排版分行。

需要特别标注`是否为对话形式`的原因，是以其格式复杂，需要后期另谋处理。

### 页码

![此图意在说明页码在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250138695.png)

在每页的下方角落，可以看见该页的页码。单数页的页码在该页右下角，偶数页的在左下角。

大部分情况下，对应内容会跨页，所以需要以连接符`-`缀连起头尾两页。例如，《赞农曲》的页码为`1-2`。

Excel软件可能会把相关文本识别成月日，导致格式错乱。这时可以选中整列，右键，点击`设置单元格格式`，将单元格格式设置为`文本`，如图。

![将单元格格式设置为文本的示意图。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250142226.png)

### 辑编号

![辑标题示意图](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250132353.png)

在每辑的开头，可以看见辑编号，如图中为“一”，则录入阿拉伯数字`1`。

辑名无须录入。本书全部辑名可借[表格](https://github.com/MindongLab/foochow-idioms-data/blob/master/%E4%B8%AD%E5%9B%BD%E6%AD%8C%E8%B0%A3%E9%9B%86%E6%88%90%E7%A6%8F%E5%BB%BA%E5%8D%B7%E3%83%BB%E7%A6%8F%E5%B7%9E%E5%B8%82%E9%BC%93%E6%A5%BC%E5%8C%BA%E5%88%86%E5%8D%B7/catalog.tsv)查询。

### 章编号

![此图意在说明章编号在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250115540.png)

在每章节的开头，可以看见章编号，如图中为“一”，则录入阿拉伯数字`1`。

章节名无须录入。本书全部章名可借[表格](https://github.com/MindongLab/foochow-idioms-data/blob/master/%E4%B8%AD%E5%9B%BD%E6%AD%8C%E8%B0%A3%E9%9B%86%E6%88%90%E7%A6%8F%E5%BB%BA%E5%8D%B7%E3%83%BB%E7%A6%8F%E5%B7%9E%E5%B8%82%E9%BC%93%E6%A5%BC%E5%8C%BA%E5%88%86%E5%8D%B7/catalog.tsv)查询。

### 发表信息

![此图意在说明发表信息在一页中的相对位置。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250300932.png)

在搜集人、再整理者等信息的下方，有时会出现发表信息，如图，则录入`北京《民间文学》86年第5期发表`。

### 录入者、录入时间

每条歌谣的录入者、录入时间，请参考下图的方式填写。

![录入者、录入时间填写示意图。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250150128.png)

录入时间的格式为`YYYY-MM-DD`。即，如果月份或日期为个位数，需要添加前置0。可以选择整列，右键，点击`设置单元格格式`，将单元格格式设置为`日期`，类型选择`YYYY-MM-DD`，如图。

![选择单元格类型的界面。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250154411.png)

录入时间的填写，亦有助于后续分配电子化任务时，更加科学地向热心的志愿者们分配工作。

## 误植及其校正

原书可能有误植的情况。遇到这种情况，可在[issue区](https://github.com/MindongLab/foochow-idioms-data/issues)发起讨论，或联系项目统筹人。如若最终确定需要校正，则以`{校正前,校正后}`的格式录入。以下试举几种可能遇到的误植情况。

有时是本该写为简化字的，却作了传统汉字的情况。全书基本以简化字书写，然而会遇到植为传统汉字的情况，如图。

![误植为传统汉字的情况。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250257949.png)

则录入为`{餓,饿}`。

有时是脱字，如图：

![脱字示意](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250251795.png)

注意上图的副标题作“又名　华侨泪》”，可知前书名号被不慎脱去。则需要校正空格为前书名号，录入为`又名{　,《}华侨泪》`

## 共通信息的录入

有时，一些歌谣文本会共享一些信息。如《猫咪哥》《老鼠姆》两则之后，有如图的文段。

![共通信息一例。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250316910.png)

说明图中的信息是《猫咪哥》《老鼠姆》两则共享的。则将对应信息同时录于《猫咪哥》和《老鼠姆》。

[同题的多节歌谣](https://github.com/MindongLab/foochow-idioms-data/wiki/Digitalization-of-Gu-Lau-folk#%E8%8A%82%E6%A0%87%E9%A2%98)也会存在共享或独有信息的情况。如下图《上门守节歌》系列歌谣的一部分。

![数字编号的同题的多节歌谣。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108250322880.png)

可发现其中第二首独享一则注释。则只将对应的注释填给第二首，其余的标题、附记、采录信息、演唱者等填给《上门守节歌》全六首。

## 特殊字符

本书电子化过程中会用到以下特殊字符：

-   ①②③④⑤⑥⑦⑧⑨⑩⑪⑫⑬⑭⑮⑯⑰⑱⑲⑳
-   āáǎàâ
-   ōóǒòô
-   ēéěèê
-   īíǐìî
-   ūúǔùû
-   ǖǘǚǜ

打不出的汉字，宜善用字海网的[拼字功能](http://yedict.com/zslistlf.asp)。

如果有文字无unicode，则进行字形描述，如图。

![](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108270113088.JPG)

则作`⿰亻鞋`。

## 半、全角

![括号的示意图。](https://raw.githubusercontent.com/Guanchishan/PictureBed/master/image/202108270119183.png)

如图，则作半角括号。

## 干净的数据

如果使用Excel等软件编辑，并用在GitHub pull requests以外的方式直接将电子文档发给项目统筹人的话，则无视本章。

如是使用源代码编辑软件，则需注意在`.tsv`文件末尾留一个空行，再于GitHub pull requests。如是方便于提交时生成干净的提交报告。

## 提交方式

志愿者有两种方式提交自己的贡献。

若有GitHub账户，且熟悉其操作方式，可直接pull requests至本库。本书的电子化文档路径为`中国歌谣集成福建卷・福州市鼓楼区分卷/content.tsv`。

若非，则请直接联系项目统筹人，寻求帮助。

___

This document is published under [CC 0](https://creativecommons.org/choose/zero/).
