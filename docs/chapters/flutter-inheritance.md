前の章で書いた `MyApp` には、第25章で学んだクラスの継承とオーバーライドが使われています。
この章では、`StatelessWidget` を継承して自分のWidgetを作る仕組みを読み解きます。

## StatelessWidgetを読み直す

前の章のコードを、継承の視点で読み直します。

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const Text('Hello', textDirection: TextDirection.ltr);
  }
}
```

- `class MyApp extends StatelessWidget`：`StatelessWidget` を継承して `MyApp` を作ります。
- `const MyApp({super.key});`：コンストラクタです。名前付き引数 `key` を親クラスに渡します。決まり文句として覚えてかまいません。
- `@override Widget build(...)`：親クラスの `build` メソッドをオーバーライドして、このWidgetの見た目を定義します。

Flutterはこの `build` を呼び出して、画面に表示する内容を受け取ります。
