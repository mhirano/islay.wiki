### Your first islay

1. Implement a worker (See `WorkerSample.h` and `WorkerSample.cpp`)
1. Register the worker to engine (See `Engine.h` and `Engine.cpp`)
1. Add a button to run the worker (See `Application.cpp`)

<!--

### Brewing islay
islayを使ってプログラミングするためには，まずislayの仕組みを理解しておくことが重要です．
仕組みを理解する上で重要なキーワードが3つあります．
`Worker`と`WorkerManager`と`Engine`です．

`Worker`とは，実際にアルゴリズムが行う処理を担うクラスです．
`Worker::run`に，みなさんが実装した画像処理のアルゴリズムや，外部の機器を駆動するコントローラを記述します．
各ワーカーは，それぞれ対応する`WorkerManager`によって管理されています．
このWorkerManagerは，そのワーカーを起動するスレッドの管理や，
ワーカーが現在仕事を行っているか否かといった状態を管理することを行っています．
`Worker`と`WorkerManager`は一対一に対応します．

大抵のプログラムでは，`Worker`は１つではなく，複数の`Worker`が同時に処理を行います．
つまり，各`Worker`に対応する`WorkerManager`が`Worker`の数だけ存在することになります．
これらの`WorkerManager`を管理する役割を担うのが，`Engine`です．
あるWorkerの状態を知りたいときは，`Engine`に問い合わせれば教えてくれますし，
Workerを起動したり，停止したり，削除したりするのも`Engine`が行ってくれます．

みなさんがプログラミングする上では，WorkerManageｒの存在を意識する必要はあまりありません．
実装したいアルゴリズムをWorkerの中に実装したあとは，
Engineに「そのワーカー（に対応するWorkerManager）を管理してください」と依頼すればOKです．

### Your first islay
islayを使ったプログラミングする方法を，簡単な例で説明します．
ここでは，読み込んだ画像に対してガウシアンをかけるだけの単純なプログラムを実装してみましょう．
[セットアップ](https://github.com/mhirano/islay/wiki/Setup)が済み次第，下に進んでください．
（以下のコードはすでに実装済みなので，対応する場所を確認しましょう．）

#### 1. Workerを実装する
> *対応するファイル：`WorkerSample.h, WorkerSample.cpp`*

まず最初に行うことは，自分がやりたい処理を定義するWorkerクラスを作成することです．
ここでは，`WorkerSample`というワーカーを作ってみましょう．
まず，`WorkerSample.h'というファイルを用意し，その中にWorkerSampleクラスを定義します．
WorkerSampleクラスは，WorkerBaseクラスを継承し，作成します．あまり詳しくない人は，
```C++
class WorkerSample : public WorkerBase
```
とするとだけ覚えておいてください．  
次に，このクラスのコンストラクタ`WorkerSample()`を定義します．
```C++
explicit WorkerSample(): WorkerBase(){};
```
をWorkerSampleクラスに追加します．
最後に，このクラスの最も重要な関数である`run()`関数を実装します．
さきほどEngineからワーカーを起動すると説明しましたが，このときにワーカー側が実行する関数がこの関数です．
つまり，ここに行いたい処理，この例では画像にブラーをかける処理を実装していきます．
今回の例では，定義と実装を分けるので，ここでは
```C++
bool run(const std::shared_ptr<void> data);
```
と定義のみ書きます．
引数として渡している`data`は，Engineから何かしらのデータをワーカーに渡したいときに使用します．
#### 2. Engineにワーカーを登録する
#### 3. hoge

さて，上のステップを踏む中で，`WorkerSampleWithAppMsg`というクラスの実装例にお気づきかもしれません．
これは，islayでマルチスレッドプログラミングを行うためには欠かせない`InterThreadMessenger`と呼ぶ仕組みを用いたWorkerです．
islayを最大限活用したい方は，続けて下に進んでください．

### Advanced islay
#### Inter-thread communication
プラクティカルなプログラムを組む場合，スレッド間でデータのやり取りが必要となります．

#### others

-->