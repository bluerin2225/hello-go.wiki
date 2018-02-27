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

##### Pointers
* Goはポインタを扱います。ポインタは値のメモリアドレスを指します。
* 変数 T のポインタは、 *T 型で、ゼロ値は nil です。
* & オペレータは、そのオペランドへのポインタを引き出します。
* \* オペレータは、ポインタの指す先の変数を示します。
* ポインタ演算はありません。
~~~
var p *int
i := 42
p = &i
fmt.Println(*p) // ポインタpを通してiから値を読みだす
*p = 21         // ポインタpを通してiへ値を代入する
~~~

##### Structs
* structは、フィールドの集まりです。
* structのフィールドは、ドット( . )を用いてアクセスします。
~~~
type Vertex struct {
	X int
	Y int
}

func main() {
	fmt.Println(Vertex{1, 2})

	v := Vertex{1, 2}
	v.X = 4
	fmt.Println(v.X)
}
~~~

##### Pointers to structs
* structのフィールドは、structのポインタを通してアクセスすることもできます。
* フィールド X を持つstructのポインタ p がある場合、フィールド X にアクセスするには (*p).X のように書くことができます。しかし、この表記法は大変面倒ですので、Goでは代わりに p.X と書くこともできます。
~~~
type Vertex struct {
	X int
	Y int
}

func main() {
	v := Vertex{1, 2}
	p := &v
	p.X = 1e9
	fmt.Println(v)
}
~~~

##### Struct Literals
* structリテラルは、フィールドの値を列挙することで新しいstructの初期値の割り当てを示しています。
* Name: 構文を使って、フィールドの一部だけを列挙することができます(この方法でのフィールドの指定順序は関係ありません)。 例では X: 1 として X だけを初期化しています。
* & を頭に付けると、新しく割り当てられたstructへのポインタを戻します。
~~~
type Vertex struct {
	X, Y int
}

var (
	v1 = Vertex{1, 2}  // has type Vertex
	v2 = Vertex{X: 1}  // Y:0 is implicit
	v3 = Vertex{}      // X:0 and Y:0
	p  = &Vertex{1, 2} // has type *Vertex
)

func main() {
	fmt.Println(v1, p, v2, v3)
}
~~~

##### Arrays
* [n]T 型は、型 T の n 個の変数の配列を表します。(例：intの10個の配列 → var a [10]int)
* 配列の長さは、型の一部分です。ですので、配列のサイズを変えることはできません。
~~~
	var a [2]string
	a[0] = "Hello"
	a[1] = "World"
	fmt.Println(a[0], a[1])
	fmt.Println(a)

	primes := [6]int{2, 3, 5, 7, 11, 13}
	fmt.Println(primes)
~~~

##### Slices
* 配列は固定長です。一方で、スライスは可変長です。
* 型 []T は 型 T のスライスを表します。
* コロンで区切られた二つのインデックス low と high の境界を指定することによってスライスが形成されます。(a[low : high])
* これは最初の要素を含む half-open レンジを選択しますが、最後の要素は省かれます。
* 次の式は a の要素の内 1 から 3 を含むスライスを作ります。
~~~
a[1:4]
~~~

~~~
	primes := [6]int{2, 3, 5, 7, 11, 13}

	var s []int = primes[1:4]
	fmt.Println(s)
~~~

* スライスは配列への参照のようなものです。スライスはどんなデータも格納しておらず、単に元の配列の部分列を指し示しています。
* スライスの要素を変更すると、その元となる配列の対応する要素が変更されます。
* 同じ元となる配列を共有している他のスライスは、それらの変更が反映されます。
~~~
	names := [4]string{
		"John",
		"Paul",
		"George",
		"Ringo",
	}
	fmt.Println(names)

	a := names[0:2]
	b := names[1:3]
	fmt.Println(a, b)

	b[0] = "XXX"
	fmt.Println(a, b)
	fmt.Println(names)
~~~

* スライスのリテラルは長さのない配列リテラルのようなものです。
* これは配列リテラルです:
~~~
[3]bool{true, true, false}
~~~
* そして、これは上記と同様の配列を作成し、それを参照するスライスを作成します:
~~~
[]bool{true, true, false}
~~~

* スライスするときは、それらの既定値を代わりに使用することで上限または下限を省略することができます。既定値は下限が 0 で上限はスライスの長さです。
* 以下の配列において
~~~
var a [10]int
~~~
これらのスライス式は等価です:
~~~
a[0:10]
a[:10]
a[0:]
a[:]
~~~

* スライスは長さ( length )と容量( capacity )の両方を持っています。
* スライスの長さは、それに含まれる要素の数です。
* スライスの容量は、スライスの最初の要素から数えて、元となる配列の要素数です。
* スライス s の長さと容量は len(s) と cap(s) という式を使用して得ることができます。
* 十分な容量を持って提供されているスライスを再スライスすることによって、スライスの長さを伸ばすことができます。 その容量を超えて伸ばしたときに何が起こるかを見るため、プログラム例でのスライスのいずれかの操作を変更してみてください。
~~~
func main() {
	s := []int{2, 3, 5, 7, 11, 13}
	printSlice(s)

	// Slice the slice to give it zero length.
	s = s[:0]
	printSlice(s)

	// Extend its length.
	s = s[:4]
	printSlice(s)

	// Drop its first two values.
	s = s[2:]
	printSlice(s)
}

func printSlice(s []int) {
	fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)
}
~~~

* スライスのゼロ値は nil です。
* nil スライスは 0 の長さと容量を持っており、何の元となる配列も持っていません。

* スライスは、組み込みの make 関数を使用して作成することができます。 これは、動的サイズの配列を作成する方法です。
* make 関数はゼロ化された配列を割り当て、その配列を指すスライスを返します。
~~~
a := make([]int, 5)  // len(a)=5
~~~

* make の3番目の引数に、スライスの容量( capacity )を指定できます。 cap(b) で、スライスの容量を返します。
~~~
func main() {
	a := make([]int, 5)
	printSlice("a", a)

	b := make([]int, 0, 5)
	printSlice("b", b)

	c := b[:2]
	printSlice("c", c)

	d := c[2:5]
	printSlice("d", d)
}

func printSlice(s string, x []int) {
	fmt.Printf("%s len=%d cap=%d %v\n",
		s, len(x), cap(x), x)
}
~~~

* スライスは、他のスライスを含む任意の型を含むことができます。
~~~
import (
	"fmt"
	"strings"
)

func main() {
	// Create a tic-tac-toe board.
	board := [][]string{
		[]string{"_", "_", "_"},
		[]string{"_", "_", "_"},
		[]string{"_", "_", "_"},
	}

	// The players take turns.
	board[0][0] = "X"
	board[2][2] = "O"
	board[1][2] = "X"
	board[1][0] = "O"
	board[0][2] = "X"

	for i := 0; i < len(board); i++ {
		fmt.Printf("%s\n", strings.Join(board[i], " "))
	}
}
~~~

* スライスへ新しい要素を追加するには、Goの組み込みの append を使います。 append についての詳細は [documentation](https://golang.org/pkg/builtin/#append) を参照してみてください。
~~~
func append(s []T, vs ...T) []T
~~~
* 上の定義を見てみましょう。 append への最初のパラメータ s は、追加元となる T 型のスライスです。 残りの vs は、追加する T 型の変数群です。
* append の戻り値は、追加元のスライスと追加する変数群を合わせたスライスとなります。
* もし、元の配列 s が、変数群を追加する際に容量が小さい場合は、より大きいサイズの配列を割り当て直します。 その場合、戻り値となるスライスは、新しい割当先を示すようになります。(スライスについてより詳しく学ぶには、[Slices: usage and internals](https://blog.golang.org/go-slices-usage-and-internals)を読んでみてください)

~~~
func main() {
	var s []int
	printSlice(s)

	// append works on nil slices.
	s = append(s, 0)
	printSlice(s)

	// The slice grows as needed.
	s = append(s, 1)
	printSlice(s)

	// We can add more than one element at a time.
	s = append(s, 2, 3, 4)
	printSlice(s)
}

func printSlice(s []int) {
	fmt.Printf("len=%d cap=%d %v\n", len(s), cap(s), s)
}
~~~

##### Range
* for ループに利用する range は、スライスや、マップ( map )をひとつずつ反復処理するために使います。
* スライスをrangeで繰り返す場合、rangeは反復毎に2つの変数を返します。 1つ目の変数はインデックス( index )で、2つ目はインデックスの場所の要素のコピーです。
~~~
var pow = []int{1, 2, 4, 8, 16, 32, 64, 128}

func main() {
	for i, v := range pow {
		fmt.Printf("2**%d = %d\n", i, v)
	}
}
~~~

* インデックスや値は、 " _ "(アンダーバー) へ代入することで捨てることができます。もしインデックスだけが必要なのであれば、 " , value " を省略します。
~~~
	pow := make([]int, 10)
	for i := range pow {
		pow[i] = 1 << uint(i) // == 2**i
	}
	for _, value := range pow {
		fmt.Printf("%d\n", value)
	}
~~~

* [Exercise](https://go-tour-jp.appspot.com/moretypes/18)

##### Maps
* map はキーと値とを関連付けます。
* マップのゼロ値は nil です。 nil マップはキーを持っておらず、またキーを追加することもできません。
* make 関数は指定された型の、初期化され使用できるようにしたマップを返します。
~~~
type Vertex struct {
	Lat, Long float64
}

var m map[string]Vertex

func main() {
	m = make(map[string]Vertex)
	m["Bell Labs"] = Vertex{
		40.68433, -74.39967,
	}
	fmt.Println(m["Bell Labs"])
}
~~~

* mapリテラルは、structリテラルに似ていますが、 キーが必要です。
~~~
type Vertex struct {
	Lat, Long float64
}

var m = map[string]Vertex{
	"Bell Labs": Vertex{
		40.68433, -74.39967,
	},
	"Google": Vertex{
		37.42202, -122.08408,
	},
}

func main() {
	fmt.Println(m)
}
~~~

* もし、mapに渡すトップレベルの型が単純な型名である場合は、リテラルの要素から推定できますので、その型名を省略することができます。
~~~
type Vertex struct {
	Lat, Long float64
}

var m = map[string]Vertex{
	"Bell Labs": {40.68433, -74.39967},
	"Google":    {37.42202, -122.08408},
}

func main() {
	fmt.Println(m)
}
~~~

* Mutating Maps
* map m の操作を見ていきましょう。
* m へ要素(elem)の挿入や更新:
~~~
m[key] = elem
~~~
* 要素の取得:
~~~
elem = m[key]
~~~
* 要素の削除:
~~~
delete(m, key)
~~~
* キーに対する要素が存在するかどうかは、2つの目の値で確認します:
~~~
elem, ok = m[key]
~~~
* もし、 m に key があれば、変数 ok は true となり、存在しなければ、 ok は false となります。
* なお、mapに key が存在しない場合、 elem はmapの要素の型のゼロ値となります。
* Note: もし elem や ok を宣言していないのであれば、次のように := で短く表現できます:
~~~
elem, ok := m[key]
~~~

~~~
func main() {
	m := make(map[string]int)

	m["Answer"] = 42
	fmt.Println("The value:", m["Answer"])

	m["Answer"] = 48
	fmt.Println("The value:", m["Answer"])

	delete(m, "Answer")
	fmt.Println("The value:", m["Answer"])

	v, ok := m["Answer"]
	fmt.Println("The value:", v, "Present?", ok)
}
~~~

* [Exercise](https://go-tour-jp.appspot.com/moretypes/23)

##### Function values
* 関数も変数です。他の変数のように関数を渡すことができます。
* 関数値( function value )は、関数の引数に取ることもできますし、戻り値としても利用できます。
~~~
import (
	"fmt"
	"math"
)

func compute(fn func(float64, float64) float64) float64 {
	return fn(3, 4)
}

func main() {
	hypot := func(x, y float64) float64 {
		return math.Sqrt(x*x + y*y)
	}
	fmt.Println(hypot(5, 12))

	fmt.Println(compute(hypot))
	fmt.Println(compute(math.Pow))
}
~~~

##### Function closures
* Goの関数は [クロージャ( closure )](https://ja.wikipedia.org/wiki/%E3%82%AF%E3%83%AD%E3%83%BC%E3%82%B8%E3%83%A3) です。 クロージャは、それ自身の外部から変数を参照する関数値です。 この関数は、参照された変数へアクセスして変えることができ、その意味では、その関数は変数へ"バインド"( bind )されています。
* 例えば、 adder 関数はクロージャを返しています。 各クロージャは、それ自身の sum 変数へバインドされます。
~~~
func adder() func(int) int {
	sum := 0
	return func(x int) int {
		sum += x
		return sum
	}
}

func main() {
	pos, neg := adder(), adder()
	for i := 0; i < 10; i++ {
		fmt.Println(
			pos(i),
			neg(-2*i),
		)
	}
}
~~~

* [Exercise](https://go-tour-jp.appspot.com/moretypes/26)

# 参考
* [The Go Programming Language](https://golang.org/)  
* [Go (プログラミング言語)](https://ja.wikipedia.org/wiki/Go_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E))