# 概要
## Goとは
Goはオープンソースのプログラミング言語で、簡潔で、信頼性があり、効率の良いソフトウェアの構築を簡単にします。

## Goの始め方
1. 公式の"[Getting Started](https://golang.org/doc/install)"を見てインストールする。
1. 公式の"[How to Write Go Code](https://golang.org/doc/install)"を読む。
	1. "[Overview](https://golang.org/doc/code.html#Overview)"に記載されている思想のようなものが結構大事。
		1. Goプログラマーは、一般的に、すべてのコードを単一のワークスペースに保持したい。
		1. ワークスペースは、Gitなどの、たくさんのバージョン管理のリポジトリを含む。
		1. それぞれのリポジトリは、1つ以上のパッケージを含む。
		1. それぞれのパッケージは、単一のディレクトリー内にある、1つ以上のGoのソースファイルで構成される。
		1. パッケージのディレクリーへのパスは、そのパッケージをインポートするためのパスを決定する。

	1. [ワークスペース](https://golang.org/doc/code.html#Workspaces)は、ルート階層に3つのディレクトリーのあるディレクトリー階層である。
		1. "src"はGoのソースファイルを格納する。
		1. "pkg"はパッケージのオブジェクトを格納する。
		1. "bin"は実行可能なコマンドを格納する。
1. 以下の資料で勉強する。
* [A Tour of Go](https://tour.golang.org/welcome/1)
* [Effective Go](https://golang.org/doc/effective_go.html)
* [Documentation](https://golang.org/doc/)

# 参考
* [The Go Programming Language](https://golang.org/)  
* [Go (プログラミング言語)](https://ja.wikipedia.org/wiki/Go_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E))