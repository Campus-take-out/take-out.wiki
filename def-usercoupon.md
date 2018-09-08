# 数据库字段定义
### usercoupon表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>uc_id</td>
<td>int</td>
<td>10</td>
<td>uc_id(主键)</td>
</tr>
<tr>
<td>uc_uid</td>
<td>int</td>
<td>10</td>
<td>用户id(外键)</td>
</tr>
<tr>
<td>uc_cpid</td>
<td>int</td>
<td>10</td>
<td>优惠券id(外键)</td>
</tr>
<tr>
<td>uc_status</td>
<td>tinyint</td>
<td>2</td>
<td>优惠券状态(0有效 1失效 -1已使用)</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `usercoupon`;
CREATE TABLE `usercoupon` (
  `uc_id` int(10) NOT NULL AUTO_INCREMENT,
  `uc_uid` int(10) NOT NULL,
  `uc_status` tinyint(2) DEFAULT '0',
  `uc_cpid` int(10) NOT NULL,
  PRIMARY KEY (`uc_id`),
  KEY `uc_uid` (`uc_uid`),
  KEY `uc_cpid` (`uc_cpid`),
  CONSTRAINT `uc_cpid` FOREIGN KEY (`uc_cpid`) REFERENCES `coupon` (`cp_id`),
  CONSTRAINT `uc_uid` FOREIGN KEY (`uc_uid`) REFERENCES `user` (`u_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










