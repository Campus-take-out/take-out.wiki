# 数据库字段定义
### map表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>m_id</td>
<td>int</td>
<td>10</td>
<td>m_id(主键)</td>
</tr>
<tr>
<td>m_mid</td>
<td>varchar</td>
<td>36</td>
<td>所属商家id(外键)</td>
</tr>
<tr>
<td>m_name</td>
<td>varchar</td>
<td>255</td>
<td>商家名/菜品名</td>
</tr>
<tr>
<td>m_mapping</td>
<td>varchar</td>
<td>255</td>
<td>商家名关键字/菜品名关键字(搜索匹配)</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `map`;
CREATE TABLE `map` (
  `m_id` int(10) NOT NULL AUTO_INCREMENT,
  `m_name` varchar(255) COLLATE utf8_bin DEFAULT '',
  `m_mid` varchar(36) COLLATE utf8_bin DEFAULT NULL,
  `m_mapping` varchar(255) COLLATE utf8_bin DEFAULT '',
  PRIMARY KEY (`m_id`),
  KEY `m_mid` (`m_mid`),
  CONSTRAINT `m_mid` FOREIGN KEY (`m_mid`) REFERENCES `merchant` (`m_id`)
) ENGINE=InnoDB AUTO_INCREMENT=32 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










