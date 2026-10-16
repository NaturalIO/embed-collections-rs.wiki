**benchmark**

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

insert_bulk|avl(box)|avl(arc)
-|-|-
1k|26.597|21.060
10k|18.406|15.211
1m|10.636|8.6444

insert_seq|avl(box)|avl(arc)
-|-|-
1k|26.843|18.870
10k|17.604|13.704
1m|8.9371|7.3287

insert_rand|avl(box)|avl(arc)
-|-|-
1k|12.800|9.5397
10k|6.2225|5.651
1M|0.78|0.732

get_seq|avl(box)|avl(arc)
-|-|-
1k|24.170|23.320
10k|15.64|14.983
1M|6.354|6.051

get_rand|avl(box)|avl(arc)
-|-|-
1k|23.083|23.466
10k|11.252|10.806
1M|1.4423|1.2712

remove_rand|avl(box)|avl(arc)
-|-|-
1k|11.322|10.997
10k|7.5824|7.0971
1M|1.2881|1.128

iter|avl(box)|avl(arc)
-|-|-
1k|240.88|215.42
10k|78.701|68.385
1M|6.7411|6.5869