# Git开发流程

为规范化开发,本文将介绍GitHub上的开发流程

项目的主页如下图所示

![image-20211208155706081](https://fan-ziqi.oss-cn-beijing.aliyuncs.com/img/image-20211208155706081.png)

## 分支

分支在这里看,不同版本对应不同分支

![image-20211208155823737](https://fan-ziqi.oss-cn-beijing.aliyuncs.com/img/image-20211208155823737.png)

## 问题

Issues目前有三个标签,分别为

![image-20211208160505954](https://fan-ziqi.oss-cn-beijing.aliyuncs.com/img/image-20211208160505954.png)

组织内的任何人都可以在此提交代码bug或新功能特性,这些issues会被同步到projects中,下文会提及

## 合并

每位开发者均fork此仓库到自己的主页下,开发时均提交到自己的仓库,每一个重大改动或新功能增加后,通过Pull request请求合并到主仓,经审核后合并.

## 项目

在主页的`Projects`下有一个`MiaoHui-New-Board-Project`项目,此项目下有三个看板,分别为`To do`,`In progress`,`Done`

![image-20211208160851633](https://fan-ziqi.oss-cn-beijing.aliyuncs.com/img/image-20211208160851633.png)

新issues会自动同步到`To do`,合并代码后关联对应issue即可自动将`To do`中的对应内容移至`Done`

也可手动增加各个看板中的项目.

## 发布

版本代号为`v1.5.0`,在项目主页右面的Releases中可以点开下载源码,这里也可以放打包好的固件

![image-20211208155925501](https://fan-ziqi.oss-cn-beijing.aliyuncs.com/img/image-20211208155925501.png)

## 讨论

这里可以畅所欲言.

![image-20211208161730748](https://fan-ziqi.oss-cn-beijing.aliyuncs.com/img/image-20211208161730748.png)

## WIKI

这里可以放置教程及文档