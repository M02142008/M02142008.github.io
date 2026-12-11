# upload-labs Pass-11 双写绕过

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-11 |
| 校验 | 黑名单 `str_ireplace` 替换为空 |
| 绕过 | **双写** |

## 一、源码

```php
$deny_ext = array("php","php5","php4","php3","php2","html","htm","phtml",
"pht","jsp","jspa","jspx","jsw","jsv","jspf","jtml","asp","aspx","asa",
"asax","ascx","ashx","asmx","cer","swf","htaccess","ini");

$file_name = trim($_FILES['upload_file']['name']);
$file_name = str_ireplace($deny_ext, "", $file_name);   // ★ 替换为空
$img_path = UPLOAD_PATH.'/'.$file_name;
```

**`str_ireplace` 把黑名单里的词从文件名里删掉。**

## 二、绕过：`shell.pphphp`

```
filename="shell.pphphp"
```

**处理过程：**

```
shell.pphphp
      ↑↑↑ 找到 "php"（第 7-9 字符）
→ shell.p + hp  =  shell.php
```

**删掉中间的 `php` 后，前后拼起来正好是 `.php`。**

## 三、原理

| 输入 | 删掉 `php` 后 |
| --- | --- |
| `shell.php` | `shell.`（后缀没了，但文件不带 php 后缀） |
| **`shell.pphphp`** | **`shell.php`** ✅ |

**"塞一个能被删掉的 `php`，让剩下的部分拼出 `.php`"。**

## 四、一句话

> **`str_replace` 只删一次匹配——删掉中间那个，两边正好拼回来。**
