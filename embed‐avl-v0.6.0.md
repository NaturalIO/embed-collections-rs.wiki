## What's new

- Fix the benchmark cases by allowing duplicated values
- Fix build insertion case, which is wrong (actually using random data set)
- Add remove_by_ref_arc case

## Benchmark settings

platform: intel i7-8550U, rust 1.97.

Measured in million ops for different dataset sizes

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

impl_ord_with_borrow_and_addr!(IntAvlNode, u32);
```
## Benchmark result

insert_bulk|avl(box) before|avl(box) after
-|-|-
1K|26.597|30.438
10K|18.406|22.624
1m|10.636|14.468

"inster_bulk" case is using Entry::append_unchecked recipe, skip the redundant descend from root compared to "insert_seq" case.

remove_by_ref|avl(arc)
-|-
1K|23.178
10K|15.028
1M|2.6467

## Previous cases

insert_seq|avl(box) before|after
-|-|-
1K|17.832|15.160
10K|12.546|10.741
1m|6.3788|4.8168

(regression due to the change of cmp function)

insert_rand|avl(box) before| after
-|-|-
1K|14.011|12.404
10K|7.4380|6.9473
1M|0.824|0.8168

(regression due to the change of cmp function, and inserting duplicate nodes that previous ignore)

remove_seq_by_key|(box) before|after
-|-|-
1k|34.003|27.472
10K|30.056|19.371
1M|15.003|10.747

(remove_seq_by_key is the renamed from remove_seq in previous benchmark, probably regression due to cmp)

remove_rand_by_key|avl(box) before|avl(box) after
-|-|-
1K|12.690|15.998
10K|7.9790|9.9649
1M|1.2920|1.3074

(remove_rand_by_key is the renamed from remove_rand in previous benchmark, probably speed up due to cmp)


get_seq|avl(box)
-|-
1K|83.926
10K|48.418
1M|13.451

get_rand|avl(box)
-|-
1K|49.385
10K|21.039
1M|2.3829

iter|avl(box)
-|-
1K|240.88
10K|78.701
1M|6.7411

into_iter|avl(box)
-|-|-
1K|59.779
10K|45.956
1M|6.7045

