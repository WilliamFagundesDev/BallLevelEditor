<template>
  <header class="top-bar">
    <div class="brand">
      <h1>Ball Editor <span>Pro</span></h1>
    </div>
    
    <div class="grid-settings">
      <label>
        Cols:
        <input type="number" :value="cols" @change="$emit('update-cols', parseInt($event.target.value))" min="10" />
      </label>
      <label>
        Linhas:
        <input type="number" :value="rows" @change="$emit('update-rows', parseInt($event.target.value))" min="10" />
      </label>
    </div>

    <div class="actions-group">
      <button class="action-btn import" @click="triggerFileInput">
        Importar JSON
      </button>
      <input type="file" ref="fileInput" accept=".json" style="display: none" @change="handleFileUpload" />
      <button class="action-btn" @click="triggerBgInput" style="background: rgba(168, 85, 247, 0.2); color: #c084fc; border: 1px solid #a855f7;">
        Upload Fundo
      </button>
      <input type="file" ref="bgInput" accept="image/png, image/jpeg" style="display: none" @change="handleBgUpload" />
      <button class="action-btn export" @click="$emit('export-json')">
        Exportar JSON
      </button>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  cols: Number,
  rows: Number
});

const emit = defineEmits(['export-json', 'import-json', 'update-cols', 'update-rows', 'update-background']);
const fileInput = ref(null);
const bgInput = ref(null);

const triggerFileInput = () => { fileInput.value.click(); };
const triggerBgInput = () => { bgInput.value.click(); };

const handleFileUpload = (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (e) => {
    try {
      const json = JSON.parse(e.target.result);
      emit('import-json', json);
    } catch (err) {
      alert("Erro ao ler JSON: " + err);
    }
  };
  reader.readAsText(file);
  e.target.value = null;
};

const handleBgUpload = (e) => {
  const file = e.target.files[0];
  if (!file) return;
  
  if (file.size > 6 * 1024 * 1024) {
    alert("O arquivo de imagem excede o limite de 6MB!");
    e.target.value = null;
    return;
  }
  
  const reader = new FileReader();
  reader.onload = (e) => {
    emit('update-background', e.target.result);
  };
  reader.readAsDataURL(file);
  e.target.value = null;
};
</script>

<style scoped>
.top-bar {
  height: 60px;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  z-index: 10;
}

.brand h1 {
  font-size: 1.2rem;
  font-weight: 700;
  color: white;
  margin: 0;
}
.brand span {
  color: #a855f7;
}

.grid-settings {
  display: flex;
  gap: 16px;
}
.grid-settings label {
  color: var(--text-primary);
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  gap: 8px;
}
.grid-settings input {
  width: 60px;
  padding: 4px 8px;
  border-radius: 6px;
  border: 1px solid var(--border-color);
  background: rgba(0, 0, 0, 0.2);
  color: white;
}
.grid-settings input:focus {
  outline: none;
  border-color: #3b82f6;
  background: rgba(255, 255, 255, 0.1);
}

.actions-group {
  display: flex;
  gap: 12px;
}
.action-btn {
  padding: 8px 16px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
}
.action-btn.import {
  background: rgba(59, 130, 246, 0.2);
  color: #60a5fa;
  border: 1px solid #3b82f6;
}
.action-btn.export {
  background: linear-gradient(135deg, #10b981, #059669);
  color: white;
  border: none;
}
</style>
