# upload-labs Pass-20 文件名绕过

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-20 |
| 校验 | 黑名单 + `pathinfo` 取后缀 |
| 关键 | **注释掉了 `trim`/`deldot`/`str_ireplace`** |

## 一、源码

```php
$deny_ext = array("php","php5","php4","php3","php2","html","htm","phtml",
"pht","jsp","jspa","jspx","jsw","jsv","jspf","jtml","asp","aspx","asa",
"asax","ascx","ashx","asmx","cer","swf","htaccess");

/*
$file_name = trim($_POST['save_name']);
$file_name = deldot($file_name);
$file_ext = pathinfo($file_name,PATHINFO_EXTENSION);
$file_ext = strtolower($file_ext);
$file_ext = str_ireplace('::$DATA', '', $file_ext);
$file_ext = trim($file_ext);
*/

$file_name = $_POST['save_name'];                       // ★ 原样
$file_ext = pathinfo($file_name,PATHINFO_EXTENSION);    // 只取后缀

if(!in_array($file_ext,$deny_ext)) {
    $img_path = UPLOAD_PATH . '/' .$file_name;
    move_uploaded_file($temp_file, $img_path);
}
```

**注意：上面那一大段过滤代码**全被注释掉了**。**

## 二、绕过

**`save_name` 完全可控，而且没有 `trim`/`deldot`。**

### 方式一：末尾点

```
save_name=shell.php.
```

**`pathinfo("shell.php.", PATHINFO_EXTENSION)` → 返回空字符串。**

**空不在黑名单 → 通过 → 保存为 `shell.php.`**

**Windows 保存时去掉末尾的点 → `shell.php`** ✅

### 方式二：末尾空格

```
save_name=shell.php 
```

**同理，`pathinfo` 取到的后缀不含空格判断 → 通过 → Windows 去空格。**

### 方式三：路径穿越

```
save_name=../shell.php
```

**如果 `pathinfo` 认为后缀是 `php` → 被拦。**

**但可以试 `../shell.php/.`（`pathinfo` 对 `/.` 处理有差异）。**

## 三、为什么这关是"注释掉的安全代码"

**作者故意把修复代码注释掉，就是让你看到：**

> **"过滤函数写好了但不调用" = 没写。**

## 四、一句话

> **安全代码注释掉，等于没写——而且比没写更危险，因为有人以为它生效了。**
