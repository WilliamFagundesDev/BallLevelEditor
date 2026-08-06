<template>
  <aside class="sidebar">
    <div class="tools-group">
      <button 
        v-for="tool in tools" 
        :key="tool.id"
        :class="['tool-btn', { active: selectedTool === tool.id }]"
        @click="$emit('select-tool', tool.id)"
      >
        <span class="icon">{{ tool.icon }}</span>
        <span class="label">{{ tool.name }}</span>
      </button>
    </div>
  </aside>
</template>

<script setup>
const props = defineProps({
  selectedTool: String
});

const emit = defineEmits(['select-tool']);

const tools = [
  { id: 'cursor', name: 'Cursor', icon: '👆' },
  { id: 'solid', name: 'Bloco Sólido', icon: '🧱' },
  { id: 'moving', name: 'Bloco Empurrável', icon: '📦' },
  { id: 'bouncy', name: 'Bloco Elástico', icon: '🍄' },
  { id: 'ice', name: 'Bloco de Gelo', icon: '🧊' },
  { id: 'enemy', name: 'Inimigo Básico', icon: '👾' },
  { id: 'enemy_chaser', name: 'Perseguidor', icon: '👺' },
  { id: 'enemy_smart', name: 'Inteligente', icon: '🧠' },
  { id: 'enemy_shooter', name: 'Atirador', icon: '🔫' },
  { id: 'coin', name: 'Moeda', icon: '🪙' },
  { id: 'star', name: 'Estrela', icon: '⭐' },
  { id: 'spawn', name: 'Spawn Player', icon: '🟢' },
  { id: 'flag', name: 'Bandeira Final', icon: '🏁' },
  { id: 'eraser', name: 'Borracha', icon: '🧹' }
];
</script>

<style scoped>
.sidebar {
  width: 220px;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  padding: 16px;
  z-index: 10;
  overflow-y: auto;
  overflow-x: hidden;
}

.tools-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.tool-btn {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  width: 100%;
  padding: 10px 14px;
  border-radius: 12px;
  color: var(--text-primary);
  transition: all 0.2s ease;
  background: transparent;
  border: none;
  cursor: pointer;
  text-align: left;
}

.tool-btn:hover {
  background: rgba(255, 255, 255, 0.05);
}

.tool-btn.active {
  background: var(--accent-color);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.tool-btn .icon {
  font-size: 1.3rem;
  margin-right: 12px;
}

.tool-btn .label {
  font-size: 0.9rem;
  font-weight: 500;
}
</style>
