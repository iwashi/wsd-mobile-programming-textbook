第18章で学んだ関数を、値として扱います。
`onPressed` に関数を渡せるのも、この仕組みがあるからです。

## 関数を変数に入れる

Dartの関数は、数値や文字列と同じ値です。
変数に入れて、その変数から呼び出せます。

```dart
int twice(int x) {
  return x * 2;
}

void main() {
  int Function(int) calculate = twice;
  print(calculate(3));
}
```

```text
6
```

`int Function(int)` は、「`int` を受け取って `int` を返す関数」を表す型です。
`twice` に丸括弧を付けていない点に注意してください。
`twice` は関数そのもの、`twice(3)` は関数を呼び出した結果です。

## 関数を引数に渡す

関数を受け取る関数を、高階関数と呼びます。
次の `repeat` は、何回繰り返すかと、毎回何をするかを受け取ります。

```dart
void repeat(int times, void Function(int) action) {
  for (int i = 0; i < times; i++) {
    action(i);
  }
}

void showNumber(int number) {
  print('$number番目');
}

void main() {
  repeat(2, showNumber);
}
```

```text
0番目
1番目
```

Flutterの `onPressed` も同じ形です。
引数がなく戻り値もない関数を受け取ります。
Flutterでは、この型に `VoidCallback` という別名が付いています。

## 無名関数とアロー関数

一度しか使わない関数は、名前を付けずにその場で書けます。
これを無名関数と呼びます。
`setState` や `onPressed` に渡してきた `() { ... }` が無名関数です。

処理が1つの式だけなら、`=>` を使って短く書けます。
`=> 式` は `{ return 式; }` と同じ意味で、このように書いた関数をアロー関数と呼びます。
`createState() => _MyAppState()` もこの書き方です。

```dart
void repeat(int times, void Function(int) action) {
  for (int i = 0; i < times; i++) {
    action(i);
  }
}

int twice(int x) => x * 2;

void main() {
  repeat(2, (number) {
    print('$number番目');
  });

  repeat(2, (number) => print(twice(number)));
}
```

```text
0番目
1番目
0
2
```

無名関数の引数の型は、渡す先の型から推論されるので省略できます。
