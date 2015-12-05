Use [CamelCase](https://en.wikipedia.org/wiki/CamelCase). :camel:

## Basic naming conventions

Identifier type | Examples
--------------- | --------------
Classes / Files | `class Raster;` `class ImageSprite;`
Methods         | `run();` `runFast();` `getBackground();`
Variables       | `int i;` `char c;` `float myWidth;`
Constants       | `static final int MAX_PARTICIPANTS = 10;`

## Data base table naming conventions

### Data base name: `OTSDB`

### UserInfo

Description | Key name
----------- | ---
用户主键 | UserInfoID
用户昵称 | NickName
密码 | Password
邮箱 | Mail
年级 | Grade

### Article

Description | Key name
----------- | ---
文章主键 | ArticleID
文章标题 | Title
作者 | Author
创建时间 | CreateDate
内容 | Content

### Exam
Description | Key name
----------- | ---
题目编号 | ExamID
考试科目 | ExamName
考试题目 | Problem
题目属性| ProblemProperty
第一个选项 | First
第二个选项 | Second
第三个选项 | Third
第四个选项 | Fourth
题目答案 | Answer
题目分数 | Score

### ExamList
Description | Key name
----------- | ---
年级 | Grade
考试科目 | ExamName
考试时间 | StartTime
考试时长 | Duration