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

### Article

Description | Key name
----------- | ---
文章主键 | ArticleID
文章标题 | Title
作者 | Author
创建时间 | CreateDate
内容 | Content
