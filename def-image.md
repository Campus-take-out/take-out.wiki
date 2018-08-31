# 数据库字段定义
### image表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>i_id</td>
<td>varchar</td>
<td>int</td>
<td>i_id(主键自增)</td>
</tr>
<tr>
<td>i_pic</td>
<td>longblob</td>
<td>36</td>
<td>图片二进制存储</td>
</tr>
<tr>
<td>i_path</td>
<td>varchar</td>
<td>100</td>
<td>图片存储路径</td>
</tr>
<tr>
<td>i_uploadtime</td>
<td>datetime</td>
<td>4</td>
<td>图片上传时间</td>
</tr>
<tr>
<td>i_url</td>
<td>varchar</td>
<td>85</td>
<td>图片url</td>
</tr>
<tr>
<td>i_filename</td>
<td>varchar</td>
<td>45</td>
<td>图片文件名称</td>
</tr>
<tr>
<td>i_priority</td>
<td>tinyint</td>
<td>2</td>
<td>图片优先级</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `image`;
CREATE TABLE `image` (
  `i_id` int(10) NOT NULL AUTO_INCREMENT,
  `i_pic` longblob NOT NULL,
  `i_path` varchar(100) COLLATE utf8_bin NOT NULL DEFAULT '',
  `i_uploadtime` datetime(4) DEFAULT NULL,
  `i_url` varchar(85) COLLATE utf8_bin DEFAULT '',
  `i_filename` varchar(45) COLLATE utf8_bin DEFAULT '',
  `i_priority` tinyint(2) DEFAULT '0',
  PRIMARY KEY (`i_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










