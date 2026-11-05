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
# Benchmark result

insert_bulk|avl(box) before|avl(box) after
-|-|-
1K|26.597|30.438
10K|18.406|22.624
1m|10.636|14.468

"inster_bulk" case is using Entry::append_unchecked recipe, skip the redundant descend from root compared to "insert_seq" case.

insert_seq|avl(box) before |after
-|-|-
1K|15.646|17.832
10K|10.839|12.546
1m|6.2449|6.3788

insert_rand|avl(box) before|after
-|-|-
1K|11.669|14.011
10K|5.7169|7.4380
1M|0.78|0.824

remove_seq|(box) before|after
-|-|-
1k|35.953|34.003
10K|29.290|30.056
1M|17.734|15.003

remove_rand|avl(box) before|avl(box) after
-|-|-
1K|11.322|12.690
10K|7.5824|7.9790
1M|1.2881|1.2920

get_seq|avl(box) before|after
-|-|-
1K|24.170|83.926
10K|15.64|48.418
1M|6.354|13.451

get_rand|avl(box) before|after
-|-|-
1K|23.083|49.385
10K|11.252|21.039
1M|1.4423|2.3829

iter|avl(box)
-|-
1K|240.88
10K|78.701
1M|6.7411

into_iter|avl(box) before|after
-|-|-
1K|59.382|59.779
10K|43.706|45.956
1M|7.358|6.7045
6.7045

# Conclusion
The speed of insert_rand / get_seq / get_rand is improved due to optimize of match.
Remove is slightly better due to packing parent direction with parent pointer.
Struct size is smaller, but performance improvement is not obvious.

