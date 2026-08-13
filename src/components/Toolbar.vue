<template>
  <aside class="toolbar">
    <div class="brand">
      <h1>Ball Editor</h1>
    </div>

    <div class="tools-group">
      <h3>Ferramentas</h3>
      <button 
        v-for="tool in tools" 
        :key="tool.id"
        :class="['tool-btn', { active: selectedTool === tool.id }]"
        @click="$emit('select-tool', tool.id)"
      >
        <span class="icon">{{ tool.icon }}</span>
        {{ tool.name }}
      </button>
    </div>

    <div class="settings-group" v-if="selectedTool === 'solid' || selectedTool === 'moving' || selectedTool === 'bouncy' || selectedTool === 'ice'">
      <h3>Tamanho do Bloco</h3>
      <div class="grid-settings">
        <label>
          Largura (blocos):
          <input type="number" :value="blockWidth" @change="$emit('update-block-width', parseInt($event.target.value))" min="1" max="20" />
        </label>
        <label>
          Altura (blocos):
          <input type="number" :value="blockHeight" @change="$emit('update-block-height', parseInt($event.target.value))" min="1" max="20" />
        </label>
      </div>
    </div>

    <div class="settings-group">
      <h3>Tamanho do Mapa</h3>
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
    </div>

    <div class="actions-group">
      <button class="action-btn import" @click="triggerFileInput">
        Importar JSON
      </button>
      <input type="file" ref="fileInput" accept=".json" style="display: none" @change="handleFileUpload" />
      <button class="action-btn export" @click="$emit('export-json')">
        Exportar JSON
      </button>
    </div>
  </aside>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  selectedTool: String,
  cols: Number,
  rows: Number,
  blockWidth: { type: Number, default: 1 },
  blockHeight: { type: Number, default: 1 }
});

const emit = defineEmits(['select-tool', 'export-json', 'import-json', 'update-cols', 'update-rows', 'update-block-width', 'update-block-height']);

const fileInput = ref(null);

const triggerFileInput = () => {
  fileInput.value.click();
};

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
  e.target.value = null; // reset
};

const tools = [
  { id: 'cursor', name: 'Cursor', icon: '👆' },
  { id: 'solid', name: 'Bloco Sólido', icon: '🧱' },
  { id: 'moving', name: 'Bloco Móvel', icon: '📦' },
  { id: 'bouncy', name: 'Bloco Elástico', icon: '🟢' },
  { id: 'ice', name: 'Bloco de Gelo', icon: '🧊' },
  { id: 'conveyor_left', name: 'Esteira Esq.', icon: '⏪' },
  { id: 'conveyor_right', name: 'Esteira Dir.', icon: '⏩' },
  { id: 'trampoline', name: 'Trampolim', icon: '⏫' },
  { id: 'key', name: 'Chave', icon: '🔑' },
  { id: 'door', name: 'Porta', icon: '🚪' },
  { id: 'enemy', name: 'Inimigo Básico', icon: '👿' },
  { id: 'enemy_chaser', name: 'Inimigo Perseguidor', icon: '😈' },
  { id: 'enemy_smart', name: 'Inimigo Inteligente', icon: '👽' },
  { id: 'enemy_shooter', name: 'Inimigo Atirador', icon: '🤖' },
  { id: 'coin', name: 'Moeda', icon: '🪙' },
  { id: 'star', name: 'Estrela', icon: '⭐' },
  { id: 'spawn', name: 'Spawn Player', icon: '🚩' },
  { id: 'flag', name: 'Bandeira Final', icon: '🏁' },
  { id: 'eraser', name: 'Borracha', icon: '🗑️' }
];
</script>

<style scoped>
.toolbar {
  width: 280px;
  height: 100%;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  padding: 24px;
  z-index: 10;
  overflow-y: auto;
}

.brand {
  margin-bottom: 32px;
}

.brand h1 {
  font-size: 1.5rem;
  font-weight: 700;
  background: linear-gradient(135deg, #a855f7, #6366f1);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.tools-group, .settings-group {
  flex-grow: 0;
  margin-bottom: 24px;
}

h3 {
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-secondary);
  margin-bottom: 16px;
}

.tool-btn {
  display: flex;
  align-items: center;
  width: 100%;
  padding: 12px 16px;
  margin-bottom: 8px;
  border-radius: 12px;
  color: var(--text-primary);
  font-weight: 500;
  transition: all 0.2s ease;
  background: transparent;
}

.tool-btn:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(4px);
}

.tool-btn.active {
  background: var(--accent-color);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.tool-btn .icon {
  margin-right: 12px;
  font-size: 1.2rem;
}

.grid-settings {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.grid-settings label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: var(--text-primary);
  font-size: 0.9rem;
}

.grid-settings input {
  width: 80px;
  padding: 6px;
  border-radius: 6px;
  border: 1px solid var(--border-color);
  background: rgba(0, 0, 0, 0.2);
  color: white;
}

.actions-group {
  margin-top: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.action-btn {
  width: 100%;
  padding: 14px;
  border-radius: 12px;
  font-weight: 600;
  transition: all 0.2s ease;
  text-align: center;
}

.action-btn.import {
  background: linear-gradient(135deg, #3b82f6, #2563eb);
  color: white;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.2);
}

.action-btn.import:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(59, 130, 246, 0.3);
}

.action-btn.export {
  background: linear-gradient(135deg, #10b981, #059669);
  color: white;
  box-shadow: 0 4px 12px rgba(16, 185, 129, 0.2);
}

.action-btn.export:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(16, 185, 129, 0.3);
}
</style>
