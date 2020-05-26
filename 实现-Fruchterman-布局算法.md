## 问题背景

[G6 DEMO](https://g6.antv.vision/zh/examples/net/furchtermanLayout#fruchtermanWebWorker)

尽管节点数目并不多（本例中为 200+），但每个节点需要和其他节点进行大量计算，并且需要进行一定次数的迭代才能达到稳定（本例中为 8000 次）。
因此性能主要在计算而非渲染上。

在本文中，我们将尝试把这部分节点位置计算放在 GPU 侧，渲染仍使用 G6 原有的 Canvas 2D/SVG 技术。

![image](https://user-images.githubusercontent.com/3608471/82887363-7a020280-9f7a-11ea-87c3-7a41591acc8e.png)

## 创建计算管线

每一个线程负责计算一个 Node 的位置。
```typescript
const compute = this.world.createComputePipeline({
  shader: gCode,
  dispatch: [numParticles, 1, 1], // 线程数等同节点数目
  maxIteration: MAX_ITERATION, // 8000 次迭代
  onCompleted: (finalParticleData) => {
    // 使用 g-canvas 渲染，数据中包含了最终的节点位置
  }
});
```

## 数据结构设计

详见 https://github.com/antvis/GWebGPUEngine/issues/1

## Shader 编写

如果不熟悉该布局算法，可以参考 G6 的[原版 TS 实现](https://github.com/antvis/G6/blob/master/src/layout/fruchterman.ts)。

![](https://user-images.githubusercontent.com/3608471/77870416-f4aceb00-7273-11ea-82ad-3b297bd136f1.png)

```typescript
import { globalInvocationID } from 'g-webgpu';

const SPEED_DIVISOR = 800;
const MAX_EDGE_PER_VERTEX;
const VERTEX_COUNT;

@numthreads(1, 1, 1)
class Fruchterman {
  @in @out
  u_Data: vec4[];

  @in
  u_K: float;

  @in
  u_K2: float;

  @in
  u_Gravity: float;

  @in
  u_Speed: float;

  @in
  u_MaxDisplace: float;

  @main
  compute() {
    const i = globalInvocationID.x;
    const currentNode = this.u_Data[i];
    let dx = 0, dy = 0;

    if (i > VERTEX_COUNT) {
      this.u_Data[i] = currentNode;
      return;
    }

    // repulsive
    for (let j = 0; j < VERTEX_COUNT; j++) {
      if (i != j + 1) {
        const nextNode = this.u_Data[j];
        const xDist = currentNode.r - nextNode.r;
        const yDist = currentNode.g - nextNode.g;
        const dist = sqrt(xDist * xDist + yDist * yDist) + 0.01;
        if (dist > 0.0) {
          const repulsiveF = this.u_K2 / dist;
          dx += xDist / dist * repulsiveF;
          dy += yDist / dist * repulsiveF;
        }
      }
    }

    const arr_offset = int(floor(currentNode.b + 0.5));
    const length = int(floor(currentNode.a + 0.5));
    const node_buffer: vec4;
    for (let p = 0; p < MAX_EDGE_PER_VERTEX; p++) {
      if (p >= length) break;
      const arr_idx = arr_offset + p;
      // when arr_idx % 4 == 0 update currentNodedx_buffer
      const buf_offset = arr_idx - arr_idx / 4 * 4;
      if (p == 0 || buf_offset == 0) {
        node_buffer = this.u_Data[int(arr_idx / 4)];
      }
      const float_j = buf_offset == 0 ? node_buffer.r :
                      buf_offset == 1 ? node_buffer.g :
                      buf_offset == 2 ? node_buffer.b :
                                        node_buffer.a;
      const nextNode = this.u_Data[int(float_j)];
      const xDist = currentNode.r - nextNode.r;
      const yDist = currentNode.g - nextNode.g;
      const dist = sqrt(xDist * xDist + yDist * yDist) + 0.01;
      const attractiveF = dist * dist / this.u_K;
      if (dist > 0.0) {
        dx -= xDist / dist * attractiveF;
        dy -= yDist / dist * attractiveF;
      }
    }

    // Gravity
    const d = sqrt(currentNode.r * currentNode.r + currentNode.g * currentNode.g);
    const gf = 0.01 * this.u_K * this.u_Gravity * d;
    dx -= gf * currentNode.r / d;
    dy -= gf * currentNode.g / d;

    // Speed
    dx *= this.u_Speed;
    dy *= this.u_Speed;

    // move
    const distLength = sqrt(dx * dx + dy * dy);
    if (distLength > 0.0) {
      const limitedDist = min(this.u_MaxDisplace * this.u_Speed, distLength);

      this.u_Data[i] = [
        currentNode.r + dx / distLength * limitedDist,
        currentNode.g + dy / distLength * limitedDist,
        currentNode.b,
        currentNode.a
      ];
    }
  }
}

```

## Benchmarks

以下都在 Chrome Canary 中运行
|  | 计算时间 | DEMO |
| ------------- | ------------- | ------------- |
| CPU(WebWorker)  | 80s  | [DEMO](https://g6.antv.vision/zh/examples/net/furchtermanLayout#fruchtermanWebWorker) |
| 运行时编译 + 计算 WebGL  | 5.05s  |
| 运行时编译 + 计算 WebGPU  | 2.5s  |
| 预编译 + 计算 WebGL  | 4.3s  |
| 预编译 + 计算 WebGPU  | 0.71s  |