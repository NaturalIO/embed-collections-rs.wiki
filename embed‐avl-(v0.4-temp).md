## benchmark setting

platform: intel i7-8550U, rust 1.97.

Measured in million ops for different size of dataset

```
#[derive(Default)]
struct IntAvlNode {
    pub value: u32,
    pub node: UnsafeCell<AvlNode<Self, ()>>,
}

unsafe impl Send for IntAvlNode {}

impl fmt::Debug for IntAvlNode {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{} {:#?}", self.value, self.node)
    }
}

unsafe impl AvlItem<()> for IntAvlNode {
    #[inline]
    fn get_node(&self) -> &mut AvlNode<Self, ()> {
        unsafe { &mut *self.node.get() }
    }
}

impl Borrow<u32> for IntAvlNode {
    #[inline]
    fn borrow(&self) -> &u32 {
        &self.value
    }
}
impl_ord_with_borrow!(IntAvlNode, u32);
```
## Previous cases

insert_seq|avl(box)
-|-
1k|15.646
10k|10.839
1m|6.2449


insert_bulk|avl(box)|avl(arc)
-|-|-
1k|26.597|21.060
10k|18.406|15.211
1m|10.636|8.6444

"inster_bulk" case is using Entry::append_unchecked recipe, skip the redundant descend from root compared to "insert_seq" case.

(Arc is slightly slower due to the drop cost, the rest of benchmarks are the same (skip the record))

insert_rand|avl(box)
-|-
1k|11.669
10k|5.7169
1M|0.78

get_seq|avl(box)
-|-
1k|24.170
10k|15.64
1M|6.354

get_rand|avl(box)
-|-
1k|23.083
10k|11.252
1M|1.4423

## Optimized cases


remove_rand|avl(box) before|avl(box) after
-|-|-
1k|11.322|12.342
10k|7.5824|7.8016
1M|1.2881|1.2920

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

We can see that the old `post_order` drop is slower than the new `into_iter`, so we decided to reuse into_iter for drop. (possibly better cache coherence)
