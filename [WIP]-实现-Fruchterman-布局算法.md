```typescript
import { getThreadData, setThreadData } from 'g-webgpu';

const SPEED_DIVISOR = 800;
const MAX_EDGE_PER_VERTEX = 50;

const u_Data: vec4[];
const u_K;
const u_K2;
const u_Gravity;
const u_Speed;
const u_MaxDisplace;

export function compute(i: int) {
  const node_i = getThreadData(u_Data);
  let dx = 0.0, dy = 0.0;

  setThreadData(u_Data, i, node_i);
  // repulsive
  for (let j = 0; j < PARTICLE_NUM; j++) {
    if (i != j + 1) {
      const node_j = getThreadData(u_Data, j);
      const xDist = node_i.r - node_j.r;
      const yDist = node_i.g - node_j.g;
      const dist = sqrt(xDist * xDist + yDist * yDist) + 0.01;
      if (dist > 0.0) {
        const repulsiveF = u_K2 / dist;
        dx += xDist / dist * repulsiveF;
        dy += yDist / dist * repulsiveF;
      }
    }
  }

  const arr_offset = int(floor(node_i.b + 0.5));
  const length = int(floor(node_i.a + 0.5));
  const node_buffer: vec4;
  for (let p = 0; p < MAX_EDGE_PER_VERTEX; p++) {
    if (p >= length) break;
    const arr_idx = arr_offset + p;
    // when arr_idx % 4 == 0 update node_idx_buffer
    const buf_offset = arr_idx - arr_idx / 4 * 4;
    if (p == 0 || buf_offset == 0) {
      node_buffer = getThreadData(u_Data, float(arr_idx / 4));
    }
    const float_j = buf_offset == 0 ? node_buffer.r :
                    buf_offset == 1 ? node_buffer.g :
                    buf_offset == 2 ? node_buffer.b :
                                      node_buffer.a;
    const node_j = getThreadData(u_Data, float_j);
    const xDist = node_i.r - node_j.r;
    const yDist = node_i.g - node_j.g;
    const dist = sqrt(xDist * xDist + yDist * yDist) + 0.01;
    const attractiveF = dist * dist / u_K;
    if (dist > 0.0) {
      dx -= xDist / dist * attractiveF;
      dy -= yDist / dist * attractiveF;
    }
  }
  
  // Gravity
  const d = sqrt(node_i.r * node_i.r + node_i.g * node_i.g);
  const gf = 0.01 * u_K * u_Gravity * d;
  dx -= gf * node_i.r / d;
  dy -= gf * node_i.g / d;

  // Speed
  dx *= u_Speed;
  dy *= u_Speed;

  // move
  const distLength = sqrt(dx * dx + dy * dy);
  if (distLength > 0.0) {
    const limitedDist = min(u_MaxDisplace * u_Speed, distLength);

    setThreadData(u_Data, i, [
      node_i.r + dx / distLength * limitedDist,
      node_i.g + dy / distLength * limitedDist,
      node_i.b,
      node_i.a
    ]);
  }
}

```