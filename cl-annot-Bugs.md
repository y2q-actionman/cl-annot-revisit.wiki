# バグ

## `@doc` 関連

* @doc を body がない defun, defmethod などにつけると、戻り値を置き換えてしまう。
* （上記 [reddit](http://d.hatena.ne.jp/keyword/reddit) での指摘）
* @doc を、defvar の初期値を与えない (defvar *foo*) 用法の式に使うとエラーになる。
* また、 @doc を docstring がある関数に適用すると、処理系によってはエラーになる。
* method-qualifier を持つ defmethod に与えると、規格違反のコードに展開される。

## declarations 関連

* [ANSI](http://d.hatena.ne.jp/keyword/ANSI) CL の [declaration](http://www.lispworks.com/documentation/HyperSpec/Body/d_declar.htm) という宣言は proclamation にしか使えず、 declaration に使ってはいけないのだが、 @declaration は declare の内部に展開してしまい、結果として規格違反のコードが生成される。
* @ignore, @ignorable, @dynamic-extent には、 (function <関数名>) が渡せない。例えば @ignore (function foo) と書くと、 (declare (ignore function foo)) とフラットに展開されてしまい、結果として関数を ignore する記法が書けない。

## defstruct 関連

* defstruct オプションの (:constructor) （デフォルトのコンストラクタ関数を作る）が、 (:constructor nil) （コンストラクタ関数を作らない）と混同されて扱われる。
* また、 (:constructor nil) を二回書くと、コンストラクタ関数を作らないのにデフォルトのコンストラクタ関数と同名のシンボルが export される。

# あまりよくない挙動

* `:inline` オプションを使うと read-time に `macroexpand` する。この挙動は他の Common Lisp 標準関数は行わない。理解するのが難しい。
* `progn` で囲った form に作用する場合は、最後の form にしか作用しない。
* CL シンボルでない macro-form を先に展開してしまう。これはネストした annotation を展開するために行なっている。他パッケージの macro form を破壊してしまうため、 `macrolet` で引っ掛けるようなコードでは問題が起きる可能性がある。 