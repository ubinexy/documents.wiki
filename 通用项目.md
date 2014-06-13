
通用项目笔记
------------

一直想写个规范的项目，把搜集的资料整理一下。下面按照，创建通用项目的顺序来陈述。

## 1. 创建目录

主目录

- project_name/

子目录结构：

- [[setup/|setup]]
	<!-- - 静态语言：Makfile.win, Makefile.linux -->
	<!-- - 动态语言：setup.py -->
- [[bin/|bin]]
	<!-- - a.exe -->
	<!-- - a.out -->
- [[src/|src]]
	<!-- - modules/ -->
	<!-- - main.c -->
- [[docs/|docs]]
- [[tests/|tests]]
- [[scripts/|scripts]]
	<!-- - input, output -->

其他文件

- .gitignore
- project_name.sublime-project

考虑到以后会经常使用，而我的记忆力又差。我还是写个[[脚本|脚本]]自动化创建，毕竟程序员要尽量 "Don't repeat youself"。

## 2. 