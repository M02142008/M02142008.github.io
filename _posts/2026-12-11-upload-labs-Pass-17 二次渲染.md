# upload-labs Pass-17 二次渲染

| 项目 | 内容 |
| --- | --- |
| 位置 | Pass-17 |
| 校验 | 上传后**用 GD 库重新渲染** |
| 难点 | 渲染会丢掉你追加的代码 |

## 一、源码（关键部分）

```php
$fileext = substr(strrchr($filename,"."),1);

if(($fileext == "jpg") && ($filetype=="image/jpeg")){
    if(move_uploaded_file($tmpname, $target_path)){
        $im = imagecreatefromjpeg($target_path);      // ★ 读进来
        if($im == false){
            $msg = "该文件不是jpg格式的图片";
            @unlink($target_path);
        }else{
            srand(time());
            $newfilename = strval(rand()).".jpg";
            $img_path = UPLOAD_PATH.'/'.$newfilename;
            imagejpeg($im, $img_path);                // ★ 重新生成
            @unlink($target_path);                    // 删掉原文件
        }
    }
}
```

**流程：**

```
上传 shell.jpg → 读进 GD → 重新编码 → 写新文件 → 删原文件
```

**你追加在末尾的 PHP 代码**不会**进入新文件。**

## 二、绕过思路

**核心：让 payload 存活在"重新编码后仍然保留"的区域。**

| 图片格式 | 可存活区域 |
| --- | --- |
| **GIF** | 某些注释块 / 未压缩区域 |
| **PNG** | IDAT 块之间的空隙、调色板 |
| **JPEG** | 注释段（COM）、EXIF |

**具体做法（通用流程）：**

1. 准备一张正常的 jpg
2. 上传一次，把渲染后的文件下载下来
3. **用脚本对比"原图"和"渲染后图"，找出没有被改动的字节区间**
4. 在那些区间里插入 `<?php ... ?>`
5. 再次上传

## 三、为什么这关很难

**JPEG 是有损压缩，重新编码后像素级数据全变。**

**唯一稳定存活的是"元数据区"（注释、EXIF）。**

**所以 Pass-17 通常的做法是：**

```php
// 把 payload 写进 JPEG 的 COM 注释段
```

**或者直接用工具（如 `jhead`、`exiftool`）写入注释。**

## 四、后续利用

**渲染后的文件后缀还是 `.jpg` → 不能直接执行 → 仍然需要文件包含。**

## 五、一句话

> **二次渲染不是"检查"，是"销毁"——它把你的代码重新编码掉了。**
>
> **要赢它，只能把代码藏进"渲染不会重写"的元数据区。**
