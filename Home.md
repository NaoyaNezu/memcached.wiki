Welcome to the memcached wiki!

# Memcachedでよく使用されるグローバル変数
・POWER_SMALLEST = 1　　　　⇛　　最小のチャンクサイズを持つスラブクラスのID？　　
・POWER_LARGEST = 256 ⇛ 最大のチャンクサイズを持つスラブクラスのID？

# スレッド関連
memcachedのスレッドがどのように生成され，どう動いているかをgdbでプログラムの動作を追いながら調査した．　　　
コマンドは以下のものである．

