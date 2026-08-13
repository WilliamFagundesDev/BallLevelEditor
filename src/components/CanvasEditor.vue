<template>
  <main class="canvas-container" ref="containerRef" :style="containerStyle">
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
          top: (obj.y * gridSize) - (obj.type === 'flag' ? (100 - gridSize) : 0) + 'px',
          width: (obj.type === 'flag' ? 60 : (obj.w || 1) * gridSize) + 'px',
          height: (obj.type === 'flag' ? 100 : (obj.h || 1) * gridSize) + 'px'
        }"
      >
        <!-- For Portal, show ID -->
        <span v-if="obj.type === 'portal'" class="portal-id">{{ obj.portalTarget }}</span>
      </div>
    </div>
    
    <!-- Dica flutuante -->
    <div class="hint-overlay">Dica: <b>ALT + Clique</b> em um bloco para cloná-lo (Conta-gotas) | <b>Del</b> para apagar bloco no mouse</div>
  </main>
</template>

<script setup>
import { ref, computed } from 'vue';

const props = defineProps({
  selectedTool: String,
  cols: { type: Number, default: 80 },
  rows: { type: Number, default: 20 },
  blockWidth: { type: Number, default: 1 },
  blockHeight: { type: Number, default: 1 },
  blockVariant: { type: String, default: 'grass' },
  customProps: { type: Object, default: () => ({}) },
  bgSettings: { type: Object, default: () => ({}) }
});

const emit = defineEmits(['update:selectedTool', 'update:blockVariant']);

const containerRef = ref(null);
const gridSize = 32;

const isDrawing = ref(false);
const objects = ref([]);
const hoverCoords = ref({ x: -1, y: -1, isHovering: false });

const gridStyle = computed(() => ({
  width: `${props.cols * gridSize}px`,
  height: `${props.rows * gridSize}px`,
  backgroundSize: `${gridSize}px ${gridSize}px`,
  backgroundImage: `
    linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
    linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px)
  `
}));

const containerStyle = computed(() => {
  if (props.bgSettings && props.bgSettings.image) {
    return {
      backgroundImage: `url(${props.bgSettings.image})`,
      backgroundSize: `${props.bgSettings.scale}%`,
      backgroundPosition: `${props.bgSettings.offsetX}px ${props.bgSettings.offsetY}px`,
      backgroundRepeat: 'repeat-x'
    };
  }
  return {};
});

const getCellCoords = (e) => {
  const rect = e.currentTarget.getBoundingClientRect();
  const gridX = Math.floor((e.clientX - rect.left) / gridSize);
  const gridY = Math.floor((e.clientY - rect.top) / gridSize);
  return { x: gridX, y: gridY };
};

const handleAction = (x, y, e = null) => {
  // Eyedropper shortcut: Alt + Click
  if (e && e.altKey) {
    const existingIndex = objects.value.findIndex(o => 
      x >= o.x && x < o.x + (o.w || 1) &&
      y >= o.y && y < o.y + (o.h || 1)
    );
    if (existingIndex !== -1) {
      const obj = objects.value[existingIndex];
      emit('update:selectedTool', obj.type);
      if (obj.variant) emit('update:blockVariant', obj.variant);
    }
    return; // Don't draw if eyedropping
  }

  if (props.selectedTool === 'cursor' || props.selectedTool === 'background') return;
  if (x < 0 || x >= props.cols || y < 0 || y >= props.rows) return;

  if (props.selectedTool === 'eraser') {
    // Find ALL objects that overlap with the clicked cell (x, y)
    const overlappingIndices = objects.value
      .map((o, index) => {
        const overlapX = x >= o.x && x < o.x + (o.w || 1);
        const overlapY = y >= o.y && y < o.y + (o.h || 1);
        return (overlapX && overlapY) ? index : -1;
      })
      .filter(index => index !== -1)
      .reverse(); // Reverse to remove from end without affecting earlier indices

    overlappingIndices.forEach(index => {
      objects.value.splice(index, 1);
    });
  } else if (props.selectedTool !== 'cursor') {
    let w = props.blockWidth;
    let h = props.blockHeight;
    
    const unresizeable = ['spawn', 'flag', 'coin', 'star', 'portal'];
    if (unresizeable.includes(props.selectedTool)) {
      w = 1;
      h = 1;
    }
    
    // Force enemies to be 2x2
    if (props.selectedTool.startsWith('enemy')) {
      w = 2;
      h = 2;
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

    if (props.selectedTool === 'portal') {
      newObj.portalTarget = props.customProps.portalTarget;
    }
    
    if (props.selectedTool === 'spawn') {
      const spawnIndex = objects.value.findIndex(o => o.type === 'spawn');
      if(spawnIndex !== -1) objects.value.splice(spawnIndex, 1);
    }
    if (props.selectedTool === 'flag') {
      const flagIndex = objects.value.findIndex(o => o.type === 'flag');
      if(flagIndex !== -1) objects.value.splice(flagIndex, 1);
    }

    // Remove ALL objects that overlap with the NEW object's area
    const newObjIndices = objects.value
      .map((o, index) => {
        // Two rectangles overlap if they are not completely to the left, right, top, or bottom of each other
        const noOverlap = 
          o.x >= x + w || 
          o.x + (o.w || 1) <= x || 
          o.y >= y + h || 
          o.y + (o.h || 1) <= y;
        return noOverlap ? -1 : index;
      })
      .filter(index => index !== -1)
      .reverse();

    newObjIndices.forEach(index => {
      objects.value.splice(index, 1);
    });

    objects.value.push(newObj);
  }
};

const startDrawing = (e) => {
  isDrawing.value = true;
  const { x, y } = getCellCoords(e);
  handleAction(x, y, e);
};

const draw = (e) => {
  const { x, y } = getCellCoords(e);
  hoverCoords.value = { x, y, isHovering: true };
  if (!isDrawing.value) return;
  handleAction(x, y, e);
};

const stopDrawing = () => {
  isDrawing.value = false;
  hoverCoords.value.isHovering = false;
};

// Handle Delete shortcut
import { onMounted, onUnmounted } from 'vue';
const handleKeydown = (e) => {
  if (hoverCoords.value.isHovering && (e.key === 'Delete' || e.key === 'Backspace')) {
    const { x, y } = hoverCoords.value;
    const existingIndex = objects.value.findIndex(o => 
      x >= o.x && x < o.x + (o.w || 1) &&
      y >= o.y && y < o.y + (o.h || 1)
    );
    if (existingIndex !== -1) {
      objects.value.splice(existingIndex, 1);
    }
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});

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
    if (obj.portalTarget) data.portalTarget = obj.portalTarget;
    return data;
  });
};

const importJSON = (jsonArray) => {
  if (!Array.isArray(jsonArray)) return;
  objects.value = jsonArray.map(obj => {
    const newObj = {
      id: `${obj.x / gridSize}-${obj.y / gridSize}-${Date.now()}-${Math.random()}`,
      type: obj.type,
      x: obj.x / gridSize,
      y: obj.y / gridSize,
      w: obj.width / gridSize,
      h: obj.height / gridSize,
      variant: obj.variant || (obj.type === 'solid' ? 'grass' : null)
    };
    if (obj.portalTarget) newObj.portalTarget = obj.portalTarget;
    return newObj;
  });
};

const shiftAllObjects = (dx, dy) => {
  const numDx = Number(dx);
  const numDy = Number(dy);
  console.log(`Shifting blocks by dx=${numDx}, dy=${numDy}`);
  objects.value = objects.value.map(obj => ({
    ...obj,
    x: obj.x + numDx,
    y: obj.y + numDy
  })).filter(obj => 
    obj.x >= 0 && obj.x < props.cols &&
    obj.y >= 0 && obj.y < props.rows
  );
};

defineExpose({ generateJSON, importJSON, shiftAllObjects });
</script>

<style scoped>
.canvas-container {
  flex-grow: 1;
  overflow: auto;
  min-width: 0;
  min-height: 0;
  background: radial-gradient(circle at center, #1a1e28 0%, #0f1115 100%);
  display: block;
  position: relative;
}

.hint-overlay {
  position: fixed;
  bottom: 140px;
  left: 280px;
  background: rgba(0, 0, 0, 0.7);
  padding: 8px 16px;
  border-radius: 8px;
  color: #fff;
  font-size: 0.9rem;
  pointer-events: none;
  border: 1px solid rgba(255, 255, 255, 0.2);
  z-index: 1000;
}

.canvas-grid {
  position: relative;
  background-color: rgba(0, 0, 0, 0.3);
  border: 1px solid var(--grid-line);
  box-shadow: 0 0 40px rgba(0, 0, 0, 0.5);
  cursor: crosshair;
  margin: 40px;
}

.grid-object {
  position: absolute;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
}

.solid {
  border: 1px solid rgba(255,255,255,0.2);
}

.variant-grass {
  background-image: url('../assets/svg/entities/ground.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.variant-stone {
  background-image: url('../assets/svg/entities/ground_stone.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.variant-wood {
  background-image: url('../assets/svg/entities/ground_wood.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.variant-brick {
  background-image: url('../assets/svg/entities/ground_brick.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.moving {
  background-image: url('../assets/svg/entities/pushable_box.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.bouncy {
  background-image: url('../assets/svg/entities/bouncy.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.ice {
  background-image: url('../assets/svg/entities/ice.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

/* Novos blocos especiais */
.sand {
  background-image: url('../assets/svg/entities/sand.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.sticky {
  background-image: url('../assets/svg/entities/sticky.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.gravity {
  background-image: url('../assets/svg/entities/gravity.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.lava {
  background-image: url('../assets/svg/entities/lava.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.spike {
  background-image: url('../assets/svg/entities/spike.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.conveyor_left {
  background-image: url('../assets/svg/entities/conveyor_left.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.conveyor_right {
  background-image: url('../assets/svg/entities/conveyor_right.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.trampoline {
  background-image: url('../assets/svg/entities/trampoline.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.key {
  background-image: url('../assets/svg/entities/key.svg');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-color: transparent;
  border: none;
  filter: drop-shadow(0 0 4px gold);
}

.door {
  background-image: url('../assets/svg/entities/door.svg');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-color: transparent;
  border: none;
}

.spike {
  background-image: url('../assets/svg/entities/spike.svg');
  background-size: 32px 32px;
  background-repeat: repeat;
  background-color: transparent;
  border: none;
}

.portal {
  background-image: url('../assets/svg/entities/portal.svg');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-color: transparent;
  border: none;
  animation: portalSpin 4s linear infinite;
}
.portal-id {
  color: white;
  font-weight: bold;
  z-index: 10;
  text-shadow: 1px 1px 2px black;
  font-size: 14px;
  position: absolute;
}

.enemy, .enemy_chaser, .enemy_smart, .enemy_shooter {
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-color: transparent;
  border: none;
}

.enemy { background-image: url('../assets/svg/entities/enemy_square.svg'); }
.enemy_chaser { background-image: url('../assets/svg/entities/enemy_chaser.svg'); }
.enemy_smart { background-image: url('../assets/svg/entities/enemy_smart.svg'); }
.enemy_shooter { background-image: url('../assets/svg/entities/enemy_shooter.svg'); }

.coin {
  background: radial-gradient(circle at 30% 30%, #fbbf24, #d97706);
  border-radius: 50%;
  transform: scale(0.6);
  box-shadow: 0 0 15px rgba(251, 191, 36, 0.4);
}

.star {
  background-image: url('../assets/svg/entities/star.svg');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-color: transparent;
  border: none;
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
  background-image: url('../assets/svg/entities/flag.svg');
  background-size: 100% 100%;
  background-repeat: no-repeat;
  background-color: transparent;
  border: none;
}


@keyframes portalSpin {
  100% { transform: rotate(360deg); }
}
@keyframes lavaWave {
  0% { opacity: 0.8; }
  50% { opacity: 1; }
  100% { opacity: 0.8; }
}
</style>
