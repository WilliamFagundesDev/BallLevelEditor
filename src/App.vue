<template>
  <div class="editor-layout">
    <TopBar 
      :cols="gridCols"
      :rows="gridRows"
      @export-json="exportLevel"
      @import-json="importLevel"
      @update-background="bgSettings.image = $event"
      @update-cols="gridCols = $event"
      @update-rows="gridRows = $event"
      @shift-blocks="shiftBlocks"
    />
    
    <div class="main-area">
      <LeftSidebar 
        :selectedTool="selectedTool"
        @select-tool="selectedTool = $event"
      />
      
      <CanvasEditor 
        :selectedTool="selectedTool" 
        :cols="gridCols"
        :rows="gridRows"
        :blockWidth="blockWidth"
        :blockHeight="blockHeight"
        :blockVariant="blockVariant"
        :customProps="customProps"
        :bgSettings="bgSettings"
        ref="canvasEditor"
      />
    </div>

    <BottomPanel 
      :selectedTool="selectedTool"
      :blockWidth="blockWidth"
      :blockHeight="blockHeight"
      :blockVariant="blockVariant"
      :customProps="customProps"
      :bgSettings="bgSettings"
      @update-block-width="blockWidth = $event"
      @update-block-height="blockHeight = $event"
      @update-block-variant="blockVariant = $event"
      @update-custom-props="updateCustomProps"
      @update-bg-settings="(key, val) => bgSettings[key] = val"
    />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import TopBar from './components/TopBar.vue';
import LeftSidebar from './components/LeftSidebar.vue';
import BottomPanel from './components/BottomPanel.vue';
import CanvasEditor from './components/CanvasEditor.vue';

const selectedTool = ref('cursor');
const gridCols = ref(80);
const gridRows = ref(20);
const blockWidth = ref(1);
const blockHeight = ref(1);
const blockVariant = ref('grass');
const customProps = ref({ portalTarget: 1 });
const canvasEditor = ref(null);
const bgSettings = ref({ image: null, offsetX: 0, offsetY: 0, scale: 100 });

const updateCustomProps = (key, value) => {
  customProps.value = { ...customProps.value, [key]: value };
};

const shiftBlocks = (dx, dy) => {
  if (canvasEditor.value) {
    canvasEditor.value.shiftAllObjects(dx, dy);
  } else {
    alert("ERRO: CanvasEditor não encontrado!");
  }
};

const exportLevel = () => {
  const data = canvasEditor.value.generateJSON();
  const exportPayload = {
    cols: gridCols.value,
    rows: gridRows.value,
    objects: data
  };
  if (bgSettings.value.image) {
    exportPayload.background = {
      image: bgSettings.value.image,
      offsetX: bgSettings.value.offsetX,
      offsetY: bgSettings.value.offsetY,
      scale: bgSettings.value.scale
    };
  }
  const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(exportPayload, null, 2));
  const downloadAnchorNode = document.createElement('a');
  downloadAnchorNode.setAttribute("href", dataStr);
  downloadAnchorNode.setAttribute("download", "level.json");
  document.body.appendChild(downloadAnchorNode);
  downloadAnchorNode.click();
  downloadAnchorNode.remove();
};

const importLevel = (json) => {
  if (json.cols) gridCols.value = json.cols;
  if (json.rows) gridRows.value = json.rows;
  
  if (json.background) {
    if (typeof json.background === 'string') {
       // Legacy string background
       bgSettings.value = { image: json.background, offsetX: 0, offsetY: 0, scale: 100 };
    } else {
       bgSettings.value = { 
         image: json.background.image || null, 
         offsetX: json.background.offsetX || 0, 
         offsetY: json.background.offsetY || 0, 
         scale: json.background.scale || 100 
       };
    }
  } else {
    bgSettings.value = { image: null, offsetX: 0, offsetY: 0, scale: 100 };
  }
  
  if (json.objects && canvasEditor.value) {
    canvasEditor.value.importJSON(json.objects);
  } else if (Array.isArray(json) && canvasEditor.value) { // Legacy format
    canvasEditor.value.importJSON(json);
  }
};

const handleGlobalKeydown = (e) => {
  if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;

  const toolMap = {
    '1': 'cursor',
    '2': 'eraser',
    '3': 'solid',
    '4': 'coin',
    '5': 'enemy',
    '6': 'spike',
    '7': 'lava',
    '8': 'moving',
    '9': 'portal'
  };

  if (toolMap[e.key]) {
    selectedTool.value = toolMap[e.key];
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleGlobalKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleGlobalKeydown);
});
</script>

<style scoped>
.editor-layout {
  display: flex;
  flex-direction: column;
  width: 100vw;
  height: 100vh;
}

.main-area {
  display: flex;
  flex: 1;
  overflow: hidden;
}
</style>
