在oracle或sqlServer下会遇到，查询数据表字段类型为char，如果使用Hibernate原生SQL去执行查询，往往只会返回

一个字符.原因是char在java中只有两个字节.

解决方法

1.改成

   select cast(列 as varchar2(列大小)） from 表;或者改为 select trim(列) from 表

2.指定列返回的类型.


Java代码  收藏代码
SQLQuery query = session.createSQLQuery();   
query.addScalar(columnAlias,Type);  
原文链接：http://blog.csdn.net/FZfeng/archive/2010/09/10/5875964.aspx



如：
代码完全没错，但是查询出来的char字段数据只取了第一个字节

改正如下：

String hql="SELECT DISTINCT a.Line_No,a.Line_name,a.Stop_No,b.StartTime,c.CarryPrice " +
"FROM tblLine a left join tblDispatch b on (b.line_No=a.line_No)" +
" left join tblCarryPrice c on (c.line_No=a.line_No)   " +
"WHERE a.IsDelete = 0 AND a.Stop_No ='"+stopNo+"' OR a.Stop_No=''";
return super.getSession().createSQLQuery(hql)
.addScalar("Line_No", Hibernate.STRING)
.addScalar("Line_name", Hibernate.STRING)
.addScalar("Stop_No", Hibernate.STRING)
.addScalar("StartTime", Hibernate.STRING)
.addScalar("CarryPrice", Hibernate.STRING)
.list();



这样就可以了

 
 

