## 配置文件位置：/etc/virc 和 /etc/vimrc

1.使用sudo vim 打开上述文件

> 在文件末端添加：
* set ts=4
* set softtabstop=4
* set shiftwidth=4
* set expandtab
* set autoindent
1. ts是tabstop的缩写，设TAB宽度为4个空格。
1. softtabstop 表示在编辑模式的时候按退格键的时候退回缩进的长度，当使用 expandtab 时特别有用。
1. shiftwidth 表示每一级缩进的长度，一般设置成跟 softtabstop 一样。
1. expandtab表示缩进用空格来表示，noexpandtab 则是用制表符表示一个缩进。
1. autoindent自动缩进