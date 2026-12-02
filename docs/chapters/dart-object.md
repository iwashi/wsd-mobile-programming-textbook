第21章で、クラスから作られた実体をオブジェクトと呼ぶと学びました。
実はDartでは、自分で作ったクラスの実体だけでなく、数値、文字列、`bool`、リスト、マップ、関数、さらには `null` まで、変数に入れられる値はすべてオブジェクトです。
これまで第2部と第3部で使ってきた書き方の理由が、この仕組みで1つにつながります。

## 数値や文字列もオブジェクト

第9章の `value.toString()` や第10章の `text.length`、第16章の `todoList.add(...)` のように、数値や文字列、リストにもドット記法でメソッドやプロパティを使ってきました。
これらが使えるのは、数値や文字列もクラスから作られたオブジェクトだからです。

変数に入れず、値そのものに対してもドット記法でメソッドやプロパティを呼び出せます。
DartPadで試してみましょう。

```dart
void main() {
  print(42.isEven);
  print(42.toString());
  print('hello'.toUpperCase());
  print(true.toString());
  print([1, 2, 3].length);
}
```

```text
true
42
HELLO
true
3
```

プログラミング言語によっては、数値や真偽値だけはオブジェクトではない特別な値（プリミティブ型）として区別されることがあります。
Dartにはその区別がなく、どの値もオブジェクトとして同じルールで扱えます。

## すべてのクラスの親であるObject

第25章で、既存のクラスを基にして新しいクラスを作る継承を学びました。
`extends` を書かずに定義したクラスも、実は自動的に `Object` というクラスを継承しています。

`int`、`double`、`String`、`bool`、`List`、`Map`、第28章で学んだ関数（`Function`）、そして自分で定義したクラスまで、`Null` を除くすべてのクラスは `Object` を親に持ちます。
そのため、どの値も `Object` 型の変数に入れられます。

`null` も `Null` クラスのオブジェクトですが、第27章のnull安全の仕組みにより、`Object` 型には入れられません。
`null` を含むあらゆる値を扱いたいときは、`Object?` 型を使います。

```dart
void greet() {
  print('こんにちは');
}

class Dog {}

void main() {
  Object a = 42;
  Object b = 'Dart';
  Object c = true;
  Object d = greet;
  Object e = Dog();
  Object? f = null;

  print(a.runtimeType);
  print(b.runtimeType);
  print(c.runtimeType);
  print(d is Function);
  print(e.runtimeType);
  print(f.runtimeType);
}
```

```text
int
String
bool
true
Dog
Null
```

`is` は、左側の値が右側の型であるかどうかを `bool` で返す演算子です。
`Object` 型や `Object?` 型の変数に入れたあとでも、値そのものは元の型を保っています。

`print` に数値でも文字列でもリストでも `null` でもそのまま渡せたのは、`print` の引数の型が `Object?` だからです。
すべての値がオブジェクトであることで、どのような値でも受け取れる関数を1つの仕組みで書けます。

## Objectから引き継ぐ機能

すべてのクラスが `Object` を継承しているので、どのオブジェクトも `Object` が持つ共通の機能を引き継いでいます。
代表的なものは次のとおりです。

- `toString()`：オブジェクトを文字列に変換するメソッド
- `==`：2つのオブジェクトが等しいかどうかを比較する演算子
- `runtimeType`：第11章で使った、実行時の型を返すgetter
- `hashCode`：オブジェクトを識別するための整数値（マップのキー検索などで使われます）

`print(pochi)` のようにオブジェクトを `print` に渡すと、内部で `toString()` が呼ばれます。
自分で作ったクラスでは、`Object` から引き継いだ標準の `toString()` がそのまま使われるため、`Instance of 'Dog'` と表示されます。

第25章のオーバーライドを使って `toString()` を書き換えると、`print` や文字列補間での表示をわかりやすくできます。

```dart
class Dog {
  String name;
  int age;

  Dog(this.name, this.age);

  @override
  String toString() {
    return 'Dog(name: $name, age: $age)';
  }
}

void main() {
  Dog pochi = Dog('ポチ', 3);
  print(pochi);
  print('飼っている犬: $pochi');
}
```

```text
Dog(name: ポチ, age: 3)
飼っている犬: Dog(name: ポチ, age: 3)
```

数値や文字列、リストを `print` したときに中身が見やすく表示されていたのは、それぞれのクラスが `toString()` をオーバーライドしているからです。

`==` も同じ仕組みです。
第21章で、`Dog` のオブジェクトどうしを `==` で比べると別物として `false` になる一方、`'apple' == 'apple'` や `10 == 10` は中身が同じなら `true` になると確認しました。
`Object` の標準の `==` は同じオブジェクトかどうかを比べますが、`int` や `String` は値が等しいかどうかを比べるように `==` をオーバーライドしています。

「すべての値がオブジェクトである」というDartの設計は、第4部から学ぶFlutterで画面の部品をすべてWidgetというオブジェクトとして組み立てる考え方にもつながっています。

これでDartの文法の学習は一区切りです。
第30章からはFlutterでアプリを作りながら、必要な文法を追加で学びます。

::: tip 第3部のまとめ
- 関数は処理に名前を付けてまとめたもので、1つの仕事に絞ると読みやすくなります。
- 変数はできるだけ狭いスコープで宣言します。
- 名前付き引数は `{ }` で定義し、必須にするときは `required` を付けます。
- クラスは設計図で、フィールドで属性を、メソッドで行動を表します。
- `_` で始まる名前はファイルの外から使えません。
- 継承は `extends` で親クラスの機能を引き継ぎ、メソッドの書き換えには `@override` を付けます。
- 想定できる例外は `try-catch` で受け止め、`Error` はコードを直します。
- `null` かもしれない値は `?` 付きで扱い、`if` や `?.`、`??` などで安全に処理します。
- 関数は値として変数に入れたり引数に渡したりでき、無名関数やアロー関数で短く書けます。
- Dartでは数値や文字列、関数、`null` を含むすべての値がオブジェクトで、`Null` 以外のクラスは `Object` を継承しています。
:::
