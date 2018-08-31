# 数据库字段定义
### foodtype表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>ft_id</td>
<td>varchar</td>
<td>36</td>
<td>ft_id(主键)</td>
</tr>
<tr>
<td>ft_mid</td>
<td>varchar</td>
<td>36</td>
<td>菜品分类所属商家id(外键)</td>
</tr>
<tr>
<td>ft_name</td>
<td>varchar</td>
<td>25</td>
<td>分类名称</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `foodtype`;
CREATE TABLE `foodtype` (
  `ft_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `ft_mid` varchar(36) COLLATE utf8_bin NOT NULL,
  `ft_name` varchar(25) COLLATE utf8_bin NOT NULL DEFAULT '',
  PRIMARY KEY (`ft_id`),
  KEY `f_mid` (`ft_mid`),
  CONSTRAINT `ft_mid` FOREIGN KEY (`ft_mid`) REFERENCES `merchant` (`m_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










