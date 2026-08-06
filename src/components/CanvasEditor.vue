<template>
  <main class="canvas-container" ref="containerRef">
    <div 
      class="canvas-grid" 
      :style="gridStyle"
      @mousedown="startDrawing"
      @mousemove="draw"
      @mouseup="stopDrawing"
      @mouseleave="stopDrawing"
    >
      <!-- Draw objects -->
      <div 
        v-for="obj in objects" 
        :key="obj.id"
        class="grid-object"
        :class="[obj.type, obj.variant ? `variant-${obj.variant}` : '']"
        :style="{
          left: (obj.x * gridSize) + 'px',
          top: (obj.y * gridSize) + 'px',
          width: ((obj.w || 1) * gridSize) + 'px',
          height: ((obj.h || 1) * gridSize) + 'px'
        }"
      ></div>
    </div>
  </main>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
  selectedTool: String,
  cols: { type: Number, default: 60 },
  rows: { type: Number, default: 40 },
  blockWidth: { type: Number, default: 1 },
  blockHeight: { type: Number, default: 1 },
  blockVariant: { type: String, default: 'grass' }
});

const containerRef = ref(null);
const gridSize = 32;

const isDrawing = ref(false);

const objects = ref([]);

const gridStyle = computed(() => ({
  width: `${props.cols * gridSize}px`,
  height: `${props.rows * gridSize}px`,
  backgroundSize: `${gridSize}px ${gridSize}px`,
  backgroundImage: `
    linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
    linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px)
  `
}));

const getCellCoords = (e) => {
  const rect = e.currentTarget.getBoundingClientRect();
  const x = Math.floor((e.clientX - rect.left) / gridSize);
  const y = Math.floor((e.clientY - rect.top) / gridSize);
  return { x, y };
};

const handleAction = (x, y) => {
  if (x < 0 || x >= props.cols || y < 0 || y >= props.rows) return;

  const existingIndex = objects.value.findIndex(o => o.x === x && o.y === y);
  
  if (props.selectedTool === 'eraser') {
    if (existingIndex !== -1) {
      objects.value.splice(existingIndex, 1);
    }
  } else if (props.selectedTool !== 'cursor') {
    let w = props.blockWidth;
    let h = props.blockHeight;
    
    // Force enemies to be at least 2x2
    if (props.selectedTool.startsWith('enemy')) {
      w = Math.max(2, props.blockWidth);
      h = Math.max(2, props.blockHeight);
    }

    const newObj = {
      id: `${x}-${y}-${Date.now()}`,
      type: props.selectedTool,
      x,
      y,
      w,
      h,
      variant: props.selectedTool === 'solid' ? props.blockVariant : null
    };
    
    if (props.selectedTool === 'spawn') {
      const spawnIndex = objects.value.findIndex(o => o.type === 'spawn');
      if(spawnIndex !== -1) objects.value.splice(spawnIndex, 1);
    }
    if (props.selectedTool === 'flag') {
      const flagIndex = objects.value.findIndex(o => o.type === 'flag');
      if(flagIndex !== -1) objects.value.splice(flagIndex, 1);
    }

    if (existingIndex !== -1) {
      objects.value[existingIndex] = newObj;
    } else {
      objects.value.push(newObj);
    }
  }
};

const startDrawing = (e) => {
  isDrawing.value = true;
  const { x, y } = getCellCoords(e);
  handleAction(x, y);
};

const draw = (e) => {
  if (!isDrawing.value) return;
  const { x, y } = getCellCoords(e);
  handleAction(x, y);
};

const stopDrawing = () => {
  isDrawing.value = false;
};

const generateJSON = () => {
  return objects.value.map(obj => {
    const data = {
      type: obj.type,
      x: obj.x * gridSize,
      y: obj.y * gridSize,
      width: (obj.w || 1) * gridSize,
      height: (obj.h || 1) * gridSize
    };
    if (obj.variant) data.variant = obj.variant;
    return data;
  });
};

const importJSON = (jsonArray) => {
  if (!Array.isArray(jsonArray)) return;
  objects.value = jsonArray.map(obj => ({
    id: `${obj.x / gridSize}-${obj.y / gridSize}-${Date.now()}-${Math.random()}`,
    type: obj.type,
    x: obj.x / gridSize,
    y: obj.y / gridSize,
    w: obj.width / gridSize,
    h: obj.height / gridSize,
    variant: obj.variant || (obj.type === 'solid' ? 'grass' : null)
  }));
};

defineExpose({ generateJSON, importJSON });
</script>

<style scoped>
.canvas-container {
  flex-grow: 1;
  overflow: auto;
  background: radial-gradient(circle at center, #1a1e28 0%, #0f1115 100%);
  display: flex;
  align-items: flex-start;
  justify-content: flex-start;
  padding: 40px;
}

.canvas-grid {
  position: relative;
  background-color: rgba(0, 0, 0, 0.3);
  border: 1px solid var(--grid-line);
  box-shadow: 0 0 40px rgba(0, 0, 0, 0.5);
  cursor: crosshair;
}

.grid-object {
  position: absolute;
  box-sizing: border-box;
}

.solid {
  border: 1px solid rgba(255,255,255,0.2);
}

.variant-grass {
  background-color: #9c88ff;
  border-top: 6px solid #4cd137;
}

.variant-stone {
  background-color: #7f8c8d;
  border-top: 6px solid #95a5a6;
}

.variant-wood {
  background-color: #d35400;
  border: 1px solid #e67e22;
}

.variant-brick {
  background-color: #c0392b;
  background-image: linear-gradient(335deg, rgba(255,255,255,0.1) 1px, transparent 1px);
}

.moving {
  background: linear-gradient(135deg, #3b82f6, #2563eb);
  border: 1px solid #1d4ed8;
  animation: pulseMove 2s infinite alternate;
}

.bouncy {
  background-color: #ff9ff3;
  border-top: 6px solid #f368e0;
  border-bottom: 1px solid #f368e0;
  border-left: 1px solid #f368e0;
  border-right: 1px solid #f368e0;
}

.ice {
  background-color: #48dbfb;
  border-top: 6px solid #0abde3;
  border-bottom: 1px solid #0abde3;
  border-left: 1px solid #0abde3;
  border-right: 1px solid #0abde3;
}

.enemy, .enemy_chaser, .enemy_smart, .enemy_shooter {
  border-radius: 20%;
  box-shadow: inset 0 2px 4px rgba(255, 255, 255, 0.2);
}

.enemy { background: linear-gradient(135deg, #ef4444, #dc2626); }
.enemy_chaser { background: linear-gradient(135deg, #ff6b6b, #ff4757); }
.enemy_smart { background: linear-gradient(135deg, #5f27cd, #341f97); }
.enemy_shooter { background: linear-gradient(135deg, #222f3e, #102235); }

.enemy::after, .enemy_chaser::after, .enemy_smart::after, .enemy_shooter::after {
  content: '><';
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 10px;
  font-weight: bold;
  width: 100%;
  height: 100%;
}

.coin {
  background: radial-gradient(circle at 30% 30%, #fbbf24, #d97706);
  border-radius: 50%;
  transform: scale(0.6);
  box-shadow: 0 0 15px rgba(251, 191, 36, 0.4);
}

.star {
  background: #feca57;
  clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
  transform: scale(0.8);
}

.spawn {
  background: radial-gradient(circle at 30% 30%, #ff7979, #c0392b);
  border-radius: 50%;
  transform: scale(0.9);
  border: 1px solid #801d12;
}

.spawn::before {
  content: '';
  position: absolute;
  top: 25%;
  left: 20%;
  width: 60%;
  height: 20%;
  border-top: 4px solid white;
  border-radius: 50%;
}

.flag {
  background: repeating-linear-gradient(
    45deg,
    #ffffff,
    #ffffff 5px,
    #000000 5px,
    #000000 10px
  );
  border: 1px solid white;
}

@keyframes pulseMove {
  0% { opacity: 0.8; }
  100% { opacity: 1; box-shadow: 0 0 8px #3b82f6; }
}
</style>
