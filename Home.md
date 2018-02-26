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
* [Go's Declaration Syntax](https://blog.golang.org/gos-declaration-syntax)

### A Tour of Go
#### 基礎
* 最初の文字が大文字で始まる名前は、外部のパッケージから参照できるエクスポートされた名前です。(例：math.Pi)
* 小文字ではじまる名前は、エクスポートされていない名前です。(例：math.pi)
* 関数：func add(x int, y int) int { return x + y }
* 関数の2つ以上の引数が同じ型である場合には、最後の型を残して省略して記述できます。(例："x int, y int" → "x, y int")
* 関数は複数の戻り値を返すことができます。(例：func swap(x, y string) (string, string) { return y, x })
* 関数の戻り値となる変数に名前をつける(named return value)ことができます。戻り値に名前をつけると、関数の最初で定義した変数名として扱われます。名前をつけた戻り値の変数を使うと、returnステートメントに何も書かずに戻すことができます。これを"naked" returnと呼びます。(例：func split(sum int) (x, y int) { x = sum * 4 / 9, y = sum - x, return } ※関数本体のカンマは改行に置き換えること。)
* varステートメントは変数を宣言します。関数の引数リストと同様に、複数の変数の最後に型を書くことで、変数のリストを宣言できます。varステートメントはパッケージ、または、関数で利用できます。
* var宣言では、変数毎に初期化子(initializer)を与えることができます。初期化子が与えられている場合、型を省略できます。その変数は初期化子が持つ型になります。(例：var c, python, java = true, false, "no!")
* 関数の中では、var宣言の代わりに、短い := の代入文を使い、暗黙的な型宣言ができます。(例：c, python, java := true, false, "no!")
* 関数の外では、キーワードではじまる宣言(var, func, など)が必要で、 := での暗黙的な宣言は利用できません。
* Go言語の基本型(組み込み型)：
	* bool
	* string
	* int int8 int16 int32 int64
	* uint uint8 uint16 uint32 uint64 uintptr
	* byte // uint8 の別名
	* rune // int32 の別名, Unicode のコードポイント(文字そのもの)を表す, runeとは古代文字を表す言葉(runes)
	* float32 float64
	* complex64 complex128
* 変数宣言は、インポートステートメントと同様に、まとめて(factored)宣言可能です。(例：var ( ToBe bool = false, MaxInt uint64 = 1<<64 - 1 ) ※カンマは改行に置き換えること。)
* int, uint, uintptr 型は、32-bitのシステムでは32 bitで、64-bitのシステムでは64 bitです。特別な理由がない限り、整数の変数が必要な場合はintを使うようにしましょう。
* 変数に初期値を与えずに宣言すると、ゼロ値が与えられます。
	* 数値型(int,floatなど): 0
	* bool型: false
	* string型: "" (空文字列( empty string ))
* 変数 v 、型 T があった場合、 T(v) は、変数 v を T 型へ変換します。
	* var i int = 42 → i := 42
	* var f float64 = float64(i) → f := float64(i)
	* var u uint = uint(f) → u := uint(f)
* Goでの型変換は明示的な変換が必要です。
* 明示的な型を指定せずに変数を宣言する場合( := や var = のいずれか)、変数の型は右側の変数から型推論されます。
* 定数は、constキーワードを使って変数と同じように宣言します。定数は、文字(character)、文字列(string)、boolean、数値(numeric)のみで使えます。なお、定数は := を使って宣言できません。
* 数値の定数は、高精度な値です。型のない定数は、その状況によって必要な型を取ることになります。intは64-bitの整数を保持できますが、それでは足りないことが時々あります。そういったときにconstを活用しましょう。(例：const ( Big = 1 << 100 ))

#### 制御
##### For
* 基本的に、 for ループはセミコロン ; で3つの部分に分かれています:
	* 初期化ステートメント: 最初のイテレーション(繰り返し)の前に初期化が実行されます
	* 条件式: イテレーション毎に評価されます
	* 後処理ステートメント: イテレーション毎の最後に実行されます
* 初期化ステートメントは、短い変数宣言によく利用します。その変数はforステートメントのスコープ内でのみ有効です。ループは、条件式の評価がfalseとなった場合にイテレーションを停止します。
~~~
func main() {
	sum := 0
	for i := 0; i < 10; i++ {
		sum += i
	}
	fmt.Println(sum)
}
~~~
* 初期化と後処理ステートメントの記述は任意です。
~~~
func main() {
	sum := 1
	for ; sum < 1000; {
		sum += sum
	}
	fmt.Println(sum)
}
~~~
* セミコロン(;)を省略することもできます。つまり、C言語などにある while は、Goでは for だけを使います。
~~~
func main() {
	sum := 1
	for sum < 1000 {
		sum += sum
	}
	fmt.Println(sum)
}
~~~
* ループ条件を省略すれば、無限ループ( infinite loop )になりますので、無限ループをコンパクトに表現できます。
~~~
func main() {
	for {
	}
}
~~~

##### If
* if ステートメントは、for ループと同様に、括弧 ( ) は不要で、中括弧 { } は必要です。
~~~
	if x < 0 {
		return sqrt(-x) + "i"
	}
~~~
* if ステートメントは、 for のように、条件の前に、評価するための簡単なステートメントを書くことができます。ここで宣言された変数は、 if のスコープ内だけで有効です。
~~~
	if v := math.Pow(x, n); v < lim {
		return v
	}
~~~
* if ステートメントで宣言された変数は、 else ブロック内でも使うことができます。
~~~
	if v := math.Pow(x, n); v < lim {
		return v
	} else {
		fmt.Printf("%g >= %g\n", v, lim)
	}
~~~

##### Switch
* switch ステートメントは if - else ステートメントのシーケンスを短く書く方法です。
* 選択された case だけを実行してそれに続く全ての case は実行されません。
* switch の case は定数である必要はなく、 関係する値は整数である必要はありません。
~~~
	switch os := runtime.GOOS; os {
	case "darwin":
		fmt.Println("OS X.")
	case "linux":
		fmt.Println("Linux.")
	default:
		// freebsd, openbsd,
		// plan9, windows...
		fmt.Printf("%s.", os)
	}
~~~
* switch caseは、上から下へcaseを評価します。 caseの条件が一致すれば、そこで停止(自動的にbreak)します。
* 条件のないswitchは、 switch true と書くことと同じです。このswitchの構造は、長くなりがちな "if-then-else" のつながりをシンプルに表現できます。
~~~
	t := time.Now()
	switch {
	case t.Hour() < 12:
		fmt.Println("Good morning!")
	case t.Hour() < 17:
		fmt.Println("Good afternoon.")
	default:
		fmt.Println("Good evening.")
	}
~~~
##### Defer
* defer ステートメントは、 defer へ渡した関数の実行を、呼び出し元の関数の終わり(returnする)まで遅延させるものです。
* defer へ渡した関数の引数は、すぐに評価されますが、その関数自体は呼び出し元の関数がreturnするまで実行されません。
~~~
func main() {
	defer fmt.Println("world")

	fmt.Println("hello")
}
~~~
* defer へ渡した関数が複数ある場合、その呼び出しはスタック( stack )されます。 呼び出し元の関数がreturnするとき、 defer へ渡した関数は LIFO(last-in-first-out) の順番で実行されます。
~~~
func main() {
	fmt.Println("counting")

	for i := 0; i < 10; i++ {
		defer fmt.Println(i)
	}

	fmt.Println("done")
}
~~~
* Deferについてさらなる情報は"[Defer, Panic, and Recover](https://blog.golang.org/defer-panic-and-recover)"を参照。

# 参考
* [The Go Programming Language](https://golang.org/)  
* [Go (プログラミング言語)](https://ja.wikipedia.org/wiki/Go_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E))