# 数据库字段定义
### order表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>o_id</td>
<td>varchar</td>
<td>36</td>
<td>o_id(主键)</td>
</tr>
<tr>
<td>o_fid</td>
<td>varchar</td>
<td>36</td>
<td>菜品id(数组(键值对key=f_id,value=num(餐具数量))</td>
</tr>
<tr>
<td>o_mid</td>
<td>varchar</td>
<td>36</td>
<td>所属商家id(外键)</td>
</tr>
<tr>
<td>o_uid</td>
<td>varchar</td>
<td>36</td>
<td>用户id(外键)</td>
</tr>
<tr>
<td>o_tel</td>
<td>varchar</td>
<td>20</td>
<td>送餐电话(商家)</td>
</tr>
<tr>
<td>o_address</td>
<td>varchar</td>
<td>100</td>
<td>配送地址(包括地址+姓名+性别+联系方式)</td>
</tr>
<tr>
<td>o_status</td>
<td>tinyint</td>
<td>2</td>
<td>订单状态(0未接单 1商家已接单)</td>
</tr>
<tr>
<td>o_totle</td>
<td>double</td>
<td>8</td>
<td>订单总额</td>
</tr>
<tr>
<td>o_sendstatus</td>
<td>tinyint</td>
<td>2</td>
<td>配送状态(0未配送 1正在配送 2配送完成)</td>
</tr>
<tr>
<td>o_createtime</td>
<td>datetime</td>
<td>4</td>
<td>订单创建时间</td>
</tr>
<tr>
<td>o_arrivetime</td>
<td>datetime</td>
<td>4</td>
<td>订单完成送达时间</td>
</tr>
<tr>
<td>o_note</td>
<td>varchar</td>
<td>255</td>
<td>订单备注</td>
</tr>
<tr>
<td>o_paystatus</td>
<td>tinyint</td>
<td>2</td>
<td>支付状态(0未支付 1已支付 -1取消订单)</td>
</tr>
<tr>
<td>o_num</td>
<td>int</td>
<td>10</td>
<td>餐具数量</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `order`;
CREATE TABLE `order` (
  `o_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `o_fid` varchar(255) COLLATE utf8_bin DEFAULT '',
  `o_mid` varchar(36) COLLATE utf8_bin NOT NULL,
  `o_uid` varchar(36) COLLATE utf8_bin NOT NULL,
  `o_tel` varchar(25) COLLATE utf8_bin DEFAULT '',
  `o_address` varchar(255) COLLATE utf8_bin DEFAULT '',
  `o_status` tinyint(2) DEFAULT '0',
  `o_totle` double(25,0) DEFAULT '0',
  `o_sendstatus` tinyint(3) DEFAULT '0',
  `o_createtime` datetime(4) DEFAULT NULL,
  `o_arrivetime` datetime(4) DEFAULT NULL,
  `o_note` varchar(255) COLLATE utf8_bin DEFAULT '',
  `o_paystatus` tinyint(3) DEFAULT '0',
  `o_num` int(10) DEFAULT '1',
  PRIMARY KEY (`o_id`),
  KEY `o_mid` (`o_mid`),
  KEY `o_uid` (`o_uid`),
  CONSTRAINT `o_mid` FOREIGN KEY (`o_mid`) REFERENCES `merchant` (`m_id`),
  CONSTRAINT `o_uid` FOREIGN KEY (`o_uid`) REFERENCES `user` (`u_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










