# upload-labs Pass-03 特殊后缀绕过

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-03 |
| 校验 | 黑名单扩展名 |
| 目标 | 找黑名单漏掉的可执行后缀 |

## 一、源码要点

```php
$deny_ext = array('.asp','.aspx','.php','.jsp');
$file_ext = strrchr($file_name, '.');
$file_ext = strtolower($file_ext);

if(in_array($file_ext, $deny_ext)){
    $msg = "不允许上传".$file_ext."文件";
}
```

**黑名单只有 4 个后缀。**

## 二、绕过

**Apache 会把下面这些也当 PHP 解析：**

| 后缀 | 说明 |
| --- | --- |
| `.php3` | PHP3 |
| `.php4` | PHP4 |
| `.php5` | PHP5 |
| `.phtml` | 常用变体 |
| `.pht` | 部分配置 |

**上传 `shell.php3`：**

```
filename="shell.php3"
Content-Type: application/x-php
```

## 三、前提

**Apache 的 `httpd.conf` 里要有：**

```apache
AddType application/x-httpd-php .php .php3 .php4 .php5 .phtml
```

**默认的 phpStudy 配置通常包含 `.php3` 等。**

## 四、一句话

> **黑名单只要漏一个后缀，就等于没防。**
