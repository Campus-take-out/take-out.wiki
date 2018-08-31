a# 数据库字段定义
### province表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>p_id</td>
<td>int</td>
<td>10</td>
<td>p_id(主键自增)</td>
</tr>
<tr>
<td>p_name</td>
<td>varchar</td>
<td>15</td>
<td>省份名称</td>
</tr>
<tr>
<td>p_nationid</td>
<td>int</td>
<td>10</td>
<td>所属国家id(外键)</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `province`;
CREATE TABLE `province` (
  `p_id` int(10) NOT NULL AUTO_INCREMENT,
  `p_name` varchar(15) COLLATE utf8_bin NOT NULL DEFAULT '',
  `p_nation_id` int(10) NOT NULL,
  PRIMARY KEY (`p_id`),
  KEY `p_nationid` (`p_nation_id`),
  CONSTRAINT `p_nationid` FOREIGN KEY (`p_nation_id`) REFERENCES `nation` (`n_id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










