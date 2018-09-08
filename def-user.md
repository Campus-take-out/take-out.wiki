# 数据库字段定义
### user表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>u_id</td>
<td>int</td>
<td>10</td>
<td>主键u_id</td>
</tr>
<tr>
<td>u_loginid</td>
<td>varchar</td>
<td>20</td>
<td>联系方式</td>
</tr>
<tr>
<td>u_nickname</td>
<td>varchar</td>
<td>20</td>
<td>昵称</td>
</tr>
<tr>
<td>u_name</td>
<td>varchar</td>
<td>20</td>
<td>姓名</td>
</tr>
<tr>
<tr>
<td>u_sex</td>
<td>tinyint</td>
<td>2</td>
<td>性别(0男 1女)</td>
</tr>
<tr>
<td>u_avatarurl</td>
<td>varchar</td>
<td>100</td>
<td>用户头像url</td>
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
<td>u_rank</td>
<td>tinyint</td>
<td>3</td>
<td>用户等级(0普通会员 1黄金会员 2钻石会员)</td>
</tr>
<tr>
<td>u_credit</td>
<td>int</td>
<td>25</td>
<td>积分</td>
</tr>
<tr>
<td>u_collectionurl</td>
<td>varchar</td>
<td>100</td>
<td>收藏商家url(数组)</td>
</tr>
<tr>
<td>u_address</td>
<td>varchar</td>
<td>60</td>
<td>地址</td>
</tr>
<td>u_registrtime</td>
<td>datetime</td>
<td>4</td>
<td>注册时间</td>
</tr>
<tr>
<td>u_nationid</td>
<td>int</td>
<td>10</td>
<td>国家</td>
</tr>
<tr>
<td>u_cityid</td>
<td>int</td>
<td>10</td>
<td>城市</td>
</tr>
<tr>
<td>u_provinceid</td>
<td>int</td>
<td>10</td>
<td>省份</td>
</tr>
<tr>
<td>u_day</td>
<td>int</td>
<td>10</td>
<td>日增用户数量</td>
</tr>
<tr>
<td>u_totle</td>
<td>int</td>
<td>10</td>
<td>总用户数量<td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `user`;
CREATE TABLE `user` (
  `u_id` int(10) NOT NULL AUTO_INCREMENT,
  `u_loginid` varchar(20) COLLATE utf8_bin NOT NULL DEFAULT '',
  `u_nickname` varchar(20) COLLATE utf8_bin DEFAULT '',
  `u_name` varchar(20) COLLATE utf8_bin DEFAULT '',
  `u_sex` tinyint(2) DEFAULT '0',
  `u_avatarurl` varchar(100) COLLATE utf8_bin DEFAULT '',
  `u_lon` double(18,8) DEFAULT '0.00000000',
  `u_lat` double(18,8) DEFAULT '0.00000000',
  `u_rank` tinyint(3) DEFAULT '0',
  `u_credit` int(25) DEFAULT '100',
  `u_collectionurl` varchar(100) COLLATE utf8_bin DEFAULT '',
  `u_address` varchar(60) COLLATE utf8_bin DEFAULT '',
  `u_registertime` datetime(4) DEFAULT NULL,
  `u_nationid` int(10) DEFAULT '3',
  `u_provinceid` int(10) DEFAULT '6',
  `u_cityid` int(10) DEFAULT '2122',
  `u_day` int(10) DEFAULT '0',
  `u_totle` int(10) DEFAULT '0',
  PRIMARY KEY (`u_id`),
  KEY `u_nationid` (`u_nationid`),
  KEY `u_provinceid` (`u_provinceid`),
  KEY `u_cityid` (`u_cityid`),
  CONSTRAINT `u_cityid` FOREIGN KEY (`u_cityid`) REFERENCES `city` (`c_id`),
  CONSTRAINT `u_nationid` FOREIGN KEY (`u_nationid`) REFERENCES `nation` (`n_id`),
  CONSTRAINT `u_provinceid` FOREIGN KEY (`u_provinceid`) REFERENCES `province` (`p_id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










