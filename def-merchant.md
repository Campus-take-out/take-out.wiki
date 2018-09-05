# 数据库字段定义
### merchant表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>m_id</td>
<td>varchar</td>
<td>36</td>
<td>m_id(主键自增)</td>
</tr>
<tr>
<td>m_nationid</td>
<td>int</td>
<td>10</td>
<td>国家</td>
</tr>
<tr>
<td>m_cityid</td>
<td>int</td>
<td>10</td>
<td>城市</td>
</tr>
<tr>
<td>m_provinceid</td>
<td>int</td>
<td>10</td>
<td>省份</td>
</tr>
<tr>
<td>m_name</td>
<td>varchar</td>
<td>100</td>
<td>商家名称</td>
</tr>
<tr>
<td>m_avatarurl</td>
<td>varchar</td>
<td>100</td>
<td>商家图片地址</td>
</tr>
<tr>
<td>m_description</td>
<td>varchar</td>
<td>255</td>
<td>商家描述</td>
</tr>
<tr>
<td>m_type</td>
<td>tinyint</td>
<td>4</td>
<td>商家类型(0快餐便当 1果蔬生鲜 2料理 3甜品饮品)</td>
</tr>
<tr>
<td>m_address</td>
<td>varchar</td>
<td>100</td>
<td>商家地址</td>
</tr>
<tr>
<td>u_lon</td>
<td>double</td>
<td>8</td>
<td>地址经度</td>
</tr>
<tr>
<td>u_lat</td>
<td>double</td>
<td>8</td>
<td>地址纬度</td>
</tr>
<tr>
<td>m_tel</td>
<td>varchar</td>
<td>20</td>
<td>商家联系电话</td>
</tr>
<tr>
<td>m_evaluate</td>
<td>double</td>
<td>8</td>
<td>商家总评</td>
</tr>
<tr>
<td>m_rank</td>
<td>tinyint</td>
<td>3</td>
<td>商家等级(0普通 1黄金 2钻石)</td>
</tr>
<tr>
<td>m_begintime</td>
<td>varchar</td>
<td>100</td>
<td>营业开始时间</td>
</tr>
<tr>
<td>m_endtime</td>
<td>varchar</td>
<td>100</td>
<td>营业结束时间</td>
</tr>
<tr>
<td>m_status</td>
<td>tinyint</td>
<td>2</td>
<td>商家状态(0营业 1休息)</td>
</tr>
<tr>
<td>m_avatime</td>
<td>int</td>
<td>11</td>
<td>送餐平均时间</td>
</tr>
<tr>
<td>m_price</td>
<td>double</td>
<td>8</td>
<td>起送价</td>
</tr>
<tr>
<td>m_sendprice</td>
<td>double</td>
<td>8</td>
<td>配送费</td>
</tr>
<tr>
<td>m_sale</td>
<td>int</td>
<td>255</td>
<td>月销量</td>
</tr>
<tr>
<td>m_redactivity</td>
<td>varchar</td>
<td>255</td>
<td>满减活动</td>
</tr>
<tr>
<td>m_timedelivery</td>
<td>tinyint</td>
<td>2</td>
<td>是否支持及时配送(0是 1否)</td>
</tr>
<tr>
<td>m_notice</td>
<td>varchar</td>
<td>255</td>
<td>商家公告</td>
</tr>
<tr>
<td>m_foodrating</td>
<td>double</td>
<td>18</td>
<td>食物总评</td>
</tr>
<tr>
<td>m_sendrating</td>
<td>double</td>
<td>18</td>
<td>配送总评</td>
</tr>
<tr>
<td>m_distance</td>
<td>double</td>
<td>20</td>
<td>用户与商家距离</td>
</tr>
<tr>
<td>m_key</td>
<td>varchar</td>
<td>255</td>
<td>商家关键字(用于搜索)</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `merchant`;
CREATE TABLE `merchant` (
  `m_id` varchar(36) COLLATE utf8_bin NOT NULL,
  `m_nationid` int(10) NOT NULL,
  `m_provinceid` int(10) NOT NULL,
  `m_cityid` int(10) NOT NULL,
  `m_name` varchar(10) COLLATE utf8_bin NOT NULL DEFAULT '',
  `m_avatarurl` varchar(100) COLLATE utf8_bin NOT NULL DEFAULT '',
  `m_description` varchar(255) COLLATE utf8_bin NOT NULL DEFAULT '',
  `m_type` tinyint(4) DEFAULT '0',
  `m_address` varchar(100) COLLATE utf8_bin DEFAULT '',
  `m_lon` double(18,8) DEFAULT '0.00000000',
  `m_lat` double(18,8) DEFAULT '0.00000000',
  `m_tel` varchar(20) COLLATE utf8_bin NOT NULL DEFAULT '',
  `m_evaluate` double(18,8) DEFAULT '5.00000000',
  `m_rank` tinyint(3) DEFAULT '0',
  `m_begintime` varchar(100) COLLATE utf8_bin DEFAULT '',
  `m_endtime` varchar(100) COLLATE utf8_bin DEFAULT '',
  `m_status` tinyint(2) DEFAULT '0',
  `m_avatime` int(11) DEFAULT '60',
  `m_price` double(18,8) DEFAULT '15.00000000',
  `m_sendprice` double(18,8) DEFAULT '3.50000000',
  `m_sale` int(255) DEFAULT '100',
  `m_redactivity` varchar(255) COLLATE utf8_bin DEFAULT '',
  `m_timedelivery` tinyint(2) DEFAULT '0',
  `m_notice` varchar(255) COLLATE utf8_bin DEFAULT '',
  `m_foodrating` double(18,8) DEFAULT '5.00000000',
  `m_sendrating` double(18,8) DEFAULT '5.00000000',
  `m_distance` double(18,8) DEFAULT '0.00000000',
  `m_key` varchar(255) COLLATE utf8_bin DEFAULT '',
  PRIMARY KEY (`m_id`),
  KEY `m_nationid` (`m_nationid`),
  KEY `m_provinceid` (`m_provinceid`),
  KEY `m_cityid` (`m_cityid`),
  CONSTRAINT `m_cityid` FOREIGN KEY (`m_cityid`) REFERENCES `city` (`c_id`),
  CONSTRAINT `m_nationid` FOREIGN KEY (`m_nationid`) REFERENCES `nation` (`n_id`),
  CONSTRAINT `m_provinceid` FOREIGN KEY (`m_provinceid`) REFERENCES `province` (`p_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










