# upload-labs Pass-13 %00 截断（POST）

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-13 |
| 校验 | 同 Pass-12，但 `save_path` 来自 **POST** |
| 绕过 | `%00` 截断 |

## 一、源码

```php
$img_path = $_POST['save_path']."/".rand(10,99).date("YmdHis").".".$file_ext;
```

**和 Pass-12 一模一样的逻辑，只是参数在 POST body 里。**

## 二、绕过

**Burp 抓包，在 body 里加：**

```
save_path=../upload/shell.php%00
```

**注意：POST body 里的 `%00` 需要是**真实的空字节**或 URL 编码形式，取决于 PHP 的解析。**

**推荐：Burp 里把 `%00` 直接写成 `%00`（Burp 会原样发送，PHP 解码）。**

## 三、和 Pass-12 的区别

| | Pass-12 | **Pass-13** |
| --- | --- | --- |
| 参数位置 | GET | **POST** |
| 截断方式 | `%00` | `%00` |
| 前提 | PHP < 5.3.4 | 同 |

**为什么分成两关：因为有的场景 GET 会被过滤 `%00`，POST 不会。**

## 四、一句话

> **同一招，换个位置传——GET 被拦就试 POST。**
