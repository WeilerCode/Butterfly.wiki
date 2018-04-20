# 安装
安装目前分为两种方式

## 通过composer安装
1.安装laravel5.5  
`composer create-project --prefer-dist laravel/laravel app`

2.加入git私有包发现到 `composer.json`
```json
    "repositories":[
        {
            "type": "git",
            "url": "https://gitee.com/weiler/butterfly.git"
        }
    ],
```
3.引入项目到`composer.json`

```json
    "require": {
        "weiler/butterfly": "dev-master"
    },
```
4.执行 `composer install`  

5.设置`.env`配置，配置app.php配置中的默认语言  

6.初始化Butterfly `php artisan butterfly:init`

7.(可选)如需使用本项目路由覆盖初始路由可以移除laravel自带的路由配置,或者加入 `app.php` 的 `providers` 配置中:  
```php
"providers" => [
    Weiler\Butterfly\Providers\ButterflyServiceProvider::class
]
```

7.开始Butterfly之旅吧! 默认后台管理地址 `域名/admin`

## 通过设置命名空间安装
1.安装laravel5.5  
`composer create-project --prefer-dist laravel/laravel app`  

2.下载butterfly并解压到laravel根目录中butterfly文件夹中  

3.加入命名空间`Weiler\Butterfly\` 到composer.json  
```json
"autoload": {
    "psr-4": {
        "Weiler\\Butterfly\\": "butterfly/src/"
    }
}
```
4.加入依赖的包到composer.json中
```json
"require": {
    "weiler/easy-tree": "1.*",
    "weiler/upload-img": "1.*"
}
```
5.设置`.env`配置，配置app.php配置中的默认语言  

6.执行 `composer install`  

7.加入 `app.php` 的 `providers` 配置:  
```php
"providers" => [
    Weiler\Butterfly\Providers\ButterflyServiceProvider::class
]
```

8.开始Butterfly之旅吧! 默认后台管理地址 `域名/admin`
