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
<td>varchar</td>
<td>36</td>
<td>uc_id(主键)</td>
</tr>
<tr>
<td>uc_uid</td>
<td>varchar</td>
<td>36</td>
<td>用户id(外键)</td>
</tr>
<tr>
<td>uc_cpid</td>
<td>varchar</td>
<td>36</td>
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
  `uc_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `uc_uid` varchar(36) COLLATE utf8_bin NOT NULL,
  `uc_status` tinyint(2) DEFAULT '0',
  `uc_cpid` varchar(36) COLLATE utf8_bin NOT NULL,
  PRIMARY KEY (`uc_id`),
  KEY `uc_uid` (`uc_uid`),
  KEY `uc_cpid` (`uc_cpid`),
  CONSTRAINT `uc_cpid` FOREIGN KEY (`uc_cpid`) REFERENCES `coupon` (`cp_id`),
  CONSTRAINT `uc_uid` FOREIGN KEY (`uc_uid`) REFERENCES `user` (`u_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










