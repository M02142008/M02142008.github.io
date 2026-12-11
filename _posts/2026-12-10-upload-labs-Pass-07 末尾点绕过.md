# upload-labs Pass-07 末尾点

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-07 |
| 校验 | 黑名单 + 没有去掉末尾的 `.` |
| 目标 | 文件名末尾加 `.` |

## 一、源码要点

```php
$file_ext = strrchr($file_name, '.');
$file_ext = strtolower($file_ext);

if(in_array($file_ext, $deny_ext)){ ... }
```

**没有 `deldot()` 之类的处理。**

## 二、绕过

**文件名：**

```
filename="shell.php."
```

**`strrchr('.')` 取到的是 `.`（最后一个点后面的部分为空？）**

**实际取到 `.`，不在黑名单 → 通过。**

**Windows 保存时会去掉末尾的点 → `shell.php`。**

## 三、和 Pass-06 的区别

| Pass | 末尾字符 | Windows 处理 |
| --- | --- | --- |
| 06 | 空格 | 去掉 |
| **07** | **点 `.`** | **去掉** |

## 四、一句话

> **`.php.` 里的最后一个点被 Windows 忽略，文件还是 `.php`。**
