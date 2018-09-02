# 数据库字段定义
### evaluate表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>e_id</td>
<td>varchar</td>
<td>36</td>
<td>e_id(主键)</td>
</tr>
<tr>
<td>e_mid</td>
<td>varchar</td>
<td>36</td>
<td>商家id(外键)</td>
</tr>
<tr>
<td>e_uid</td>
<td>varchar</td>
<td>36</td>
<td>用户id(外键)</td>
</tr>
<tr>
<td>e_allrating</td>
<td>double</td>
<td>8</td>
<td>总评</td>
</tr>
<tr>
<td>e_foodrating</td>
<td>double</td>
<td>8</td>
<td>食物总评</td>
</tr>
<tr>
<td>e_sendrating</td>
<td>double</td>
<td>8</td>
<td>骑手总评</td>
</tr>
<tr>
<td>e_comment</td>
<td>varchar</td>
<td>255</td>
<td>评论</td>
</tr>
<tr>
<td>e_imgurl</td>
<td>varchar</td>
<td>255</td>
<td>评价图片(数组)</td>
</tr>
<tr>
<td>e_createtime</td>
<td>datetime</td>
<td>4</td>
<td>评价创建时间</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `evaluate`;
CREATE TABLE `evaluate` (
  `e_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `e_mid` varchar(36) COLLATE utf8_bin NOT NULL,
  `e_uid` varchar(36) COLLATE utf8_bin NOT NULL,
  `e_allrating` double(8,0) DEFAULT '0',
  `e_foodrating` double(8,0) DEFAULT '0',
  `e_sendrating` double(8,0) DEFAULT '0',
  `e_comment` varchar(255) COLLATE utf8_bin DEFAULT '',
  `e_imgurl` varchar(255) COLLATE utf8_bin DEFAULT '',
  `e_createtime` datetime(4) DEFAULT NULL,
  PRIMARY KEY (`e_id`),
  KEY `e_mid` (`e_mid`),
  KEY `e_uid` (`e_uid`),
  CONSTRAINT `e_mid` FOREIGN KEY (`e_mid`) REFERENCES `merchant` (`m_id`),
  CONSTRAINT `e_uid` FOREIGN KEY (`e_uid`) REFERENCES `user` (`u_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










