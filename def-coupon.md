a# 数据库字段定义
### coupon表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>cp_id</td>
<td>varchar</td>
<td>36</td>
<td>cp_id(主键)</td>
</tr>
<tr>
<td>cp_mid</td>
<td>varchar</td>
<td>36</td>
<td>所属商家(外键)</td>
</tr>
<tr>
<td>cp_num</td>
<td>int</td>
<td>10</td>
<td>优惠券数量</td>
</tr>
<tr>
<td>cp_content</td>
<td>varchar</td>
<td>255</td>
<td>优惠券内容</td>
</tr>
<tr>
<td>cp_begintime</td>
<td>datetime</td>
<td>4</td>
<td>优惠券开始使用时间</td>
</tr>
<tr>
<td>cp_endtime</td>
<td>datetime</td>
<td>4</td>
<td>优惠券失效使用时间</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `coupon`;
CREATE TABLE `coupon` (
  `cp_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `cp_mid` varchar(36) COLLATE utf8_bin NOT NULL DEFAULT '0',
  `cp_num` int(10) DEFAULT '0',
  `cp_content` varchar(255) COLLATE utf8_bin DEFAULT '',
  `cp_begintime` datetime(4) DEFAULT NULL,
  `cp_endtime` datetime(4) DEFAULT NULL,
  PRIMARY KEY (`cp_id`),
  KEY `cp_mid` (`cp_mid`),
  CONSTRAINT `cp_mid` FOREIGN KEY (`cp_mid`) REFERENCES `merchant` (`m_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;</pre>










