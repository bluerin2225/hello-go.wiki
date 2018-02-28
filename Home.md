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

##### Methods
* Goには、クラスのしくみはありませんが、型にメソッドを定義できます。
* メソッドは、特別なレシーバ( receiver )引数を関数に取ります。
* レシーバは、 func キーワードとメソッド名の間に自身の引数リストで表現します。
* この例では、 Abs メソッドは v という名前の Vertex 型のレシーバを持つことを意味しています。
~~~
import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(v.Abs())
}
~~~

* メソッドは、レシーバ引数を伴う関数、でしたね？この Abs は、先ほどの例から機能を変えずに通常の関数として記述しています。
~~~
import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func Abs(v Vertex) float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(Abs(v))
}
~~~

* 例で挙げたstructの型だけではなく、任意の型(type)にもメソッドを宣言できます。
* 例は、 Abs メソッドを持つ、数値型の MyFloat 型です。
* レシーバを伴うメソッドの宣言は、レシーバ型が同じパッケージにある必要があります。 他のパッケージに定義している型に対して、レシーバを伴うメソッドを宣言できません （組み込みの int などの型も同様です）。
~~~
import (
	"fmt"
	"math"
)

type MyFloat float64

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

func main() {
	f := MyFloat(-math.Sqrt2)
	fmt.Println(f.Abs())
}
~~~

* ポインタレシーバでメソッドを宣言できます。
* これはレシーバの型が、ある型 T への構文 *T があることを意味します。 （なお、 T は *int のようなポインタ自身を取ることはできません）
* 例では *Vertex に Scale メソッドが定義されています。
* ポインタレシーバを持つメソッド(ここでは Scale )は、レシーバが指す変数を変更できます。 レシーバ自身を更新することが多いため、変数レシーバよりもポインタレシーバの方が一般的です。
* Scale の宣言(line 16)から * を消し、プログラムの振る舞いがどう変わるのかを確認してみましょう。
* 変数レシーバでは、 Scale メソッドの操作は元の Vertex 変数のコピーを操作します。 （これは関数の引数としての振るまいと同じです）。 つまり main 関数で宣言した Vertex 変数を変更するためには、Scale メソッドはポインタレシーバにする必要があるのです。
~~~
import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
	v.Scale(10)
	fmt.Println(v.Abs())
}
~~~
* ここで、 Abs と Scale メソッドは関数として書きなおしてあります。
* 再度、line 16から * を消してください。 なぜ振る舞いが変わったのかわかりますか？ コンパイルするために、さらに何が必要でしょうか。(よくわからなくても、次のページに行きましょう)
~~~
package main

import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func Abs(v Vertex) float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func Scale(v *Vertex, f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
	Scale(&v, 10)
	fmt.Println(Abs(v))
}
~~~
* 下の2つの呼び出しを比べると、ポインタを引数に取る ScaleFunc 関数は、ポインタを渡す必要があることに気がつくでしょう:
~~~
var v Vertex
ScaleFunc(v, 5)  // Compile error!
ScaleFunc(&v, 5) // OK
~~~
* メソッドがポインタレシーバである場合、呼び出し時に、変数、または、ポインタのいずれかのレシーバとして取ることができます:
~~~
var v Vertex
v.Scale(5)  // OK
p := &v
p.Scale(10) // OK
~~~
* v.Scale(5) のステートメントでは、 v は変数であり、ポインタではありません。 メソッドでポインタレシーバが自動的に呼びだされます。
* Scale メソッドはポインタレシーバを持つ場合、Goは利便性のため、 v.Scale(5) のステートメントを (&v).Scale(5) として解釈します。
~~~
type Vertex struct {
	X, Y float64
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func ScaleFunc(v *Vertex, f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
	v.Scale(2)
	ScaleFunc(&v, 10)

	p := &Vertex{4, 3}
	p.Scale(3)
	ScaleFunc(p, 8)

	fmt.Println(v, p)
}
~~~
* 逆にも見てみましょう。変数の引数を取る関数は、特定の型の変数を取る必要があります:
~~~
var v Vertex
fmt.Println(AbsFunc(v))  // OK
fmt.Println(AbsFunc(&v)) // Compile error!
~~~
* メソッドが変数レシーバである場合、呼び出し時に、変数、または、ポインタのいずれかのレシーバとして取ることができます:
~~~
var v Vertex
fmt.Println(v.Abs()) // OK
p := &v
fmt.Println(p.Abs()) // OK
~~~
* この場合、 p.Abs() は (*p).Abs() として解釈されます。
~~~
import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func AbsFunc(v Vertex) float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(v.Abs())
	fmt.Println(AbsFunc(v))

	p := &Vertex{4, 3}
	fmt.Println(p.Abs())
	fmt.Println(AbsFunc(*p))
}
~~~
* ポインタレシーバを使う2つの理由があります。
* ひとつは、メソッドがレシーバが指す先の変数を変更するためです。
* ふたつに、メソッドの呼び出し毎に変数のコピーを避けるためです。 例えば、レシーバが大きな構造体である場合に効率的です。
* 例では、 Abs メソッドはレシーバ自身を変更する必要はありませんが、 Scale と Abs は両方とも *Vertex 型のレシーバです。
* 一般的には、変数レシーバ、または、ポインタレシーバのどちらかですべてのメソッドを与え、混在させるべきではありません。 (この理由は数ページ後にわかります)
~~~
import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func (v *Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	v := &Vertex{3, 4}
	fmt.Printf("Before scaling: %+v, Abs: %v\n", v, v.Abs())
	v.Scale(5)
	fmt.Printf("After scaling: %+v, Abs: %v\n", v, v.Abs())
}
~~~

##### Interfaces
* interface(インタフェース)型は、メソッドのシグニチャの集まりで定義します。
* そのメソッドの集まりを実装した値を、interface型の変数へ持たせることができます。
* 注意: この例は、22行目でエラーになります。 Abs メソッドが、 Vertex ではなく *Vertex の定義であり、 Vertex が Abser インタフェースを実装していないということになるためエラーとなります。
~~~
import (
	"fmt"
	"math"
)

type Abser interface {
	Abs() float64
}

func main() {
	var a Abser
	f := MyFloat(-math.Sqrt2)
	v := Vertex{3, 4}

	a = f  // a MyFloat implements Abser
	a = &v // a *Vertex implements Abser

	// In the following line, v is a Vertex (not *Vertex)
	// and does NOT implement Abser.
	a = v

	fmt.Println(a.Abs())
}

type MyFloat float64

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}
~~~
* 型にメソッドを実装していくことによって、インタフェースを実装(満た)します。 インタフェースを実装することを明示的に宣言する必要はありません( "implements" キーワードは必要ありません)。
* 暗黙のインターフェースは、インターフェースの定義をその実装から切り離します。 インターフェースの実装は、事前の取り決めなしにパッケージに現れることがあります。
~~~
type I interface {
	M()
}

type T struct {
	S string
}

// This method means type T implements the interface I,
// but we don't need to explicitly declare that it does so.
func (t T) M() {
	fmt.Println(t.S)
}

func main() {
	var i I = T{"hello"}
	i.M()
}
~~~
* 下記のように、インターフェースの値は、値と具体的な型のタプルのように考えることができます:
~~~
(value, type)
~~~
* インターフェースの値は、特定の基底になる具体的な型の値を保持します。
* インターフェースの値のメソッドを呼び出すと、その基底型の同じ名前のメソッドが実行されます。

* インターフェース自体の中にある具体的な値が nil の場合、メソッドは nil をレシーバーとして呼び出されます。
* いくつかの言語ではこれは null ポインター例外を引き起こしますが、Go では nil をレシーバーとして呼び出されても適切に処理するメソッドを記述するのが一般的です(この例では M メソッドのように)。
* 具体的な値として nil を保持するインターフェイスの値それ自体は非 nil であることに注意してください。
~~~
type I interface {
	M()
}

type T struct {
	S string
}

func (t *T) M() {
	if t == nil {
		fmt.Println("<nil>")
		return
	}
	fmt.Println(t.S)
}

func main() {
	var i I

	var t *T
	i = t
	describe(i)
	i.M()

	i = &T{"hello"}
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
~~~

* nil インターフェースの値は、値も具体的な型も保持しません。
* 呼び出す 具体的な メソッドを示す型がインターフェースのタプル内に存在しないため、 nil インターフェースのメソッドを呼び出すと、ランタイムエラーになります。
~~~
type I interface {
	M()
}

func main() {
	var i I
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
~~~
* ゼロ個のメソッドを指定されたインターフェース型は、 空のインターフェース と呼ばれます:
~~~
interface{}
~~~
* 空のインターフェースは、任意の型の値を保持できます。 (全ての型は、少なくともゼロ個のメソッドを実装しています。)
* 空のインターフェースは、未知の型の値を扱うコードで使用されます。 例えば、 fmt.Print は interface{} 型の任意の数の引数を受け取ります。
~~~
func main() {
	var i interface{}
	describe(i)

	i = 42
	describe(i)

	i = "hello"
	describe(i)
}

func describe(i interface{}) {
	fmt.Printf("(%v, %T)\n", i, i)
}
~~~

* 型アサーション は、インターフェースの値の基になる具体的な値を利用する手段を提供します。
~~~
t := i.(T)
~~~
* この文は、インターフェースの値 i が具体的な型 T を保持し、基になる T の値を変数 t に代入することを主張します。
* i が T を保持していない場合、この文は panic を引き起こします。
* インターフェースの値が特定の型を保持しているかどうかを テスト するために、型アサーションは2つの値(基になる値とアサーションが成功したかどうかを報告するブール値)を返すことができます。
~~~
t, ok := i.(T)
~~~
* i が T を保持していれば、 t は基になる値になり、 ok は真(true)になります。
* そうでなければ、 ok は偽(false)になり、 t は型 T のゼロ値になり panic は起きません。
* この構文と map から読み取る構文との類似点に注意してください。
~~~
func main() {
	var i interface{} = "hello"

	s := i.(string)
	fmt.Println(s)

	s, ok := i.(string)
	fmt.Println(s, ok)

	f, ok := i.(float64)
	fmt.Println(f, ok)

	f = i.(float64) // panic
	fmt.Println(f)
}
~~~
* 型switch はいくつかの型アサーションを直列に使用できる構造です。
* 型switchは通常のswitch文と似ていますが、型switchのcaseは型(値ではない)を指定し、それらの値は指定されたインターフェースの値が保持する値の型と比較されます。
~~~
switch v := i.(type) {
case T:
    // here v has type T
case S:
    // here v has type S
default:
    // no match; here v has the same type as i
}
~~~
* 型switchの宣言は、型アサーション i.(T) と同じ構文を持ちますが、特定の型 T はキーワード type に置き換えられます。
* このswitch文は、インターフェースの値 i が 型 T または S の値を保持するかどうかをテストします。 T および S の各caseにおいて、変数 v はそれぞれ 型 T または S であり、 i によって保持される値を保持します。 defaultの場合(一致するものがない場合)、変数 v は同じインターフェース型で値は i となります。

##### Stringers
* もっともよく使われているinterfaceの一つに fmt パッケージ に定義されている Stringer があります:
~~~
type Stringer interface {
    String() string
}
~~~
* Stringer インタフェースは、stringとして表現することができる型です。 fmt パッケージ(と、多くのパッケージ)では、変数を文字列で出力するためにこのインタフェースがあることを確認します。
~~~
type Person struct {
	Name string
	Age  int
}

func (p Person) String() string {
	return fmt.Sprintf("%v (%v years)", p.Name, p.Age)
}

func main() {
	a := Person{"Arthur Dent", 42}
	z := Person{"Zaphod Beeblebrox", 9001}
	fmt.Println(a, z)
}
~~~

* [Exercise](https://go-tour-jp.appspot.com/methods/18)

##### Errors
* Goのプログラムは、エラーの状態を error 値で表現します。
* error 型は fmt.Stringer に似た組み込みのインタフェースです:
~~~
type error interface {
    Error() string
}
( fmt.Stringer と同様に、 fmt パッケージは、変数を文字列で出力する際に error インタフェースを確認します。 )
~~~
* よく、関数は error 変数を返します。そして、呼び出し元はエラーが nil かどうかを確認することでエラーをハンドル(取り扱い)します。
~~~
i, err := strconv.Atoi("42")
if err != nil {
    fmt.Printf("couldn't convert number: %v\n", err)
    return
}
fmt.Println("Converted integer:", i)
~~~
* nil の error は成功したことを示し、 nilではない error は失敗したことを示します。
~~~
import (
	"fmt"
	"time"
)

type MyError struct {
	When time.Time
	What string
}

func (e *MyError) Error() string {
	return fmt.Sprintf("at %v, %s",
		e.When, e.What)
}

func run() error {
	return &MyError{
		time.Now(),
		"it didn't work",
	}
}

func main() {
	if err := run(); err != nil {
		fmt.Println(err)
	}
}
~~~
* [Exercise](https://go-tour-jp.appspot.com/methods/20)

##### Readers
* io パッケージは、データストリームを読むことを表現する io.Reader インタフェースを規定しています。
* Goの標準ライブラリには、インタフェース、ファイル、ネットワーク接続、圧縮、暗号化、などで 多くの実装 があります。
* io.Reader インタフェースは Read メソッドを持ちます:
~~~
func (T) Read(b []byte) (n int, err error)
~~~
* Read は、データを与えられたバイトスライスへ入れ、入れたバイトのサイズとエラーの値を返します。 ストリームの終端は、 io.EOF のエラーで返します。
* 例のコードは、 strings.Reader を作成し、 8 byte毎に読み出しています。
~~~
import (
	"fmt"
	"io"
	"strings"
)

func main() {
	r := strings.NewReader("Hello, Reader!")

	b := make([]byte, 8)
	for {
		n, err := r.Read(b)
		fmt.Printf("n = %v err = %v b = %v\n", n, err, b)
		fmt.Printf("b[:n] = %q\n", b[:n])
		if err == io.EOF {
			break
		}
	}
}
~~~
* [Exercise](https://go-tour-jp.appspot.com/methods/22)
* [Exercise](https://go-tour-jp.appspot.com/methods/23)

##### Images
* image パッケージは、以下の Image インタフェースを定義しています：
~~~
package image

type Image interface {
    ColorModel() color.Model
    Bounds() Rectangle
    At(x, y int) color.Color
}
~~~
* Note: Bounds メソッドの戻り値である Rectangle は、 image パッケージの image.Rectangle に定義があります。(詳細は、 [このドキュメント](https://golang.org/pkg/image/#Image) を参照してください。)

* color.Color と color.Model は共にインタフェースですが、定義済みの color.RGBA と color.RGBAModel を使うことで、このインタフェースを無視できます。 これらのインタフェースは、image/color パッケージで定義されています。
~~~
import (
	"fmt"
	"image"
)

func main() {
	m := image.NewRGBA(image.Rect(0, 0, 100, 100))
	fmt.Println(m.Bounds())
	fmt.Println(m.At(0, 0).RGBA())
}
~~~
* [Exercise](https://github.com/bluerin2225/hello-go/wiki/Home/_edit)

##### Goroutines
* goroutine (ゴルーチン)は、Goのランタイムに管理される軽量なスレッドです。
~~~
go f(x, y, z)
と書けば、新しいgoroutineが実行されます。
~~~

~~~
f(x, y, z)
~~~
* f , x , y , z の評価は、実行元(current)のgoroutineで実行され、 f の実行は、新しいgoroutineで実行されます。
* goroutineは、同じアドレス空間で実行されるため、共有メモリへのアクセスは必ず同期する必要があります。 sync パッケージは同期する際に役に立つ方法を提供していますが、別の方法があるためそれほど必要ありません。 (次のスライドで説明します)
~~~
import (
	"fmt"
	"time"
)

func say(s string) {
	for i := 0; i < 5; i++ {
		time.Sleep(100 * time.Millisecond)
		fmt.Println(s)
	}
}

func main() {
	go say("world")
	say("hello")
}
~~~

##### Channels
* チャネル( Channel )型は、チャネルオペレータの <- を用いて値の送受信ができる通り道です。
~~~
ch <- v    // v をチャネル ch へ送信する
v := <-ch  // ch から受信した変数を v へ割り当てる
(データは、矢印の方向に流れます)
~~~
* マップとスライスのように、チャネルは使う前に以下のように生成します:
~~~
ch := make(chan int)
~~~
* 通常、片方が準備できるまで送受信はブロックされます。これにより、明確なロックや条件変数がなくても、goroutineの同期を可能にします。
* サンプルコードは、スライス内の数値を合算し、2つのgoroutine間で作業を分配します。 両方のgoroutineで計算が完了すると、最終結果が計算されます。
~~~
func sum(s []int, c chan int) {
	sum := 0
	for _, v := range s {
		sum += v
	}
	c <- sum // send sum to c
}

func main() {
	s := []int{7, 2, 8, -9, 4, 0}

	c := make(chan int)
	go sum(s[:len(s)/2], c)
	go sum(s[len(s)/2:], c)
	x, y := <-c, <-c // receive from c

	fmt.Println(x, y, x+y)
}
~~~

* チャネルは、 バッファ ( buffer )として使えます。 バッファを持つチャネルを初期化するには、 make の２つ目の引数にバッファの長さを与えます:
~~~
ch := make(chan int, 100)
~~~
* バッファが詰まった時は、チャネルへの送信をブロックします。 バッファが空の時には、チャネルの受信をブロックします。
* バッファが詰まるようにサンプルコードを変更し、何が起きるのかを見てみてください。
~~~
func main() {
	ch := make(chan int, 2)
	ch <- 1
	ch <- 2
	fmt.Println(<-ch)
	fmt.Println(<-ch)
}
~~~
* 送り手は、これ以上の送信する値がないことを示すため、チャネルを close できます。 受け手は、受信の式に2つ目のパラメータを割り当てることで、そのチャネルがcloseされているかどうかを確認できます:
~~~
v, ok := <-ch
~~~
* 受信する値がない、かつ、チャネルが閉じているなら、 ok の変数は、 false になります。
* ループの for i := range c は、チャネルが閉じられるまで、チャネルから値を繰り返し受信し続けます。
* 注意: 送り手のチャネルだけをcloseしてください。受け手はcloseしてはいけません。 もしcloseしたチャネルへ送信すると、パニック( panic )します。
* もう一つ注意: チャネルは、ファイルとは異なり、通常は、closeする必要はありません。 closeするのは、これ以上値が来ないことを受け手が知る必要があるときにだけです。 例えば、 range ループを終了するという場合です。

##### Select
* select ステートメントは、goroutineを複数の通信操作で待たせます。
* select は、複数ある case のいずれかが準備できるようになるまでブロックし、準備ができた case を実行します。 もし、複数の case の準備ができている場合、 case はランダムに選択されます。
~~~
func fibonacci(c, quit chan int) {
	x, y := 0, 1
	for {
		select {
		case c <- x:
			x, y = y, x+y
		case <-quit:
			fmt.Println("quit")
			return
		}
	}
}

func main() {
	c := make(chan int)
	quit := make(chan int)
	go func() {
		for i := 0; i < 10; i++ {
			fmt.Println(<-c)
		}
		quit <- 0
	}()
	fibonacci(c, quit)
}
~~~
* どの case も準備ができていないのであれば、 select の中の default が実行されます。
* ブロックせずに送受信するなら、 default の case を使ってください:
~~~
select {
case i := <-c:
    // use i
default:
    // receiving from c would block
}
~~~

~~~
import (
	"fmt"
	"time"
)

func main() {
	tick := time.Tick(100 * time.Millisecond)
	boom := time.After(500 * time.Millisecond)
	for {
		select {
		case <-tick:
			fmt.Println("tick.")
		case <-boom:
			fmt.Println("BOOM!")
			return
		default:
			fmt.Println("    .")
			time.Sleep(50 * time.Millisecond)
		}
	}
}
~~~

* [Exercise](https://go-tour-jp.appspot.com/concurrency/7)
* [Exercise](https://go-tour-jp.appspot.com/concurrency/8)

##### sync.Mutex
* チャネルが、goroutine間で通信するための素晴らしい方法であることを見てきました。
* しかし、通信が必要ない場合はどうでしょう？ コンフリクトを避けるために、一度に1つのgoroutineだけが変数にアクセスできるようにしたい場合はどうでしょうか？
* このコンセプトは、排他制御( mutual exclusion )と呼ばれ、このデータ構造を指す一般的な名前は mutex (ミューテックス)です。
* Goの標準ライブラリは、排他制御をsync.Mutexと次の二つのメソッドで提供します:
~~~
Lock
Unlock
~~~
* Inc メソッドにあるように、 Lock と Unlock で囲むことで排他制御で実行するコードを定義できます。
* Value メソッドのように、mutexがUnlockされることを保証するために defer を使うこともできます。
~~~
import (
	"fmt"
	"sync"
	"time"
)

// SafeCounter is safe to use concurrently.
type SafeCounter struct {
	v   map[string]int
	mux sync.Mutex
}

// Inc increments the counter for the given key.
func (c *SafeCounter) Inc(key string) {
	c.mux.Lock()
	// Lock so only one goroutine at a time can access the map c.v.
	c.v[key]++
	c.mux.Unlock()
}

// Value returns the current value of the counter for the given key.
func (c *SafeCounter) Value(key string) int {
	c.mux.Lock()
	// Lock so only one goroutine at a time can access the map c.v.
	defer c.mux.Unlock()
	return c.v[key]
}

func main() {
	c := SafeCounter{v: make(map[string]int)}
	for i := 0; i < 1000; i++ {
		go c.Inc("somekey")
	}

	time.Sleep(time.Second)
	fmt.Println(c.Value("somekey"))
}
~~~
* [Exercise](https://go-tour-jp.appspot.com/concurrency/10)

##### Where to Go from here...
* [Goをインストール](https://golang.org/dl/) することで、Go言語を始めることができます。
* Goをインストールしたなら、 [Goのドキュメント](https://golang.org/doc/) は、 次に参考にする にはとても良いものです。 ここにはリファレンスやチュートリアル、ビデオなどがあります。
* Goのコードの構成や、動かし方を学ぶためには、 [この動画](https://www.youtube.com/watch?v=XCsL89YtqCs) を見てください。また、 [How to Write Go Code](https://golang.org/doc/code.html) を読んでください。
* もし、標準ライブラリに関してヘルプが必要なら、 [パッケージリファレンス](https://golang.org/pkg/) を見てください。 言語自身に関してのヘルプは、 [Go言語仕様](https://golang.org/ref/spec) がとても参考になります。
* Goの並行性のモデルについてもっと調べてみたいなら、 [Go Concurrency Patterns](https://www.youtube.com/watch?v=f6kdp27TYZs) ([slides](https://talks.golang.org/2012/concurrency.slide)) や、 [Advanced Go Concurrency Patterns](https://www.youtube.com/watch?v=QDDwwePbDtw) ([slides](https://talks.golang.org/2013/advconc.slide)) を見たり、 codewalk: [Share Memory by Communicating](https://golang.org/doc/codewalk/sharemem/) を読んでみてください。
* Webアプリケーションをはじめてみるなら、 [A simple programming environment](https://vimeo.com/53221558) ([slides](https://talks.golang.org/2012/simple.slide)) を見たり、 チュートリアル: [Writing Web Applications](https://golang.org/doc/articles/wiki/) を読んでみてください。
* [First Class Functions in Go](https://golang.org/doc/codewalk/functions/) では、Goの関数型の興味深い側面を教えてくれます。
* [Go Blog](https://blog.golang.org/) には、Goに関する素晴らしい記事の多くのアーカイブがあります。
* もちろん、 [golang.org](https://golang.org/) も見てください。

# 試してみたもの
* [Writing Web Applications](https://golang.org/doc/articles/wiki/)

# 参考
* [The Go Programming Language](https://golang.org/)  
* [Go (プログラミング言語)](https://ja.wikipedia.org/wiki/Go_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E))