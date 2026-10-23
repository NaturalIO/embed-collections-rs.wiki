This bench is to compare with AvlTree, and assess the need to impl BTreeSet of our own.

```
#[derive(Default, Debug, PartialEq, PartialOrd, Ord, Eq)]
struct IntNode {
    pub value: u32,
}

impl Borrow<u32> for Box<IntNode> {
    #[inline]
    fn borrow(&self) -> &u32 {
        &self.value
    }
}

fn new_intnode_box(i: u32) -> Box<IntNode> {
    Box::new(IntNode { value: i})
}

```
## Result

insert_seq|std
-|-
1k|15.646
10k|10.839
1m|6.2449

insert_rand|std
-|-
1k|12.486
10k|7.0751
1M|0.949

get_seq|std
-|-
1k|
10k|15.64
1M|6.354

get_rand|avl(box)
-|-
1k|23.083
10k|11.252
1M|1.4423


remove_rand|avl(box)
-|-
1k|11.322
10k|7.5824
1M|1.2881

## Optimized cases

iter|avl(box)
-|-
1k|240.88
10k|78.701
1M|6.7411

drop|post_order_box(old)|into_iter_box
-|-|-
1k|55.999|59.382
10k|38.312|43.706
1M|5.8585|7.358