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

collectを利用する場合は型を明示的に与える。さまざまなコレクションを作ることができるので。
配列と同様にスライスメソッドが使える。
```RUST
let mut palindrom = vec!["a man", "a plan", "a canal", "panama"];
palindrom.resverse();
assert_eq!(palindrom, vec!["panama", "a canal", "a plan", "a man"]);
```
Vec<t>は３つの要素を持ち、ヒープ上のポインタ、バッファに保持できる容量、現在保持している要素数。
最大容量を超えると、新たにヒープを確保してデータを移動させる。これを避けるために、最大値を予め
指定すると良い。これには、Vec::newではなく、Vec::with_capacityを使う。

```RUST
let mut v = Vec::with_capacity(2);
assert_eq!(v.len(),0);
assert_eq!(v.capacity(),2);

v.push(1);
v.push(2);
assert_eq!(v.len(),2);
assert_eq!(capacity(),2);

v.push(3);
assert_eq!(v.len(), 3);
// Typically prints "capacity is now 4":
println!("capacity is now {}", v.capacity());
```

ベクタは任意の場所に要素を挿入したり、削除したりすることができるが、メモリ上でのデータの移動が発生する。

```RUST
let mut v = vec![10,20,30,40,50];

// Make the element at index 3 be 35
v.insert(3,35);
assert_eq!(v, [10,20,30,35,40,50]);
// Remove the element at index 1
v.remove(1);
assert_eq!(v,[10,30,35,40,50]);
```

popメソッドはベクタの最後の要素を削除して返す。
正確にはVec<T>に対するpopはOption<T>を返す。つまり、空であればNoneを、そうでなければSome(v)を返す。

```RUST
let mut v = vec!["Snow Puff", "Glass Gem"];
assert_eq!(v.pop(),Some("Glass Gem"));
assert_eq!(v.pop(),Some("Snow Puff"));
assert_eq!(v.pop(),None);
```

ベクタに対するfor文
```RUST
//Get our command-line arguments as a vector of Strings.
let languages: Vec<String> = std::env::args().skip(1).collect();
for l in languages {
  println!("{}:{}",l,
   if l.len() %2 == 0 {
     "functional"
   } else {
     "imperative"
   });
}
```
* スライス
スライスは任意の長さとなり、直接変数に格納したり関数の引数とならない。
スライスの参照はファットポインタ（スライスの最初の要素を指すポインタ）と要素数となる

```RUST
let v: Vec<f64> = vec![0.0, 0.707, 1.0,  0.707];
let a: [f64;4]  =     [0.0, -0.707, 1.0, -0.707];

let sv:&[f64] = &v;
let sa:&[f64] = &a;
```
関数の引数としてスライスへの参照を利用すると、配列とvectorの両方に対応することができる。
これは、スライスの参照は所有権の無い型へのメモリ上の連続したデータ列を示すものであるため。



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


