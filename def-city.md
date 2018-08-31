# 数据库字段定义
### city表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>c_id</td>
<td>int</td>
<td>10</td>
<td>c_id(主键,自增)</td>
</tr>
<tr>
<td>c_name</td>
<td>varchar</td>
<td>15</td>
<td>城市名称</td>
</tr>
<tr>
<td>c_provinceid</td>
<td>int</td>
<td>10</td>
<td>所属省份id(外键)</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `city`;
CREATE TABLE `city` (
  `c_id` int(10) NOT NULL AUTO_INCREMENT,
  `c_name` varchar(15) COLLATE utf8_bin NOT NULL,
  `c_provinceid` int(10) NOT NULL,
  PRIMARY KEY (`c_id`),
  KEY `c_provinceid` (`c_provinceid`),
  CONSTRAINT `c_provinceid` FOREIGN KEY (`c_provinceid`) REFERENCES `province` (`p_id`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;</pre>

