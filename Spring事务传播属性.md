传播属性                  当前环境不存在事务                当前环境存在事务
REQUIRED（默认）          新建事务                         使用当前事务
REQUIRED——NEW             新建事务                        挂起当前事务，新建事务
SUPPORTS                 不使用事务                       使用当前事务
NOT_SUPPORTED            不使用事务                       挂起当前事务
MANDATORY                抛出异常                         使用当前事务
NEVER                    不使用事务                        抛出异常
NESTED                    新建事务                         嵌套事务

是否支持嵌套事务是Spring事务管理对象（org.springframework.jdbc.datasource.DataSourceTransactionManager）里面的一个属性（nestedTransactionAllowed=true）
嵌套事务的核心是保存点，若API或数据库不支持保存点，那么就新建一个事务（相当于REQUIRED——NEW 了）

事务在没有提交前，都是写在事务日志文件里面，当提交时，才把数据写到数据文件里面。