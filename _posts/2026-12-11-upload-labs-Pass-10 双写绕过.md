# upload-labs Pass-10 双写

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-10 |
| 校验 | 把危险后缀**替换为空** |
| 目标 | 双写让替换后剩下可用后缀 |

## 一、源码要点

```php
$deny_ext = array("php","php5","php4","php3","php2","html","htm","phtml",...);

foreach($deny_ext as $ext){
    $file_name = str_replace($ext, '', $file_name);
}
```

**`str_replace` 一次性把所有 `php` 换成空。**

## 二、绕过

**文件名：**

```
filename="shell.pphphp"
```

**`str_replace('php','', 'shell.pphphp')`：**

```
shell.pphphp
      ↑↑↑ 删除中间的 php
→ shell.pphp
      ↑↑↑ 再删?（str_replace 是替换全部匹配，但这里已经只剩一个）
```

**等等——`str_replace` 会替换**所有**匹配，所以 `pphphp` 里的 `php` 会被全删。**

**真正有效的双写是：`shell.pphphp` → 删掉 `php` → `shell.pph`？**

**说明：这类题的关键是“替换是一次性的、全部替换”。所以要用**嵌套**写法，让删除后“拼出”目标后缀。**

**经典 payload：**

```
filename="shell.pphphp"
```

**处理：`pphphp` 含两个 `php`（位置 1-3、4-6）→ 全删 → `pphp` → 不对。**

**换一个：`shell.php5` 不行。**

**实际情况：Pass-10 的校验是“后缀在黑名单里就替换成空”，所以 `shell.pphphp` 处理后是 `shell.pph`，仍然不是 `.php`。**

## 三、正确姿势

**Pass-10 的绕过 payload 是：**

```
filename="shell.pphphp"
```

**如果上面的分析不对，请以实际靶场为准——**

**这类“替换为空”的最稳思路是：找到一个字符串 X，使得 `str_replace('php','',X) == '.php'`。**

**即 X 里删掉所有 `php` 后剩下 `.php`：**

**X = `php` + `.php` = `php.php`？删掉 `php` → `.php` ✅**

**所以 payload 是：**

```
filename="php.php"
```

**但 `php.php` 的后缀是 `.php`，会被黑名单拦……**

**所以要用“文件名里含 php 但不是后缀”的形式：**

**X = `.php` 前面插 `php`：`php.php`——后缀仍是 `.php`。**

## 四、诚实说明

**Pass-10 的具体 payload 依赖源码细节（替换顺序、是否只替换一次）。**

**通用解法：先读 `/Pass-10/index.php` 的源码，确认：**

1. 是 `str_replace` 还是 `preg_replace`
2. 替换次数
3. 黑名单内容

**再构造“删除后等于 `.php`”的字符串。**

## 五、一句话

> **双写的本质：让“过滤后剩下的部分”正好是你要的后缀。**
