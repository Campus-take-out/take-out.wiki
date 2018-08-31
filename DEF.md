a# 数据库字段定义
### api表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>id</td>
<td>int</td>
<td>10</td>
<td>主键id</td>
</tr>
<tr>
<td>url</td>
<td>varchar</td>
<td>30</td>
<td>接口地址</td>
</tr>
<tr>
<td>name</td>
<td>varchar</td>
<td>30</td>
<td>接口名称</td>
</tr>
<tr>
<td>create_time</td>
<td>datetime</td>
<td>4</td>
<td>接口创建时间</td>
</tr>
<tr>
<td>update_time</td>
<td>datetime</td>
<td>4</td>
<td>接口更新时间</td>
</tr>
</table>
<h3>sql</h3>
<pre>
CREATE TABLE `api` (
  `id` int(10) NOT NULL AUTO_INCREMENT,
  `url` varchar(30) COLLATE utf8_bin NOT NULL DEFAULT '',
  `create_time` datetime(4) NOT NULL,
  `update_time` datetime(4) NOT NULL,
  `name` varchar(30) COLLATE utf8_bin NOT NULL DEFAULT '',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










