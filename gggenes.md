# gggenes


## 1. `gggenes` 的介绍
`gggenes` 是 `ggplot2` 的拓展包，绘制箭头表示基因。我们可以使用下列命令下载该包（推荐该方法）。

```R
install.package("gggenes")
```

或者从 `Github` 上下载它的开发版本。

```R
devtools::install_github("wilkox/gggenes")
```

## 2. 用 `geom_gene_arrow` 画基因箭头
首先来看一下 `gggenes` 提供的示例数据：  
  
![image form example data of `gggenes`](https://user-images.githubusercontent.com/110228235/185821539-3b886c0b-38bb-40b3-bd1b-089b629e62e6.png)
  
`molecule` ：ORF所处分子名称  
`gene` ：ORF名称  
`start` ： ORF起始位置  
`end` ： ORF终止位置  
`strand` ： ORF所属链  
`orientation` ： ORF方向  

```R
ggplot(train, aes(xmin = start, xmax = end, y = molecule, fill = gene)) +
  geom_gene_arrow() +
  facet_wrap(~ molecule, scales = "free", ncol = 1) +
  scale_fill_brewer(palette = "Set3")
```

主要的数据 `xmin` 是ORF的起始位点， `xmax` 是ORF的终止位置， `y` 是分子名称， `fill` 是基因名称。可以这样理解，在 `y` 上标记起始位点和终止位点，如何用基因的名称填充。

# Reference
1. [wilkox/gggenes](https://github.com/wilkox/gggenes)  
2. [gggenes绘制多物种基因结构比较](https://cloud.tencent.com/developer/article/1534338)