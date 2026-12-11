# upload-labs Pass-06 末尾空格

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-06 |
| 校验 | 黑名单 + 没有 `trim` |
| 目标 | 文件名末尾加空格 |

## 一、源码要点

```php
$deny_ext = array(".php",".php5",...);

$file_ext = strrchr($file_name, '.');
$file_ext = strtolower($file_ext);

if(in_array($file_ext, $deny_ext)){
    $msg = "此文件不允许上传!";
}
```

**没做 `trim($file_name)`。**

## 二、绕过

**文件名写成 `shell.php `（**末尾一个空格**）：**

```
filename="shell.php "
```

**`strrchr('.')` 取到的是 `.php `（带空格）→ 不在黑名单里。**

**Windows 保存文件时会自动去掉末尾空格 → 落地变成 `shell.php`。**

## 三、注意

- **必须用 Burp 改包**，浏览器选文件会自动去掉尾部空格
- 只在 **Windows** 上有效（Linux 允许文件名带空格）

## 四、一句话

> **Windows 会“吃掉”文件名末尾的空格和点——这就是这个绕过能成立的原因。**
