
## とりあえず学習で得たことをここに書く

### State のリフトアップ

state を親コンポーネントにリフトアップ (lift up) することは  React コンポーネントのリファクタリングでよくあることらしい〜

参考情報：
https://ja.reactjs.org/tutorial/tutorial.html#inspecting-the-starter-code

***

### return の後のカッコはなぜつける？

return の後にセミコロンを挿入するのを防ぐため

***

### propsの命名

React では、イベントを表す props には on[Event] という名前、イベントを処理するメソッドには handle[Event] という名前を付けるのが慣習になっているらしい・・

***

### 関数コンポーネント

React における関数コンポーネントとは、render メソッドだけを有して自分の state を持たないコンポーネントを、よりシンプルに書くための方法

***

### 後で学習する

shouldComponentUpdate()について

▼パフォーマンス最適化
https://ja.reactjs.org/docs/optimizing-performance.html#examples

学習前所感：
VueでいうとWatch的なもの？

***

### 後でおさらい

* push()とconcat()のおさらい・・

なんで？おさらいしようかとおもったのか・・

▼下記補足を見たため・・
> push() メソッドの方に慣れているかもしれませんが、それと違って concat() は元の配列をミューテートしないため、こちらを利用します。

https://ja.reactjs.org/tutorial/tutorial.html#adding-time-travel

pushは・・既存の配列に追加（破壊的）
concatは追加して新しい配列を返す（非破壊的）
