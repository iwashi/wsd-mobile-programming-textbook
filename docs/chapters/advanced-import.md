この章は発展の内容で、講義動画では扱いません。

第45章で画面ごとにファイルを分け、第47章で外部パッケージや `dart:math` を読み込みました。
アプリが大きくなると、ファイルの数が増えて `import` の書き方や名前の衝突に悩む場面が出てきます。
この章では、ファイル分割と `import`・`export` の仕組みを整理します。

## 3種類のimport

これまで書いてきた `import` には、大きく3つの種類があります。

| 書き方の例 | 読み込む対象 |
| --- | --- |
| `import 'dart:math';` | Dartの標準ライブラリ（`dart:convert` や `dart:io` など） |
| `import 'package:flutter/material.dart';` | Flutter SDK、外部パッケージ、自分のプロジェクトの `lib` 以下のファイル |
| `import 'screen_a.dart';` | 現在のファイルからの相対パスで指定したファイル |

`pubspec.yaml` の先頭に書かれた `name` が、自分のプロジェクトのパッケージ名です。
そのため、`lib/screens/screen_a.dart` は `import 'package:プロジェクト名/screens/screen_a.dart';` のように `package:` で読み込めます。

同じプロジェクト内のファイルは、相対パスでも読み込めます。

```dart
// lib/screens/screen_a.dart から lib/screens/screen_b.dart を読み込む場合
import 'screen_b.dart';

// 1つ上の階層にある lib/models/item.dart を読み込む場合
import '../models/item.dart';
```

相対パスは短く書けますが、階層が深くなると `../../` のように見通しが悪くなります。
プロジェクト内でも `package:` 形式に揃えておくと、どのファイルから見ても同じ表記になり、ファイルを別のフォルダへ移動したときも修正しやすくなります。

## プライベートはファイル単位

第24章で、名前の先頭に `_` を付けると外から使えなくなると学びました。
Dartでは、この隠蔽の単位はクラスではなくファイル（ライブラリ）です。

同じファイルの中に書かれたコードどうしなら、別のクラスからでも `_` の付いたフィールドやクラスにアクセスできます。
一方、別のファイルに分けると、たとえ同じプロジェクト内であっても `_` の付いた名前にはアクセスできません。

```dart
// lib/counter.dart
class Counter {
  int _value = 0;

  int get value => _value;

  void increment() {
    _value++;
  }
}

// 同じファイル内なら _value にアクセスできる
void resetCounter(Counter counter) {
  counter._value = 0;
}
```

```dart
// lib/main.dart
import 'package:my_app/counter.dart';

void main() {
  final counter = Counter();
  counter.increment();
  print(counter.value);
  // print(counter._value); // コンパイルエラー: 別ファイルからは見えない
}
```

第40章の `MyApp` と `_MyAppState` で、`MyApp` の `createState` が `_MyAppState()` を作れるのも、この2つのクラスが同じファイルに書かれているからです。
クラスを別のファイルへ移すときは、外から使うクラスやメソッドに `_` が付いていないかを確認します。

## 名前が衝突したときの対処

複数のファイルやパッケージを読み込んだとき、同じ名前のクラスや関数が含まれているとコンパイルエラーになります。
たとえば、自分で `Dialog` というクラスを作った場合、`package:flutter/material.dart` にも `Dialog` があるため、どちらを指しているのか判別できません。

このような衝突を避ける方法が3つあります。

1つ目は `as` で別名（プレフィックス）を付ける方法です。
読み込んだ側の名前を `別名.名前` の形で呼び分けます。

```dart
import 'package:flutter/material.dart';
import 'package:my_app/widgets/dialog.dart' as custom;

void example() {
  const customDialog = custom.Dialog();
  print(customDialog);
}
```

2つ目は `show` で、必要な名前だけを取り込む方法です。

```dart
import 'dart:math' show Random;

void main() {
  print(Random().nextInt(10));
  // print(pi); // コンパイルエラー: show に含まれていない
}
```

3つ目は `hide` で、衝突する名前だけを除外する方法です。

```dart
import 'package:flutter/material.dart' hide Dialog;
import 'package:my_app/widgets/dialog.dart';
```

どちらの定義を使っているかを明確にしたいときは `as`、特定の1つだけが必要なら `show`、1つだけ避けたいなら `hide` を選びます。

## exportで複数のファイルをまとめる

画面やデータ用のファイルが増えてくると、使う側の先頭に何行もの `import` が並ぶことがあります。

```dart
import 'package:my_app/screens/home_screen.dart';
import 'package:my_app/screens/detail_screen.dart';
import 'package:my_app/screens/setting_screen.dart';
```

関連するファイルを1つにまとめるファイルを作り、`export` で再公開すると、使う側の記述を減らせます。
このようなまとめ用のファイルをバレルファイルと呼びます。

```dart
// lib/screens/screens.dart
export 'home_screen.dart';
export 'detail_screen.dart';
export 'setting_screen.dart';
```

使う側では、この1ファイルだけを `import` すれば3つの画面をすべて使えます。

```dart
// lib/main.dart
import 'package:my_app/screens/screens.dart';
```

普段使っている `package:flutter/material.dart` も、同じ仕組みで多数のWidgetファイルを `export` して1つにまとめています。
そのため、`Text` も `Scaffold` も `ElevatedButton` も、1行の `import` だけで使えるのです。

ただし、アプリ内のすべてのファイルを1つのバレルファイルにまとめると、どのファイルが何に依存しているのか分かりにくくなります。
`screens` や `models` のように、役割がまとまったフォルダ単位で必要なときだけ使うのが無難です。
