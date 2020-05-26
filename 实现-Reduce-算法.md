Reduce & Scan 都是经典的并行算法。在 tensorflow.js 中也有基于 WebGL 和 WebGPU 后端[不同的实现](https://github.com/tensorflow/tfjs/blob/master/tfjs-backend-webgpu/src/kernels/reduce_webgpu.ts#L63-L83)。

本文将参考「DirectCompute Optimizations and Best Practices」[🔗](http://on-demand.gputechconf.com/gtc/2010/presentations/S12312-DirectCompute-Pre-Conference-Tutorial.pdf)，从一个基础的 Reduce 求和实现出发，逐步改进算法。

相比之前简单向量加法的例子，在本文中开发者也将接触到一些新的概念和语法：
* GPU 编程模型中线程组的概念
* 如何使用 TS 装饰器语法 `@shared` 声明线程组内共享变量
* 如何使用 `barrier` 进行线程间共享内存同步

⚠️ 由于 WebGL 的 Compute Shader 实现完全不同（不支持所以采用 VS/FS 模拟），因此本文中的改进版本仅针对 WebGPU 生效。

## 算法背景

首先来看 Reduce 的定义：给一组数据，一个满足结合律的二元操作符 ⊕（我们的例子中为加法），那么 Reduce 可以表示为：
![image](https://user-images.githubusercontent.com/3608471/82658262-44e37080-9c59-11ea-8717-48d0b9fd3ddb.png)

不难发现这里是可以线程级并行的，例如下图中我们安排 16 个线程处理一个长度为 16 的数组，最终由 0 号线程将最终结果输出到共享内存的第一个元素中。

![image](https://user-images.githubusercontent.com/3608471/82658629-e8348580-9c59-11ea-860d-76b6f8f6bfc3.png)

## 线程组

![image](https://user-images.githubusercontent.com/3608471/82658203-2aa99280-9c59-11ea-9cfa-1ca649811db7.png)

## 共享内存

在算法实现过程中，同一个线程组内的线程有可能需要共享数据。此时我们就需要使用共享变量和同步机制。通常在同一个线程组内访问共享变量效率都会优于直接访问全局变量，因此我们可以在真正处理数据之前先完成内存拷贝工作，我们在下一节中将看到具体用法。

![image](https://user-images.githubusercontent.com/3608471/82658122-0fd71e00-9c59-11ea-9a76-758df0f4ffd1.png)

## 基础版本

有了以上的预备知识，我们可以着手实现一版基础算法了：
1. 从全局内存( gData )中将数据装载到共享内存( sData )内。
2. 进行同步( barrier )，确保对于线程组内的所有线程，共享内存数据都是最新的。
3. 在共享内存中进行累加，每个线程完成后都需要进行同步。
4. 最后所有线程计算完成后，在第一个线程中把共享内存中第一个元素写入全局输出内存中。
```typescript
import { workGroupSize, workGroupID, localInvocationID } from 'g-webgpu';

@numthreads(1024, 1, 1)
class Reduce {
  @in
  gData: float[];

  @out(10240)
  oData: float[];

  @shared(1024)
  sData: float[];

  @main
  compute() {
    const tid = localInvocationID.x;
    const i = workGroupID.x * workGroupSize.x + localInvocationID.x;

    this.sData[tid] = this.gData[i];
    barrier();

    for (let s = 1; s < workGroupSize.x; s*=2) {
      if (tid % (s * 2) == 0) {
        this.sData[tid] += this.sData[tid + s];
      }
      barrier();
    }
    if (tid == 0) {
      this.oData[workGroupID.x] = this.sData[0];
    }
  }
}
```

这里 `@shared` 即装饰器的用法，将被编译成：
```
@shared
const sData: float[THREAD_NUM];
// -> WebGPU GLSL 4.5
shared float[THREAD_NUM] sData;
```

## [WIP]改进 2.0

以上的实现存在两个明显的问题：
1. 取模运算很慢
2. warp divergence 很低，即大部分线程都闲置了

![image](https://user-images.githubusercontent.com/3608471/82659818-e2d83a80-9c5b-11ea-9f82-24fda9772840.png)

```typescript
import { workGroupSize, workGroupID, localInvocationID } from 'g-webgpu';

@numthreads(1024, 1, 1)
class Reduce {
  @in
  gData: float[];

  @out(10240)
  oData: float[];

  @shared(1024)
  sData: float[];

  @main
  compute() {
    const tid = localInvocationID.x;
    const i = workGroupID.x * workGroupSize.x + localInvocationID.x;

    this.sData[tid] = this.gData[i];
    barrier();

    for (let s = 1; s < workGroupSize.x; s*=2) {
      const index = 2 * s * tid;
      if (index < workGroupSize.x) {
        this.sData[index] += this.sData[index + s];
      }
      barrier();
    }
    if (tid == 0) {
      this.oData[workGroupID.x] = this.sData[0];
    }
  }
}
```

## 参考资料

* 「DirectCompute Optimizations and Best Practices」[🔗](http://on-demand.gputechconf.com/gtc/2010/presentations/S12312-DirectCompute-Pre-Conference-Tutorial.pdf)
* 「Nvidia Reduce & Scan」[🔗](https://moderngpu.github.io/scan.html)
* 「Compute Shader 中的 Parallel Reduction 和 Parallel Scan」[🔗](https://zhuanlan.zhihu.com/p/113532940)