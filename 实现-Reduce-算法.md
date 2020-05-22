Reduce & Scan 都是经典的并行算法。本文将参考 Mark Harris，从一个原始的 Reduce 求和实现出发，逐步改进算法。
在本文中开发者也将接触到一些新的概念和语法：
* 如何使用 TS 装饰器语法 `@shared` 声明线程组内共享变量
* 如何使用 `barrier` 进行内存同步

⚠️ 由于 WebGL 的 Compute Shader 实现完全不同，因此本文中的改进版本仅针对 WebGPU 生效。

## 算法背景

首先来看 Reduce 的定义：给一组数据，一个满足结合律的二元操作符⊕，那么reduce可以表示为：
![reduce](https://yuque.antfin.com/attachments/lark/0/2020/jpeg/158945/1590112811706-2f027010-051b-488b-9dad-2c1ec20659dc.jpeg)

## 基础版本
```typescript
const gData: float[];

export function compute(threadId: int) {
  @shared
  const sData: float[THREAD_NUM]; // 声明线程组共享变量

  sData[threadId] = gData[threadId]; // 拷贝全局变量中的内容到共享变量中
  barrier(); // 等待同步

  for (let s = 1; s < THREAD_NUM; s*=2) {
    if (threadId % (s * 2) == 0) {
      sData[threadId] += sData[threadId + s];
    }
    barrier();
  }
  if (threadId == 0) {
    gData[0] = sData[0];
  }
}
```

## 参考资料

