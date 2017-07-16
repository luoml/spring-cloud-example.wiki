* @RequestMapping
  * value: 处理方法的请求URL
  * method: 处理方法的Http Method类型，如：RequestMethod.GET
  * params: 请求URL中必须包含（或不包含）的某些参数
    * params="var"，请求URL中必须包含var参数，如：/find?var=test
    * params="!var"，请求URL中不能包含var参数
    * params="var=test"，请求URL中必须包含var=test，如：/find?var=test
    * params="var!=test"，请求URL中不能包含var=test

_@RequestMapping支持Ant风格的通配符_  
| 通配符 | 说明 |  
| --- | --- |  
| ? | 匹配任意一个字符 |  
| * | 匹配任意多个字符 |  
| ** | 匹配多层路径 |  

