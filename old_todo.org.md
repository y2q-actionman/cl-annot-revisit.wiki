- [X] macroexpand 的な関数は、展開に失敗したら元の値を返す。

- [X] defmethod を defgeneric にまとめる？

- [X] 各所の find- 系を  defmethod にする

- [X] apply-at-macro の (lambda (form)) を curry できる説

- [X] apply-at-macro を整理 ;; apply-macro-recursively とかに変える？ -> apply-at-macro-for-each-form にした

- [X] operator の状態を調べる関数を1ファイルに切り出す？ operator-traits 的な。
      -> これはこれでバラバラになってしまう (@documentation 近辺に docstring 関連を置くべきでは？) ので止めた。

- [X] at-syntax-arity のデフォルトを1にする。基本、適用可能にする。
- [X] at-syntax の :inline を切る。 compat 専用にするか。 read-time-expansion とかに変える。
- [X] compat を load したときにだけ :inline を defmethod する。
      -> 別の方法 (compat の inline 検索を流用)で実装。

- [X] special operator を足す。
      -> 個別のハンドラでやるべし
- [X] operator-take-local-declaration-p は余計なお世話な気がするので削除。
      warn-around-defsetf-like もそうかな？
      local 定義系も。

- [X] 複数 form だったら locally に入れて終わり。 ーー でもないか。ローカル変数の ignore とか。

- [X] declaim, proclaim をサポート

- [X] optimize の実装の整理

- [X] lambda form もやっとく。

- [X] 単品 @ はあきらめる。 ; いや、下で復活させようとしてたわ。

- [X] テストケース追加 ; あとは reader, compat

- [X] compat を load した場合は alias を使えるようにする？ 見栄えの問題で。
      ; なってる？ とも思ったが、 CL シンボルからの解決をするのが主な用途なのであった。

- [X] @() を使えるようにする
- [X] @() テスト追加

- [X] #@() を消す。 @() で要らなくなる。 -> :infinite にする？ -> 消すのも面倒なので今のままでいいか。
      -> でも @() をメインに据えるとなると要らなそうだし、技術的に見所もないので消した。
      -> :infinite の紹介に便利そうなので復活させるか。

- [X] (@ ...) を使えるようにする;  commit 6531c7c3060dfaedb7592726d17310604101c3e6
      -> これは nest マクロ。わざわざ再実装する必要はないか。

- [X] やっぱり read-time-expansion を read-time-eval とみなすのは失礼な気がする。
      inline 時のみ別の関数に転送するか。

- [X] defsystem を改名する。 '/' が邪魔。

- [X] LICENSE 足す

- [X] README 追加
  - required系: https://lisp-journey.gitlab.io/blog/how-to-check-slots-types-at-make-instance/
  - :alias は明示的に取り除いた。理由1: macro 書けばいい。理由2: 元の用途が CL package との衝突回避。
  - @ よりも複数囲う方がよくない？ の例

- [X] README に以下追記
      Why I don't like eval-always http://random-state.net/log/3387124996.html
      I Still Don't Like EVAL-ALWAYS http://random-state.net/log/3387296853.html

      'Before Using this' とか書いて、例の Reddit と一緒に掲示しておこう。

      nest も

- [X] README: @-syntax は @() をメインにして、 arity 設定する方を隅においやるか。

- [X] README: Before using this ... とか書いて、 nest とかなんとかを紹介する。

- [X] README のコードをテスト; README にしかないものはテストを足した。

- [X] CI 追加

- [X] Readme から Wiki 行き
  - Many bugs of cl-annot.
  -

- [X] Quicklisp 依頼
