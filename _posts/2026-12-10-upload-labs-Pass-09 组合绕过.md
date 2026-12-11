# upload-labs Pass-09 组合绕过

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-09 |
| 校验 | 同时过滤空格和点，但**只处理一次** |
| 目标 | 组合 `点 + 空格 + 点` |

## 一、源码要点

```php
$file_name = trim($_FILES['upload_file']['name']);
$file_name = deldot($file_name);           // 去掉末尾的点
$file_ext = strrchr($file_name, '.');
$file_ext = strtolower($file_ext);
// 还有 str_replace(' ', '', ...) 之类
```

**代码按顺序处理，但组合起来会“漏一个”。**

## 二、绕过

**文件名：**

```
filename="shell.php. ."
```

**处理过程（简化）：**

```
shell.php. .   →  去掉末尾空格  →  shell.php.
               →  再去掉末尾点  →  shell.php
```

**但如果处理顺序/次数不对，就会留下一个可用的 `.php`。**

**另一种常见 payload：**

```
filename="shell.php ."
```

## 三、这类题的通用思路

| 过滤 | 漏在哪 |
| --- | --- |
| 去空格 | 只去首尾，中间不管 |
| 去点 | 只去末尾一个 |
| 组合 | 处理顺序有缝 |

**试法：把“点”和“空格”交错排列，看哪个能穿过。**

## 四、一句话

> **过滤函数只处理一次，组合起来就能“剩一个”。**
