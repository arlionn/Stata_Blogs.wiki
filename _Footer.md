
&emsp;

> **Source：** http://www.princeton.edu/~otorres/Stata/

&emsp;
[![2019暑期Stata现场班，7.17-26日，北京，连玉君+刘瑞明 主讲](https://upload-images.jianshu.io/upload_images/7692714-321b9566d51e2db2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)](https://gitee.com/arlionn/Course/blob/master/2019%E6%9A%91%E6%9C%9FStata%E7%8E%B0%E5%9C%BA%E7%8F%AD.md)

> #### [2019暑期Stata现场班，7.17-26日，北京，连玉君+刘瑞明 主讲](https://gitee.com/arlionn/Course/blob/master/2019%E6%9A%91%E6%9C%9FStata%E7%8E%B0%E5%9C%BA%E7%8F%AD.md)


&emsp;
- Stata连享会 [精品专题](https://gitee.com/arlionn/stata_training/blob/master/README.md)  || [精彩推文](https://github.com/arlionn/stata/blob/master/README.md)

[![](https://upload-images.jianshu.io/upload_images/7692714-8b1fb0b5068487af.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)](https://gitee.com/arlionn/Course/blob/master/README.md)


## Index

*  **[FAQ page](http://www.princeton.edu/~otorres/Stata/faq.html)**
*  **[What to do first?](http://www.princeton.edu/~otorres/Stata/ascii.htm#screen)**
   *   [Stata’s screen](http://www.princeton.edu/~otorres/Stata/ascii.htm#screen)
   *   [Create a log file](http://www.princeton.edu/~otorres/Stata/ascii.htm#log)
   *   [Set a working directory](http://www.princeton.edu/~otorres/Stata/ascii.htm#directory)
   *   [Allocate memory](http://www.princeton.edu/~otorres/Stata/ascii.htm#memory)
   *   [Open a Stata file](http://www.princeton.edu/~otorres/Stata/ascii.htm#open)
*  **[From Excel to Stata](http://www.princeton.edu/~otorres/Stata/excel.htm)**
   *   [The "quickie" way](http://www.princeton.edu/~otorres/Stata/excel.htm#quickie)
   *   [The "insheet" way](http://www.princeton.edu/~otorres/Stata/excel.htm#insheet)
*  **[Data as *.txt, *.dat, *.raw, etc.](http://www.princeton.edu/~otorres/Stata/ascii.htm#1)**
   *   [ASCII data (using Stata infix, infile)](http://www.princeton.edu/~otorres/Stata/ascii.htm#1) 
   *   [Running a dictionary file](http://www.princeton.edu/~otorres/Stata/ascii.htm#2)
   *   [ASCII data (using SPSS)](http://www.princeton.edu/~otorres/Stata/ascii.htm#syntax)
   *   [Data from portable SPSS](http://www.princeton.edu/~otorres/Stata/ascii.htm#3)
*  **[Dealing with zip files (compressed)](http://www.princeton.edu/~otorres/Stata/ascii.htm#zip)**
*  **[Data manipulation](http://www.princeton.edu/~otorres/Stata/Reshape.htm)**
   *   [Reshape](http://www.princeton.edu/~otorres/Stata/Reshape)
       1.  [Preparing the data](http://www.princeton.edu/~otorres/Stata/Reshape#prepare)
       2.  [Wide to long](http://www.princeton.edu/~otorres/Stata/Reshape#long)
       3.  [Long to wide](http://www.princeton.edu/~otorres/Stata/Reshape#wide)
   *   [Merge / Append / Reclink](http://www.princeton.edu/~otorres/Stata/merge)
   *   [Adding value labels](http://www.princeton.edu/~otorres/Stata/ascii.htm#labels)
   *   [Adding variable names](http://www.princeton.edu/~otorres/Stata/excel.htm#label)
   *   [Rename](http://www.princeton.edu/~otorres/Stata/dofile.htm#rename)
   *   [String to numeric (destring)](http://www.princeton.edu/~otorres/Stata/ascii.htm#numeric)
   *   [Value to missing](http://www.princeton.edu/~otorres/Stata/ascii.htm#missing)
   *   [Date variables](http://www.princeton.edu/~otorres/Stata/ascii.htm#date)
       1.  [d-m-yy](http://www.princeton.edu/~otorres/Stata/ascii.htm#date1)
       2.  [m/d/yyyy](http://www.princeton.edu/~otorres/Stata/ascii.htm#date2)
       3.  [yyyymd](http://www.princeton.edu/~otorres/Stata/ascii.htm#date3)
       4.  [Deconstructing](http://www.princeton.edu/~otorres/Stata/ascii.htm#date4)
       5.  [String with day of the week](http://www.princeton.edu/~otorres/Stata/ascii.htm#week)
   *   [Time variables](http://www.princeton.edu/~otorres/Stata/ascii.htm#time)
   *   [Combining date/time variables](http://www.princeton.edu/~otorres/Stata/ascii.htm#datetime)
   *   [Foreach (looping vars)](http://www.princeton.edu/~otorres/Stata/dofile.htm#foreach)
   *   [Forvalues (looping values)](http://www.princeton.edu/~otorres/Stata/dofile.htm#forvalues)
   *   [Moving average for panel data](http://www.princeton.edu/~otorres/Stata/ascii.htm#moving)
   *   [Sort variables (alphabetical)](http://www.princeton.edu/~otorres/Stata/ascii.htm#order)

###   **Dealing with string variables**

   *   [Text to numbers: encodecommand](http://www.princeton.edu/~otorres/Stata/dofile.htm#encode)
   *   [Extracting from numeric or string combination (regexr)](http://www.princeton.edu/~otorres/Stata/ascii.htm#extracting)
   *   [Deconstructing a numeric variable (substr)](http://www.princeton.edu/~otorres/Stata/ascii.htm#substr)
   *   [Dropping observations using a string variable(regexm)](http://www.princeton.edu/~otorres/Stata/ascii.htm#drop)

###  **Publishing regression output**

   *   [Outreg2 (with F-tests)](http://www.princeton.edu/~otorres/Stata/publish.htm#ftest)
   *   [Outreg2 with Ivreg](http://www.princeton.edu/~otorres/Stata/publish.htm#ivreg)
   *   [Selecting variables](http://www.princeton.edu/~otorres/Stata/publish.htm#selected)
   *   [**Start exploring your data**](http://www.princeton.edu/~otorres/Stata/ascii.htm#explore)
   *   [Describing the data](http://www.princeton.edu/~otorres/Stata/ascii.htm#describe)
   *   [The list command](http://www.princeton.edu/~otorres/Stata/ascii.htm#list)
   *   [The summarize command](http://www.princeton.edu/~otorres/Stata/ascii.htm#summarize)
   *   [Estimating percentiles](http://www.princeton.edu/~otorres/Stata/ascii.htm#percentiles)
   *   [Getting a codebook](http://www.princeton.edu/~otorres/Stata/ascii.htm#codebook)
   *   [Counting panels (panel data)](http://www.princeton.edu/~otorres/Stata/ascii.htm#count)
   *   Basic commands
        1.  [Frequencies (tab)](http://www.princeton.edu/~otorres/Excel/excelstata.htm#tab)
        2.  [Crosstabs (tab)](http://www.princeton.edu/~otorres/Excel/excelstata.htm#crosstab)
        3.  [Multiple frequencies (tab1)](http://www.princeton.edu/~otorres/Excel/excelstata.htm#tab1)
        4.  [Descriptive statistics (tabstat)](http://www.princeton.edu/~otorres/Excel/excelstata.htm#tabstat)
        5.  [Tab/summ](http://www.princeton.edu/~otorres/Excel/excelstata.htm#tabsum)
        6.  [Proper](http://www.princeton.edu/~otorres/Excel/excelstata.htm#proper1)
   *   [One-way ANOVA](http://www.princeton.edu/~otorres/Excel/excelstata.htm#anova1)
   *   [Rolling standard deviation](http://www.princeton.edu/~otorres/Excel/excelstata.htm#rollingsd)
   *   [t-test](http://www.princeton.edu/~otorres/Stata/ttest.htm)
   *   [Checking for outliers](http://www.princeton.edu/~otorres/Stata/ascii.htm#outliers)
   *   [Testing interactions (Stata11+)](http://www.princeton.edu/~otorres/Stata/ascii.htm#interactions)
   *   [Some graphs](http://www.princeton.edu/~otorres/Excel/excelstata.htm#graph1)
           1.  [Scatter](http://www.princeton.edu/~otorres/Excel/excelstata.htm#scatter)
           1.  [Regression](http://www.princeton.edu/~otorres/Excel/excelstata.htm#regression)
           2.  [Quadrants](http://www.princeton.edu/~otorres/Excel/excelstata.htm#quadrant)
           3.  [Histogram](http://www.princeton.edu/~otorres/Excel/excelstata.htm#histogram)
           4.  [Bar](http://www.princeton.edu/~otorres/Excel/excelstata.htm#bar)
           5.  [Categorical](http://www.princeton.edu/~otorres/Excel/excelstata.htm#categorical)
*  **[Factor Analysis](http://www.princeton.edu/~otorres/Factor.pdf)**
*  **[Interpretation (regression with logarithms)](http://www.princeton.edu/~otorres/Stata/inference.htm)**
*  **[Descriptive Statistics (Excel/Stata/R)](http://www.princeton.edu/~otorres/Excel)**
*  **[Linear regression](http://www.princeton.edu/~otorres/Regression101.pdf) (Stata)**
*  **[Linear regression](http://www.princeton.edu/~otorres/Regression101R.pdf) (R)**
*  **[Panel data (fixed/random effects)](http://www.princeton.edu/~otorres/Panel101.pdf)(Stata)**
*  **[Panel data (fixed/random effects)](http://www.princeton.edu/~otorres/Panel101R.pdf)(R)**
*  **[Multilevel analysis](http://www.princeton.edu/~otorres/Multilevel101.pdf)**
*  **[Data preparation & Descriptive Statistics](http://www.princeton.edu/~otorres/DataPrep101.pdf)**
*  **[Finding data (w/comments on crafting research questions)](http://www.princeton.edu/~otorres/FindingData101.pdf)**
*  **[Times Series](http://www.princeton.edu/~otorres/TS101.pdf)**
*  **[Logit regression & Ordered logit regression](http://www.princeton.edu/~otorres/Logit.pdf)**
*  **[Factor analysis](http://www.princeton.edu/~otorres/Factor.pdf)**
*  **[Notes on Exploring Data using R and Stata](http://www.princeton.edu/~otorres/RStata.pdf)**
*  **[Programming in Stata (do-files)](http://www.princeton.edu/~otorres/Stata/dofile.htm)**
   *   [Do-file definition](http://www.princeton.edu/~otorres/Stata/dofile.htm#definition)
   *   [Do-file Hello1.do](http://www.princeton.edu/~otorres/Stata/dofile.htm#hello)
   *   [Reading data: Read1.do (using infile, ascii data)](http://www.princeton.edu/~otorres/Stata/dofile.htm#read1)
   *   [Reading data: Read2.do (using insheet, excel data)](http://www.princeton.edu/~otorres/Stata/dofile.htm#read2)
   *   [Reading data: Read2.do (keeping vars)](http://www.princeton.edu/~otorres/Stata/dofile.htm#read2a)
   *   [Reading multiple files: Read3.do (using macros)](http://www.princeton.edu/~otorres/Stata/dofile.htm#read3)
   *   [Converting F to C: Convert.do (example using macros)](http://www.princeton.edu/~otorres/Stata/dofile.htm#convert)
   *   [Looping](http://www.princeton.edu/~otorres/Stata/dofile.htm#looping)
   *   [Generate and summarize (z-values example)](http://www.princeton.edu/~otorres/Stata/dofile.htm#generate)
   *   [Encode command](http://www.princeton.edu/~otorres/Stata/dofile.htm#encode)
   *   [While command](http://www.princeton.edu/~otorres/Stata/dofile.htm#while)
   *   [Foreach command (looping, zvalue.do, macros)](http://www.princeton.edu/~otorres/Stata/dofile.htm#foreach)
   *   [Forvalues command (looping, line.do, macros, graph)](http://www.princeton.edu/~otorres/Stata/dofile.htm#forvalues)
*  **[Exercise](http://www.princeton.edu/~otorres/Stata/test.htm)**
*  **[References](http://www.princeton.edu/~otorres/Stata/references.htm)**
*  **[Stata on PU Networks](http://www.princeton.edu/~otorres/Stata/stataaccess.pdf)**


>#### 关于我们

- 【**Stata 连享会(公众号：StataChina)**】由中山大学连玉君老师团队创办，旨在定期与大家分享 Stata 应用的各种经验和技巧。
- 公众号推文同步发布于 [CSDN-Stata连享会](https://blog.csdn.net/arlionn) 、[简书-Stata连享会](http://www.jianshu.com/u/69a30474ef33) 和 [知乎-连玉君Stata专栏](https://www.zhihu.com/people/arlionn)。可以在上述网站中搜索关键词`Stata`或`Stata连享会`后关注我们。
- 点击推文底部【阅读原文】可以查看推文中的链接并下载相关资料。
- Stata连享会 [精品专题](https://gitee.com/arlionn/stata_training/blob/master/README.md)  || [精彩推文](https://github.com/arlionn/stata/blob/master/README.md)

>#### 联系我们

- **欢迎赐稿：** 欢迎将您的文章或笔记投稿至`Stata连享会(公众号: StataChina)`，我们会保留您的署名；录用稿件达`五篇`以上，即可**免费**获得 Stata 现场培训 (初级或高级选其一) 资格。
- **意见和资料：** 欢迎您的宝贵意见，您也可以来信索取推文中提及的程序和数据。
- **招募英才：** 欢迎加入我们的团队，一起学习 Stata。合作编辑或撰写稿件五篇以上，即可**免费**获得 Stata 现场培训 (初级或高级选其一) 资格。
- **联系邮件：** StataChina@163.com

>#### 往期精彩推文
- [Stata连享会推文列表](https://www.jianshu.com/p/de82fdc2c18a) 
- Stata连享会 [精品专题](https://gitee.com/arlionn/stata_training/blob/master/README.md)  || [精彩推文](https://github.com/arlionn/stata/blob/master/README.md)

[![](https://upload-images.jianshu.io/upload_images/7692714-8b1fb0b5068487af.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)](https://gitee.com/arlionn/Course/blob/master/README.md)



---
![欢迎加入Stata连享会(公众号: StataChina)](http://upload-images.jianshu.io/upload_images/7692714-60fdaa44c2021a0d.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240 "扫码关注 Stata 连享会")
