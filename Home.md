Welcome to the thoth-box-data-collector wiki!

### 需求功能点：
* 根据论文结构，自动生成大纲栏，并且可以通过点击大纲栏里的项目，快速跳转到论文相关位置。
* 自动识别论文中的引用部分，并且通过点击引用，可以弹出引用论文的简要信息(标题，作者 以及 摘要)
* 或者通过点击引用，能快速跳转到文末的引用列表，并高亮对应论文，同时可以快速返回正文内容
* 提供模板化的笔记（1. 研究的问题 2. 摘要 3.想法）
* * https://zhuanlan.zhihu.com/p/29931530
* * https://blizzard.cs.uwaterloo.ca/keshav/home/Papers/data/07/paper-reading.pdf
* * http://image.sciencenet.cn/olddata/kexue.com.cn/upload/blog/file/2009/10/20091019174812440381.pdf

* 能快速将reference中的论文加入待读列表


### 后台进程功能
* 定时下载Arxiv上的论文，并且将PDF转化为HTML，完成后台的文本分析
* 定时搜索论文在Twitter的讨论数
* 抽取论文的作者，并且调用SemanticAcademic API 或从 https://api.semanticscholar.org/ 下载完整的数据库。
* 根据作者，单位的重要度来对论文进行排序
