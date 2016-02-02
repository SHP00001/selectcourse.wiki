--------------------
部分参数说明：
role:ENUM("student","parents","admin")
username,password 不可为空
----------------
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