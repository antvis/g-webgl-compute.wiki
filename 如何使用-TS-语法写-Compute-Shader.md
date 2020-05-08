### 问题背景

很多可并行算法适合放在 GPU 中执行，但对于前端开发者来说，迁移这些算法成本很高，需要学习 WebGL/WebGPU API 以及 Shader 语法。并且 GLSL 语言本身存在多个版本（WebGL 1 使用 GLSL 1.0，WebGPU 使用 GLSL 4.5），在兼容性场景下还得考虑语法层面的差异。

为了降低前端开发者的学习成本，我们决定使用一种类 TS 语言，通过 Pegjs 生成 Parser，将源码转成 AST 后根据不同目标（WebGL/WebGPU）输出不同版本的 GLSL 代码。

对于前端开发者来说，只需要了解该语言的一些限制就能轻松上手编写 Shader 代码了。

### 语言特性

#### 语法限制

GLSL 本质
* 无法使用 JS 中的原生类型例如 `String` `Date` `RegExp` 等等
* 无法使用 JS 中的 `Math` 方法，请使用对应的 GLSL 原生方法（后续会考虑提供转译），详见[原生函数]()
* 无法使用解构
* 循环无法使用 `for in`

#### DataType

GLSL 是一种类 C 的强类型语言，因此 TS 开发者会很熟悉。需要注意的是两者的原生类型有很大差异。因此我们只能使用 GLSL 的原生类型，包括：
* float
* int
* unit
* bool
* vec2
* vec3
* vec4
* bvec2
* bvec3
* bvec4
* uvec2
* uvec3
* uvec4

#### 原生函数

#### 常量

通过在全局作用域使用全大写变量名，就可以声明一个常量，后续在自定义函数和 `main` 函数中都可以引用：
``` typescript
const CONST = 100;
// -> #define CONST 100
```

#### uniform

uniform 也是 Shader 中的一种变量类型，和常量不同，通常通过在 CPU 侧计算完成后传值，例如相机矩阵。
当然我们在 Shader 中也不需要修改这些变量值。在声明时有以下注意点：
* 在全局作用域声明，非全大写即可
* 需要声明类型，不声明默认为 `float`
* 不可以在此直接定义值，运行时从 CPU 侧传入，如何传值详见
```typescript
const param1;
const param2: vec3;
// -> 
// uniform float param1;
// uniform vec3 param1;
```

#### 声明函数

一定要声明返回值和参数类型：
```typescript
export function myFunc(p1: float, p2: float): float {
 //...
}
// -> void main() {...}
```

#### 主函数

在 GLSL 中只能有一个 `main` 函数作为程序入口，为了和其他自定义函数区分开，我们使用 `export` 语法声明：
```typescript
export function compute() {
 //...
}
// -> void main() {...}
```

