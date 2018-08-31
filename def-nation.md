a# 数据库字段定义
### nation表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>n_id</td>
<td>int</td>
<td>10</td>
<td>n_id(主键自增)</td>
</tr>
<tr>
<td>n_name</td>
<td>varchar</td>
<td>15</td>
<td>国家名称</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `nation`;
CREATE TABLE `nation` (
  `n_id` int(10) NOT NULL AUTO_INCREMENT,
  `n_name` varchar(15) COLLATE utf8_bin NOT NULL DEFAULT '',
  PRIMARY KEY (`n_id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










