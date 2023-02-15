# CODETOONへようこそ

> CODETOONとは

我々は、ゲーム性を持ち合わせた新しい「プログラミング言語」である「TOON」を開発した。<br>
これはバイオコードから作っているものではなく、ベースを「JAVA」とし、解析木のアルゴリズムを用いて作成されている。<br>
似たようなものとして「Processing」などが挙げられる。<br>
しかし、この言語の最大の特徴は「ゲーム性を兼ね備えている」ということ。<br>
つまり、この言語は何かアプリケーションを作成するために開発されたものではなく、ゲームを攻略するためのツールとして生まれた。<br>
CODETOONとはTOON言語を使って遊ぶゲームのことである。


> このゲームの目的

2020年度、日本ではプログラミング、情報処理が小学生から高校生の間で必修化となった。<br>
これは文部科学省が正式に定めたものであり、「コンピュータの仕組みを理解するため」や「問題発見力や問題解決力を身に付けるため」が目的とされている。<br>
しかし，我々は「アルゴリズムを淡々と理解させるだけでは学生たちのモチベーションに繋がらないのではないか」と考えた．この問題を解決するには，すぐ目に見える実績と達成感に加え，友人と知識をぶつけ合い「○○君より上へ」という競争心が何よりモチベーションになるのではないかと考えた．<br>
そこで、以上の条件を満たす言語とゲーム、「ＣＯＤＥＴＯＯＮ」が誕生した。

>関数紹介
## Ver ~ 1.4.0
### `attack(Memory m)`

* 引数:Memory
* 戻り値：なし
* mに攻撃を仕掛ける。成功した場合は対象のMemoryが「赤」になる。

### `attack(Memory m, int pass)`

* 引数:Memory, 対象のMemoryのパスワード
* 戻り値：なし
* mに攻撃を仕掛ける。成功した場合（passがmのpassと同値だった場合）は対象のMemoryが「赤」になる。

### `memory[i][c].setPass(int value)`

* エンフォーサー: Memory
* 引数:int value
* 戻り値：なし
* エンフォーサーにPassがなかった場合、valueをPassとして設定する。

### `memory[i][c].setPass(int before, int after)`

* エンフォーサー: Memory
* 引数:int型のbefore, after
* 戻り値：なし
* もし、エンフォーサーの、valueをPassとして設定する。


### `recovery(Memory m)`

* 引数:Memory
* 戻り値：なし
* 攻撃されたmをリカバリーする。成功した場合は対象のMemoryが「白」になる。

### `recovery(Memory m, int pass)`

* 引数:Memory, 対象のMemoryのパスワード
* 戻り値：なし
* 攻撃されたmをリカバリーする。成功した場合（passがmのpassと同値だった場合）は対象のMemoryが「赤」になる。


### `memory[i][c].connect()`

* エンフォーサー: Memory
* 引数:なし
* 戻り値：なし
* Passがない場合、エンフォーサーにアクセスする。


### `memory[i][c].connect(int pass)`

* エンフォーサー: Memory
* 引数:pass
* 戻り値：なし
* もしエンフォーサーのPassがpassだった場合、アクセスする。

### `for(int value, boolean bool, action){INSIDE}`

* 引数:value, bool, action
* 戻り値：なし
* 最初にvalueをインスタンスし、もしboolがtrueならINSIDEを実行する。もし、INSIDEの実行が終わったらactionを実行する。

### `if(boolean b){ INSIDE }`

* 引数:b
* 戻り値：なし
* もし、bがtrueならINSIDEを実行する。

### `getW()`

* 引数:なし
* 戻り値：int型
* メモリーの幅を取得する。

### `getH()`

* 引数:なし
* 戻り値：int型
* メモリーの高さを取得する。

### `random()`

* 引数:なし
* 戻り値：int型
* ランダムで値を取得する。

### `random(int v)`

* 引数:int型のv
* 戻り値：int型
* 0~vまでの整数の中から、ランダムで値を取得する。

### `random(int v1, int v2)`

* 引数:なし
* 戻り値：int型のv1とv2
* v1~v2までの整数の中から、ランダムで値を取得する。

## Ver 1.5.0

### `memory[i][c].mode(MODE)`
* エンフォーサー:Memory
* 引数:MODEの型引数
* 戻り値：なし
*対象のMemoryをMODEに変更する。


### `memory[i][c].mode(MODE, pass)`
* エンフォーサー:Memory
* 引数:MODEの型引数とpass
* 戻り値：なし
*もし対象のPassとpassが正しければ、MemoryをMODEに変更する

### `SaveMemory[i][c].run()`
* エンフォーサー:SaveMemory
* 引数:なし
* 戻り値：なし
*対象のSaveMemoryを実行する

### `SaveMemory[i][c].run(pass)`
* エンフォーサー:SaveMemory
* 引数:pass
* 戻り値：なし
*もし対象のPassとpassが正しければ、SaveMemoryを実行する。

### `SaveMemory[i][c].call()`
* エンフォーサー:SaveMemory
* 引数:なし
* 戻り値：なし
*SaveMemoryのソースコードを呼び出す。

### `SaveMemory[i][c].call(pass)`
* エンフォーサー:SaveMemory
* 引数:pass
* 戻り値：なし
*もし対象のPassとpassが正しければ、SaveMemoryのソースコードを呼び出す。

## Ver.1.6.0

### `getUpMemory()`
* 所有:Memory
* 引数:なし
* 戻り値：Memory型
* 実行したメモリーの上のメモリーを取得する

### `getDownMemory()`
* 所有:Memory
* 引数:なし
* 戻り値：Memory型
* 実行したメモリーの下のメモリーを取得する

### `getLeftMemory()`
* 所有:Memory
* 引数:なし
* 戻り値：Memory型
* 実行したメモリーの左のメモリーを取得する

### `getRightMemory()`
* 所有:Memory
* 引数:なし
* 戻り値：Memory型
* 実行したメモリーの右のメモリーを取得する
