# 大纲 #


## 算法篇 ##

算法包括我们需要了解和掌握的 基础算法，这些都是 **O(n<sup>2</sup>)** 量级的算法。

1. [冒泡排序]()
2. [插入排序]()
3. [选择排序]()

以及对基础算法优化并进阶的算法，他们在时间复杂度上都进行了 **突破** 和 **改良**。并且思路上推陈出新,对我们的思维很有帮助,值得我们细细品尝。

4. [希尔排序]()
5. [归并排序]()
6. [快速排序](https://github.com/476139183/Structure-and-Algorithm/wiki/3.6-快速排序)
7. [线性排序]()
8. [堆排序]()


## 数据结构篇 ##

基础的数据结构，也是我们最常见和最容易掌握的。它们在逻辑结构上，都归于 线性结构。

> 从视点上我们可以分为逻辑结构和存储结构， 关于数据结构的细分，可以去《大话数据结构》中寻找答案

1. [数组]()
2. [链表]()

![](https://tva1.sinaimg.cn/large/007S8ZIlgy1ge784tsxscj30w20a876c.jpg)

进阶数据结构，更偏向于逻辑结构，但都是基于最基本的数据结构 **数组** 和 **链表** 实现的。其中 **队列**、**栈** 都是线性表结构，而 **树** 和 **图** 是非线性表结构。

3. [队列]()
4. [图]()
5. 

> 目前还在组织语言和构思。待续......


## 高级篇 ##



## 拓展篇 ##

## 学习导图 ##

下面是我在通过不断学习中，总结出的 **《学(无)习(耻)导(盗😂)图(徒)》**。 可以根据图中有的放矢的进行学习以及复习。

![](https://static001.geekbang.org/resource/image/54/48/54163f16e152f71b8f91d3fba652cf48.jpg)



```c []
struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2) {
    
  int k = 0;
  struct ListNode* l1Head = l1;
  struct ListNode* l2Head = l2;
  
  struct ListNode* temp = l1;
  
  while (l1Head) {
    
    int a1 = l1Head ? l1Head->val : 0;
    int a2 = l2Head ? l2Head->val : 0;
    int a = a1 + a2 + k;
    
    if (a >= 10) {
     k = 1;
     a = a%10;
    } else {
      k = 0;
    }
    
    l1Head->val = a;
    
    temp = l1Head;
    l1Head = temp->next;
   
    if (l2Head) {
      l2Head = l2Head->next;
    }
    
    if (l1Head == NULL  && l2Head != NULL){  
      (*temp).next = l2Head;
      l1Head = temp->next;
      l2Head = NULL;
    }
     
  }
  //! 溢出，则需要新建一个节点
  if (k > 0) {    
    struct ListNode* lastHead = (struct ListNode*)malloc(sizeof(struct ListNode));
    lastHead->next = NULL;
    lastHead->val = k;
    temp->next = lastHead;
  }
  return l1;
  
}
```

```swift []
class Solution {
    func addTwoNumbers(_ l1: ListNode?, _ l2: ListNode?) -> ListNode? {
      let head = ListNode(0)
      var preNode = head
      var carry = 0
      var l1 = l1
      var l2 = l2
      while l1 != nil || l2 != nil {
      
        var value = (l1?.val ?? 0) + (l2?.val ?? 0 ) + carry
        carry = 0
        if value >= 10 {
          value -= 10
          carry = 1
        }
        preNode.next = ListNode(value)
        preNode = preNode.next!
      
        if l1 != nil {
          l1 = l1!.next
        }
        if l2 != nil {
          l2 = l2!.next
        }
      }
    
      if carry != 0 {
        preNode.next = ListNode(carry)
        preNode = preNode.next!
      }

      return head.next
    }
}
```