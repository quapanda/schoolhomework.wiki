# よろずホームワーク

## RUST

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


