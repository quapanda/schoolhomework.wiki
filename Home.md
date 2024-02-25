# よろずホームワーク

## RUST

### 値の列を作る３つの手段

***

### 1.1 型  **[T;n]** 配列
T型のn値の配列、**[T;n]** と表現し、サイズはコンパイル時に決定する。追加や削除はできない。
初期化を伴うバッファの作成として、**[0u8;1024]** では、0でクリアした1KBのバッファとなる。

角括弧なに一連の値を書く
```RUST
  let lazy_caterer: [u32;6] = [1,2,4,7,11,16];
  assert_eq!([lazy_caterer[3],7);
```

同じ値の長い列を書く
```RUST
  let mut sieve = [true;1000];
  for i in 2..100 {
    if sieve[i] {
      let mut j = j*i;
      while j < 10000 {
        siveve[j] = false;
        j += i;
      }
    }
  }
```


* 型**Vec<T>** ベクタ

動的に確保される伸長可能なT型の値の列。要素はヒープ上にとる。

vec!マクロを利用すると配列リテラルと同様な処理ができる。

```RUST
let mut primes = vec![2,3,5,7];
assert_eq!(primes.iter().product::<u32>(), 210);
```

要素の動的な追加
```RUST
primes.push(11);
primes.push(13);
assert_eq!(primes.iter().product::<i32>(), 30030);
```

配列リテラルと同様に繰り返す値と数を指定してvectorを作る
```RUST
fn new_pixel_buffer(raw: usize, cols* usize) -> Vec<u8> {
  vec![0; rows*cols]
}
```

vec!マクロはVec::newで空のベクトルを作ってから要素を追加することと等価
```RUST
let mut pal = Vec::new();
pal.push("step");
pal.push("on");
pal.push("no");
pal.push("pets");
assert_eq!(pal, vec!["step","on","no","pets"]);
```

イテレータが生成する値からvectorを作る
```RUST
let v: Vec<i32> = (0..5).collect();
assert_eq!(v, [0,1,2,3,4]);
```



* **型&[T]**  or **&mut[T]** スライス
Tの共有スライス、配列やベクタの一部の連続した要素への参照。**&mut[T]** は参照変更可能だが、スレッド間の共有はできない。

ベアメタルを対象とした開発

```RUST
#![no_std]
#![no_main]

use panic_halt as _;
use support::*;

#[entry]
fn main()-> : {
  loop {
    ...
  }
}
```


