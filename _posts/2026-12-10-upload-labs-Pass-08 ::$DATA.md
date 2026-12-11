# upload-labs Pass-08 ::$DATA

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-08 |
| 校验 | 黑名单 + 没处理 `::$DATA` |
| 目标 | NTFS 数据流 |

## 一、源码要点

```php
$file_ext = strrchr($file_name, '.');
$file_ext = strtolower($file_ext);
// 没有 str_replace('::$DATA', '', $file_name)
```

## 二、绕过

**文件名：**

```
filename="shell.php::$DATA"
```

**`strrchr('.')` 得到 `.php::$DATA` → 不在黑名单 → 通过。**

**Windows 的 NTFS 会把 `::$DATA` 当"默认数据流"，保存后文件实际叫 `shell.php`。**

## 三、前提

- **Windows + NTFS**
- 用 Burp 改包

## 四、一句话

> **`::$DATA` 是 NTFS 的特性，不是 PHP 的——但它能把黑名单骗过去。**
