<template>
  <div class="editor-layout">
    <TopBar 
      :cols="gridCols"
      :rows="gridRows"
      @export-json="exportLevel"
      @import-json="importLevel"
      @update-cols="gridCols = $event"
      @update-rows="gridRows = $event"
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
        ref="canvasEditor"
      />
    </div>

    <BottomPanel 
      :selectedTool="selectedTool"
      :blockWidth="blockWidth"
      :blockHeight="blockHeight"
      :blockVariant="blockVariant"
      :customProps="customProps"
      @update-block-width="blockWidth = $event"
      @update-block-height="blockHeight = $event"
      @update-block-variant="blockVariant = $event"
      @update-custom-props="updateCustomProps"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import TopBar from './components/TopBar.vue';
import LeftSidebar from './components/LeftSidebar.vue';
import BottomPanel from './components/BottomPanel.vue';
import CanvasEditor from './components/CanvasEditor.vue';

const selectedTool = ref('cursor');
const gridCols = ref(60);
const gridRows = ref(40);
const blockWidth = ref(1);
const blockHeight = ref(1);
const blockVariant = ref('grass');
const customProps = ref({ portalTarget: 1 });
const canvasEditor = ref(null);

const updateCustomProps = (key, value) => {
  customProps.value = { ...customProps.value, [key]: value };
};

const exportLevel = () => {
  if (canvasEditor.value) {
    const levelData = canvasEditor.value.generateJSON();
    
    const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(levelData, null, 2));
    const downloadAnchorNode = document.createElement('a');
    downloadAnchorNode.setAttribute("href", dataStr);
    downloadAnchorNode.setAttribute("download", "level.json");
    document.body.appendChild(downloadAnchorNode);
    downloadAnchorNode.click();
    downloadAnchorNode.remove();
  }
};

const importLevel = (json) => {
  if (canvasEditor.value) {
    canvasEditor.value.importJSON(json);
    
    // Auto adjust grid size based on imported data
    let maxCol = 60;
    let maxRow = 40;
    json.forEach(item => {
       const col = Math.ceil((item.x + item.width) / 32);
       const row = Math.ceil((item.y + item.height) / 32);
       if (col > maxCol) maxCol = col;
       if (row > maxRow) maxRow = row;
    });
    gridCols.value = maxCol;
    gridRows.value = maxRow;
  }
};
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
