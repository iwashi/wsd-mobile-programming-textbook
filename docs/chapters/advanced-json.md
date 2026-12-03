この章は発展の内容で、講義動画では扱いません。

第52章では、Web APIから取得したJSONを `jsonDecode` でマップにして値を取り出しました。
この章では、JSONを自作のクラス（モデルクラス）に変換して型安全に扱う方法と、モデルクラスをJSONに戻して保存や送信に使う方法を学びます。

## マップのまま扱う問題

第52章では、次のようにマップのキーを文字列で書いて値を取り出しました。

```dart
var resJson = jsonDecode(response.data);
String pref = resJson['results'][0]['address1'];
```

短いサンプルでは手軽ですが、アプリが大きくなるといくつかの問題が出てきます。

- キーの名前を `'adress1'` と書き間違えても、コンパイルエラーにならず実行時まで気付けません。
- `jsonDecode` の結果の型は `dynamic` なので、エディタの入力補完が効かず、どんな項目があるかコードから読み取りにくくなります。
- 数値だと思って取り出した項目が実は文字列だった、といった型の取り違えも実行時エラーになります。

そこで、扱うデータの形をクラスとして定義し、JSONを受け取った直後にそのクラスのオブジェクトへ変換します。
このようにデータの形を表すクラスを、モデルクラスと呼びます。

## factoryコンストラクタ

モデルクラスをJSONから作るときによく使われるのが、`factory` コンストラクタです。
第23章で学んだ通常のコンストラクタは、そのクラスの新しいオブジェクトをそのまま作りますが、`factory` を付けたコンストラクタは、中で変換や判定を行ってから `return` でオブジェクトを返します。

```dart
class User {
  final String name;
  final int age;

  const User({required this.name, required this.age});

  factory User.fromMap(Map<String, dynamic> map) {
    return User(
      name: map['name'] as String,
      age: map['age'] as int,
    );
  }
}
```

`as String` や `as int` は、値がその型であることを明示するキャストという書き方です。
マップの値は `dynamic` なので、想定する型へ変換してフィールドに渡しています。
想定と異なる型が入っていた場合は、ここで実行時エラー（`TypeError`）になるため、問題のある箇所をすぐに見つけられます。

`factory` コンストラクタは、毎回新しいオブジェクトを作る代わりに既存のオブジェクトを返すような使い方もできます。
名前付きコンストラクタと組み合わせた `クラス名.fromJson` という形が、DartやFlutterでは広く使われています。

## JSONからモデルクラスを作る

第52章で使ったzipcloudのレスポンスを表す `Address` クラスを作ります。
DartPadでそのまま動かせます。

```dart
import 'dart:convert';

class Address {
  final String zipcode;
  final String pref;
  final String city;
  final String town;

  const Address({
    required this.zipcode,
    required this.pref,
    required this.city,
    required this.town,
  });

  factory Address.fromJson(Map<String, dynamic> json) {
    return Address(
      zipcode: json['zipcode'] as String,
      pref: json['address1'] as String,
      city: json['address2'] as String,
      town: json['address3'] as String,
    );
  }

  @override
  String toString() => '$zipcode $pref$city$town';
}

void main() {
  const String rawJson = '''
  {
    "message": null,
    "results": [
      {
        "address1": "埼玉県",
        "address2": "所沢市",
        "address3": "榎町",
        "zipcode": "3591104"
      }
    ],
    "status": 200
  }
  ''';

  final decoded = jsonDecode(rawJson) as Map<String, dynamic>;
  final results = decoded['results'] as List<dynamic>;
  final addresses = results
      .map((item) => Address.fromJson(item as Map<String, dynamic>))
      .toList();

  print(addresses[0].pref);
  print(addresses[0]);
}
```

```text
埼玉県
3591104 埼玉県所沢市榎町
```

一度 `List<Address>` に変換してしまえば、以降の処理では `addresses[0].pref` のようにフィールド名でアクセスできます。
書き間違えればコンパイルエラーになり、エディタの入力補完も効きます。

APIによっては、特定のキーが `null` になったり省略されたりすることがあります。
その場合は、第27章のnull安全と組み合わせて `json['address3'] as String? ?? ''` のように書くと、値がないときも安全に扱えます。
また、zipcloudで該当する郵便番号が見つからないときは `decoded['results']` が `null` になるので、実際には `decoded['results'] as List<dynamic>? ?? []` のように受け取ります。

## モデルクラスをJSONに変換する

データをWeb APIへ送信するときや、第53章の `shared_preferences` に自作クラスのデータを保存したいときは、反対にモデルクラスをJSONの文字列へ変換します。

クラスに `Map<String, dynamic>` を返す `toJson` メソッドを用意し、`dart:convert` の `jsonEncode` に渡します。

```dart
import 'dart:convert';

class Todo {
  final String title;
  final bool isDone;

  const Todo({required this.title, required this.isDone});

  factory Todo.fromJson(Map<String, dynamic> json) {
    return Todo(
      title: json['title'] as String,
      isDone: json['isDone'] as bool,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'title': title,
      'isDone': isDone,
    };
  }
}

void main() {
  final List<Todo> todos = [
    const Todo(title: 'テキストを読む', isDone: true),
    const Todo(title: 'アプリを動かす', isDone: false),
  ];

  // リストをJSON文字列に変換する
  final String encoded = jsonEncode(todos);
  print(encoded);

  // JSON文字列からリストを復元する
  final List<dynamic> decoded = jsonDecode(encoded) as List<dynamic>;
  final List<Todo> restored = decoded
      .map((item) => Todo.fromJson(item as Map<String, dynamic>))
      .toList();

  print(restored[0].title);
  print(restored[1].isDone);
}
```

```text
[{"title":"テキストを読む","isDone":true},{"title":"アプリを動かす","isDone":false}]
テキストを読む
false
```

`jsonEncode` は、渡されたオブジェクトやリストの要素に `toJson` メソッドがあれば自動で呼び出して変換してくれます。
そのため、`jsonEncode(todos)` だけで `List<Todo>` 全体を1つのJSON文字列にできます。

第53章で学んだ `shared_preferences` は `int` や `String` などの基本的な型しか直接保存できませんが、この方法を使えば `prefs.setString('todos', jsonEncode(todos))` のように自作クラスのリストも保存し、起動時に復元できます。

## 項目が増えたときの自動化

フィールドが数個のクラスなら `fromJson` と `toJson` を手で書くのが最も簡単です。
一方で、項目が数十個あるAPIレスポンスを手書きすると、キー名の打ち間違いやフィールド追加時の書き忘れが起きやすくなります。

実務のプロジェクトでは、`json_serializable` や `freezed` といったパッケージを使い、クラスの定義から `fromJson` と `toJson` のコードを自動生成する手法がよく使われます。
まずは手書きで仕組みを理解しておくと、自動生成されたコードを読むときやエラーを調べるときにも迷いません。
