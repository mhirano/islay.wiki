### Your first islay

1. Implement a worker (See `WorkerSample.h` and `WorkerSample.cpp`)
1. Register the worker to engine (See `Engine.h` and `Engine.cpp`)
1. Add a button to run the worker (See `Application.cpp`)

<!--
islayを使ったプログラミングする方法を，簡単な例で説明します．
ここでは，読み込んだ画像に対してガウシアンをかけるだけの単純なプログラムを実装してみましょう．

islayを使ってプログラミングするためには，islayがアルゴリズムを実行している仕組みを理解しておくことが重要です．
最初に
仕組みを理解する上で重要なのは，`Worker`と`WorkerManager`と`Engine`です．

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

TODO: ThreadSafeQueueを追加

-->
