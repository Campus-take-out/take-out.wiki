# 数据库字段定义
### food表
<table>
<tr>
<td>字段</td>
<td>类型</td>
<td>长度</td>
<td>备注</td>
</tr>
<tr>
<td>f_id</td>
<td>int</td>
<td>10</td>
<td>f_id(主键)</td>
</tr>
<tr>
<td>f_ftid</td>
<td>int</td>
<td>10</td>
<td>菜品分类id(外键)</td>
</tr>
<tr>
<td>f_mid</td>
<td>int</td>
<td>10</td>
<td>所属商家id(外键)</td>
</tr>
<tr>
<td>f_name</td>
<td>varchar</td>
<td>25</td>
<td>菜品名称</td>
</tr>
<tr>
<td>f_avatarurl</td>
<td>varchar</td>
<td>255</td>
<td>菜品图片url</td>
</tr>
<tr>
<td>f_price</td>
<td>double</td>
<td>8</td>
<td>菜品单价</td>
</tr>
<tr>
<td>f_dprice</td>
<td>double</td>
<td>8</td>
<td>菜品折后价</td>
</tr>
<tr>
<td>f_ischara</td>
<td>tinyint</td>
<td>2</td>
<td>是否是特色菜(0是 1否)</td>
</tr>
<tr>
<td>f_status</td>
<td>tinyint</td>
<td>2</td>
<td>菜品状态(0售空 1未售空)</td>
</tr>
<tr>
<td>f_description</td>
<td>varchar</td>
<td>255</td>
<td>菜品描述</td>
</tr>
<tr>
<td>f_sale</td>
<td>int</td>
<td>255</td>
<td>菜品销量</td>
</tr>
<tr>
<td>f_key</td>
<td>varchar</td>
<td>255</td>
<td>菜品关键字(用于搜索)</td>
</tr>
<tr>
<td>f_evaluate</td>
<td>double</td>
<td>8</td>
<td>菜品评价</td>
</tr>
</table>
<h3>sql</h3>
<pre>
DROP TABLE IF EXISTS `food`;
CREATE TABLE `food` (
  `f_id` int(10) NOT NULL AUTO_INCREMENT,
  `f_ftid` int(10) NOT NULL,
  `f_mid` int(10) NOT NULL,
  `f_name` varchar(25) COLLATE utf8_bin DEFAULT '',
  `f_avatarurl` varchar(255) COLLATE utf8_bin DEFAULT '',
  `f_price` double(18,8) DEFAULT '0.00000000',
  `f_dprice` double(18,8) DEFAULT '0.00000000',
  `f_ischara` tinyint(2) DEFAULT '0',
  `f_status` tinyint(2) DEFAULT '0',
  `f_description` varchar(255) COLLATE utf8_bin DEFAULT '',
  `f_sale` int(255) DEFAULT '10',
  `f_key` varchar(255) COLLATE utf8_bin DEFAULT '',
  PRIMARY KEY (`f_id`),
  KEY `f_ftid` (`f_ftid`),
  KEY `f_mid` (`f_mid`),
  CONSTRAINT `f_ftid` FOREIGN KEY (`f_ftid`) REFERENCES `foodtype` (`ft_id`),
  CONSTRAINT `f_mid` FOREIGN KEY (`f_mid`) REFERENCES `merchant` (`m_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;
</pre>










