# quanshen-fit

Font repo for [lara](https://github.com/rooootdev/lara), template from [rooootdev/larafonts](https://github.com/rooootdev/larafonts).

在 lara「字体仓库 → 添加」里填：

```
https://raw.githubusercontent.com/Cud116/quanshen-fit/main/fonts.json
```

## 字体

| 名称 | 文件 | 体积 |
| --- | --- | --- |
| 犬神 精简版 | `fonts/quanshen-fit.ttf` | 7409628 字节（约 7.07 MiB，< 7.87MB 上限）|

## 说明

- 源字体：犬神.ttf（PingFang HK 风格，54899 字形 / 19.23 MB）。按 lara 写入上限 7,872,452 字节做**保形子集**：
  形状、字宽、基线、字重全部保持原样（未压缩、未横向挤压），只去掉极冷僻字，因此不挤、不变形。
- 覆盖：GB2312 全部 + GBK 常用字，共约 17,150 个汉字；缺字按系统字体自动回退。
- 生成：`fonttools subset`（--no-hinting）+ 模板 `fontpatch.py` 以 SFUI 为壳打包，iOS 可直接覆盖 SFUI.ttf。
