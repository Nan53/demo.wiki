### IE盒模型
box-sizing  设置的width和height包含内边距和边框,浏览器默认使用;
```
	html{
          box-sizing:border-box;
	}
	*,*::before,*::after{
  	  box-sizing:inherit;
	} 
```
### display运用
display常见值

`none` 隐藏

`block` 展示，块级

`inline-block` 行级块级组合

`inline` 行级

`flex` 

`inline-flex`

`grid`

`inlie-grid`

`table`

`table-cell`

### 盒子居中
`margin: 0 auto;`  0 auto 0 auto 
### 边框
`border: 1px solid black;` solid实线 dashed虚线 dotted点线

`border-radius: 4px;` 圆角大小

`border-radius: 50%;` 圆
### 组合盒子 inline-block
`dislplay:inline-block;`

tab\lf(换行)\ff\cr(回车)\space(空格)  都是空白字符，white-space  属性可以修改并合规则;

盒子间隙可以通过在父级盒子设置`font-size:0px;`,并且再把子盒子font-size调回来;
```
.box{
font-size:0px;
}
.box p{
font-size:16px;
}
```