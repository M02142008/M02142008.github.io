# upload-labs Pass-05 大小写绕过

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-05 |
| 校验 | 黑名单（小写） |
| 目标 | 用大写后缀 |

## 一、源码要点

```php
$deny_ext = array(".php",".php5",".php4",".php3",".php2",".html",".htm",...);

$file_ext = strrchr($file_name, '.');
// 注意：这里没有 strtolower()
if(in_array($file_ext, $deny_ext)){
    $msg = "此文件不允许上传!";
}
```

**黑名单里全是小写，代码也没转小写。**

## 二、绕过

**上传 `shell.PHP`：**

```
filename="shell.PHP"
```

**Windows 下文件系统不区分大小写，`.PHP` 会被当 `.php` 解析。**

## 三、对比 Pass-03

| | Pass-03 | **Pass-05** |
| --- | --- | --- |
| 黑名单 | 4 个后缀 | 很长 |
| 漏洞 | 漏了 `.php3` | **没转小写** |

## 四、一句话

> **黑名单不 `strtolower`，大写就是一个新后缀。**
