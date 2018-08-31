# 数据库字段定义
### recommend表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>r_id</td>
<td>varchar</td>
<td>36</td>
<td>r_id(主键)</td>
</tr>
<tr>
<td>r_mid</td>
<td>varchar</td>
<td>36</td>
<td>推荐商家id(外键)</td>
</tr>
<tr>
<td>r_begintime</td>
<td>datetime</td>
<td>4</td>
<td>推荐开始时间</td>
</tr>
<tr>
<td>r_endtime</td>
<td>datetime</td>
<td>4</td>
<td>推荐结束时间</td>
</tr>
<tr>
<td>r_url</td>
<td>varchar</td>
<td>255</td>
<td>推荐商家的url</td>
</tr>
<tr>
<td>r_image</td>
<td>varchar</td>
<td>255</td>
<td>推荐商家图片</td>
</tr>
<tr>
<td>r_content</td>
<td>varchar</td>
<td>255</td>
<td>推荐内容</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `food`;
DROP TABLE IF EXISTS `recommend`;
CREATE TABLE `recommend` (
  `r_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `r_mid` varchar(36) COLLATE utf8_bin NOT NULL,
  `r_begintime` datetime(4) NOT NULL,
  `r_endtime` datetime(4) NOT NULL,
  `r_url` varchar(255) COLLATE utf8_bin DEFAULT '',
  `r_image` varchar(255) COLLATE utf8_bin DEFAULT '',
  `r_content` varchar(255) COLLATE utf8_bin DEFAULT '',
  PRIMARY KEY (`r_id`),
  KEY `r_mid` (`r_mid`),
  CONSTRAINT `r_mid` FOREIGN KEY (`r_mid`) REFERENCES `merchant` (`m_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










