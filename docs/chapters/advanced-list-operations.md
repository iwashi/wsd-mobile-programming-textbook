この章は発展の内容で、講義動画では扱いません。

第27章で学んだ関数を引数に渡す仕組みを使って、リストの加工や並べ替え、集計を行います。

## whereとmapでリストを加工する

リストには、関数を受け取るメソッドが用意されています。
`where` は条件に合う要素だけを選び、`map` はすべての要素を変換します。

```dart
void main() {
  List<int> scores = [85, 42, 98, 60];

  List<int> passed = scores.where((score) => score >= 60).toList();
  print(passed);

  List<String> labels = scores.map((score) => '$score点').toList();
  print(labels);

  print(scores.any((score) => score == 100)); // 1つでも当てはまるか
  print(scores.every((score) => score >= 40)); // すべて当てはまるか
}
```

```text
[85, 98, 60]
[85点, 42点, 98点, 60点]
false
true
```

`where` と `map` の結果は `Iterable` という型で、リストそのものではありません。
`List` が必要なときは `toList()` で変換します。

`for` で書くと、結果を入れるリストの準備や `add` が必要です。
`where` と `map` なら、何を選ぶのか、どう変換するのかだけを書けます。
Flutterでは、データのリストをWidgetのリストに変換するときに `map` をよく使います。

```dart
Column(
  children: names.map((name) => Text(name)).toList(),
)
```

## 並べ替えと集計

`sort` は、リスト自体を並べ替えます。
引数の関数で順序を指定でき、`compareTo` は2つの値の大小を比較するメソッドです。
`fold` は、初期値から始めて要素を順に足し込むような集計に使います。

```dart
void main() {
  List<int> scores = [85, 42, 98];

  scores.sort((a, b) => b.compareTo(a)); // 大きい順
  print(scores);

  int total = scores.fold(0, (sum, score) => sum + score);
  print(total);
}
```

```text
[98, 85, 42]
225
```
