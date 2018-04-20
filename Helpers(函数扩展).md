# 函数扩展
| 函数 | 作用简介 |
| :------------- | :------------- |
| <a href="#getLang">getLang</a> | 获取本地化数据 |
| <a href="#butterflyAdminJump">butterflyAdminJump</a> | 后台跳转提示 |
| <a href="#getIP">getIP</a> | 获取客户端IP |
| <a href="#jsonFormat">jsonFormat</a> | 格式化显示JSON数据 |

#### <a name="getLang"></a>`getLang($key, $namespace)`  
为了满足butterfly获取本地化语言的扩展函数，在laravel中的本地化中包含数据将使用laravel的本地化数据，如果没有则显示`$namespace`所设置的模块名下的本地化数据，`$namespace`是在包扩展中`$this->publishes(array $paths, $group = null)`发布的本地化数据的分组名称`$group`
```php
$lang = getLang("Tips.hello", "butterfly");

// "你好"
```

#### <a name="butterflyAdminJump"></a>`butterflyAdminJump($type, $msg, $url, $seconds)`  
后台跳转提示，`$type`为提示类型(`syccess`,`warning`, `error`),`$msg`为提示信息,`$url`为提示后跳转的地址,默认为上个页面,`$seconds`为跳转提示的持续秒数,默认为3秒
```php
butterflyAdminJump("success", "成功", "https://google.com", 1);

// 提示成功,1秒后跳转到https://google.com
```

#### <a name="getIP"></a>`getIP()`  
获取客户端的ip
```php
$ip = getIP();

// 192.168.0.123
```

#### <a name="jsonFormat"></a>`jsonFormat($data, $indent)`  
格式化显示JSON数据,`$data`为数组,`$indent`为缩进,默认为四个字符.用于需要在页面上显示json格式的数据时
```php
$array = [
  'name'  =>  'Weiler',
  'age'   =>  18,
  'list'  =>  [
    'email' =>  'abc@abc.com',
    'phone' =>  123456789
  ]
]
$json = jsonFormat($array);

/*
"""
{\n
    "name":"Weiler",\n
    "age":18,\n
    "list":{\n
        "email":"abc@abc.com",\n
        "phone":123456789\n
    }\n
}
"""
*/
```
