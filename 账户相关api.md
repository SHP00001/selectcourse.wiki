
## 部分参数说明：
```
role:ENUM("student","parents","admin")
username,password 不可为空
```
### 1.post api/login 登陆

```
P:
{
	"username":"***",
	"password":"***"
}
R:
{
	"result":"ok",
	"userid"：123,
	"name":"lu",
	"role":"student" 
}
```
###2.post api/register 注册
```
P:
{
	"name":"***",
	"phone":12345,
	"age":123,//时间戳
	"role":"student", //student or parents
	"username":"**",
	"password":"**"
}
R:
{
	"result":"ok",
	"userid"：123,
	"name":"lu"
	"role":"student", //student or parents or admin
}
```
###3.put api/password 改密码
```
P:
{
	"userid":123,
	"oldpassword":"**",
	"newpassword":"**",
}
R:
{
	"result":"ok"
}
```