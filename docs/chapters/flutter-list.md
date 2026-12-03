第36章で学んだ `Column` にたくさんのWidgetを並べると、画面の高さを超えた部分ではみ出しのエラーになります。
スクロールできる一覧を作るときは `ListView` を使い、格子状に並べるときは `GridView` を使います。

## ListViewでスクロールする一覧を作る

`ListView` は、中身が画面に収まりきらないときに自動でスクロールできるWidgetです。
`Column` と同じく、`children` にWidgetのリストを渡します。

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('ListViewの例')),
        body: ListView(
          children: [
            Container(height: 150, color: Colors.amber, child: const Text('1番目')),
            Container(height: 150, color: Colors.green, child: const Text('2番目')),
            Container(height: 150, color: Colors.blue, child: const Text('3番目')),
            Container(height: 150, color: Colors.orange, child: const Text('4番目')),
            Container(height: 150, color: Colors.purple, child: const Text('5番目')),
            Container(height: 150, color: Colors.teal, child: const Text('6番目')),
          ],
        ),
      ),
    );
  }
}
```

実行すると、上下にドラッグしてすべての項目を見られます。
`scrollDirection: Axis.horizontal` を指定すれば、横方向にスクロールする一覧も作れます。

項目の数が少なく画面に収まる配置なら `Column`、スクロールして一覧を見せたいときは `ListView` を使い分けます。
画面全体を丸ごとスクロールさせる `SingleChildScrollView` については、発展の第55章で説明します。

## ListTileとCardで項目を整える

一覧の1行分を作るには、`ListTile` が便利です。
左側のアイコン、見出し、補足文、右側のアイコン、タップ時の処理を引数でまとめて指定できます。

| 引数 | 役割 |
| --- | --- |
| `leading` | 左端に置くアイコンや画像 |
| `title` | 中心となる見出し |
| `subtitle` | 見出しの下に表示する補足文 |
| `trailing` | 右端に置くアイコンや補助表示 |
| `onTap` | 行がタップされたときに実行する関数 |

さらに `Card` で囲むと、角丸の枠と影が付いたカード風の見た目になります。

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('ListTileとCard')),
        body: ListView(
          padding: const EdgeInsets.all(8),
          children: [
            Card(
              child: ListTile(
                leading: const Icon(Icons.book),
                title: const Text('モバイルプログラミング'),
                subtitle: const Text('火曜2限'),
                trailing: const Icon(Icons.chevron_right),
                onTap: () {
                  print('モバイルプログラミングがタップされました');
                },
              ),
            ),
            Card(
              child: ListTile(
                leading: const Icon(Icons.computer),
                title: const Text('データベース概論'),
                subtitle: const Text('木曜3限'),
                trailing: const Icon(Icons.chevron_right),
                onTap: () {
                  print('データベース概論がタップされました');
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

`Card` を使わずに項目の間へ細い区切り線を引きたいときは、`Divider` を挟みます。

## ListView.builderで大量のデータを表示する

`ListView(children: [...])` は、画面の外にある項目も含めて、最初にすべてのWidgetを一気に作ります。
項目が10個程度なら問題ありませんが、数百件や数千件のデータになると動作が重くなります。

データから一覧を作るときは、名前付きコンストラクタの `ListView.builder` を使います。
画面に見えている範囲とその前後だけが必要に応じて作られるため、件数が多くても軽く動きます。

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    final List<String> items = [
      for (int i = 1; i <= 50; i++) '項目 $i',
    ];

    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('ListView.builder')),
        body: ListView.builder(
          itemCount: items.length,
          itemBuilder: (context, index) {
            return ListTile(
              leading: const Icon(Icons.label),
              title: Text(items[index]),
              onTap: () {
                print('${items[index]} がタップされました');
              },
            );
          },
        ),
      ),
    );
  }
}
```

`itemCount` に件数を、`itemBuilder` に各行のWidgetを返す関数を渡します。
第2引数の `index` には0から始まる番号が渡されるので、`items[index]` で対応するデータを取り出します。
`itemCount` を省略すると無限にスクロールできる一覧になり、`items[index]` で範囲外エラーが起きるので忘れずに指定してください。

行と行の間に区切り線を入れたいときは、`ListView.separated` を使うと `separatorBuilder: (context, index) => const Divider()` のように簡潔に書けます。

## GridViewで格子状に並べる

写真の一覧や商品カタログのように、項目を縦横の格子状に並べたいときは `GridView` を使います。
列の数を指定して手軽に並べるには `GridView.count` を使います。

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('GridViewの例')),
        body: GridView.count(
          crossAxisCount: 2,
          padding: const EdgeInsets.all(12),
          mainAxisSpacing: 12,
          crossAxisSpacing: 12,
          children: [
            Container(color: Colors.amber, child: const Center(child: Text('1'))),
            Container(color: Colors.green, child: const Center(child: Text('2'))),
            Container(color: Colors.blue, child: const Center(child: Text('3'))),
            Container(color: Colors.orange, child: const Center(child: Text('4'))),
          ],
        ),
      ),
    );
  }
}
```

| 引数 | 役割 |
| --- | --- |
| `crossAxisCount` | 横に並べる列の数 |
| `mainAxisSpacing` | 縦方向の項目の間隔 |
| `crossAxisSpacing` | 横方向の項目の間隔 |
| `childAspectRatio` | 各マスの横と縦の比率（デフォルトは1.0の正方形） |

データが多いときは、`ListView.builder` と同じ考え方で `GridView.builder` を使います。
`gridDelegate` に `SliverGridDelegateWithFixedCrossAxisCount` を渡して列数や間隔を指定します。

```dart
GridView.builder(
  padding: const EdgeInsets.all(12),
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 3,
    mainAxisSpacing: 8,
    crossAxisSpacing: 8,
  ),
  itemCount: 30,
  itemBuilder: (context, index) {
    return Card(
      child: Center(child: Text('${index + 1}')),
    );
  },
)
```

## RefreshIndicatorで引っ張って更新する

一覧を一番上から下に引っ張って最新の内容を読み直す操作は、多くのスマートフォンアプリで使われています。
`ListView` を `RefreshIndicator` で囲むと、この操作を簡単に追加できます。

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    final List<String> items = [
      for (int i = 1; i <= 20; i++) 'ニュース $i',
    ];

    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('引っ張って更新')),
        body: RefreshIndicator(
          onRefresh: () async {
            await Future.delayed(const Duration(seconds: 1));
            print('データを更新しました');
          },
          child: ListView.builder(
            physics: const AlwaysScrollableScrollPhysics(),
            itemCount: items.length,
            itemBuilder: (context, index) {
              return ListTile(title: Text(items[index]));
            },
          ),
        ),
      ),
    );
  }
}
```

`onRefresh` には、更新が終わるまで待つ非同期の関数を渡します。
処理が終わるまで上部に回転するアイコンが表示され、終わると自動で消えます。
ここでは1秒待って `print` を出力するだけですが、第5部の `setState` や第7部の非同期処理と組み合わせると、Web APIから最新のデータを取得して一覧を書き換えられます。

`ListView.builder` に `physics: const AlwaysScrollableScrollPhysics()` を指定しているのは、項目が少なくて画面に収まっているときでも下に引っ張れるようにするためです。
これを省くと、項目が少ない状態で更新の操作が反応しなくなります。
