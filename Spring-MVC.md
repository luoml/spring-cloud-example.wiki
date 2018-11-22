### 1. __@RequestMapping__
  * `value` 处理方法的请求URL
  * `method` 处理方法的Http Method类型，如：RequestMethod.GET
  * `params` 请求URL中必须包含（或不包含）的某些参数
    * `params="var"` 请求URL中必须包含var参数，如：`/find?var=test`
    * `params="!var"` 请求URL中不能包含var参数
    * `params="var=test"` 请求URL中必须包含var=test，如：`/find?var=test`
    * `params="var!=test"` 请求URL中不能包含var=test
  * _@RequestMapping支持Ant风格的通配符_
    * `?` 匹配任意一个字符  
    * `*` 匹配任意多个字符  
    * `**` 匹配多层路径 

### 2. 请求参数获取方法
  #### 2.1. __@PathVariable__
```
@RequestMapping("/user/{id}", method = RequestMethod.GET)
public User get(@PathVariable("id") Integer id) { ... }
```

  #### 2.2. __@RequestParam__ （method?param=value&paramX=valueX）
```
// 可以通过 required 设置参数是否必填
@RequestMapping("/user", method = RequestMethod.GET)
public User get(@RequestParam("id") Integer id) { ... }
```
  #### 2.3. __@ModelAttribute__ （获取POST请求的Form表单数据）
```
// jsp
<form method="post" action="*.do">
  UserName: <input id="username" type="text" name="username"/>
  Password: <input id="password" type="password" name="password"/>
  <input type="submit" value="Submit" />
</form>

// po
public class User {
  private String username;
  private String password;
  
  ......
}

// Controller
@RequestMapping(method = RequestMethod.POST) 
public void login(@ModelAttribute("user") User user) { ... }
```

  #### 2.4. __HttpServletRequest__
```
@RequestMapping("/user", method = RequestMethod.GET)
public User get(HttpServletRequest request) { ... }
```

### 3. __@Resource__
  * J2EE注解
  * 默认按名称进行装配，名称可以通过name属性指定。
  * 也可指定type，按类型进行装配。

### 4. __@Autowired__
  * Spring注解
  * 默认按类型装配，且依赖对象必须存在，如果允许null值，可以设置`required=false`。
  * 如果希望使用名称装配，可结合`@Qualifier`注解使用。
