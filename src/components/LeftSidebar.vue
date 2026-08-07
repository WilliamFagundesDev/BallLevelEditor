<template>
  <aside class="sidebar">
    <div class="categories">
      <div 
        v-for="(category, index) in categorizedTools" 
        :key="index"
        class="category-group"
      >
        <button 
          class="category-header" 
          @click="toggleCategory(index)"
          :class="{ 'expanded': expandedCategory === index }"
        >
          <span class="category-name">{{ category.name }}</span>
          <span class="chevron">▼</span>
        </button>
        
        <div class="tools-list" :class="{ 'open': expandedCategory === index }">
          <button 
            v-for="tool in category.tools" 
            :key="tool.id"
            :class="['tool-btn', { active: selectedTool === tool.id }]"
            @click="$emit('select-tool', tool.id)"
          >
            <span class="icon">{{ tool.icon }}</span>
            <span class="label">{{ tool.name }}</span>
          </button>
        </div>
      </div>
    </div>
  </aside>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const props = defineProps({
  selectedTool: String
});

const emit = defineEmits(['select-tool']);

const expandedCategory = ref(0);

const toggleCategory = (index) => {
  if (expandedCategory.value === index) {
    expandedCategory.value = null;
  } else {
    expandedCategory.value = index;
  }
};

const categorizedTools = [
  {
    name: 'Ferramentas',
    tools: [
      { id: 'cursor', name: 'Cursor', icon: '👆' },
      { id: 'eraser', name: 'Borracha', icon: '🧹' },
      { id: 'background', name: 'Fundo', icon: '🖼️' }
    ]
  },
  {
    name: 'Blocos Sólidos',
    tools: [
      { id: 'solid', name: 'Bloco Sólido', icon: '🧱' }
    ]
  },
  {
    name: 'Blocos Especiais',
    tools: [
      { id: 'moving', name: 'Empurrável', icon: '📦' },
      { id: 'bouncy', name: 'Elástico', icon: '🍄' },
      { id: 'ice', name: 'Gelo', icon: '🧊' },
      { id: 'sand', name: 'Areia (Cai)', icon: '⏳' },
      { id: 'sticky', name: 'Grudento (Lento)', icon: '🍯' },
      { id: 'gravity', name: 'Gravidade (Sem Pulo)', icon: '⚓' }
    ]
  },
  {
    name: 'Obstáculos/Perigos',
    tools: [
      { id: 'lava', name: 'Lava', icon: '🌋' },
      { id: 'spike', name: 'Espinhos', icon: '🪡' }
    ]
  },
  {
    name: 'Sistema',
    tools: [
      { id: 'spawn', name: 'Spawn Player', icon: '🟢' },
      { id: 'flag', name: 'Bandeira Final', icon: '🏁' },
      { id: 'portal', name: 'Portal', icon: '🌀' }
    ]
  },
  {
    name: 'Inimigos',
    tools: [
      { id: 'enemy', name: 'Básico', icon: '👾' },
      { id: 'enemy_chaser', name: 'Perseguidor', icon: '👺' },
      { id: 'enemy_smart', name: 'Inteligente', icon: '🧠' },
      { id: 'enemy_shooter', name: 'Atirador', icon: '🔫' }
    ]
  },
  {
    name: 'Coletáveis',
    tools: [
      { id: 'coin', name: 'Moeda', icon: '🪙' },
      { id: 'star', name: 'Estrela', icon: '⭐' }
    ]
  }
];

// Open category containing the selected tool automatically when mounted
onMounted(() => {
  const index = categorizedTools.findIndex(c => c.tools.some(t => t.id === props.selectedTool));
  if (index !== -1) {
    expandedCategory.value = index;
  }
});
</script>

<style scoped>
.sidebar {
  width: 260px;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  padding: 16px 8px;
  z-index: 10;
  overflow-y: auto;
  overflow-x: hidden;
}

.categories {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.category-group {
  display: flex;
  flex-direction: column;
}

.category-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  padding: 12px 14px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  border: 1px solid transparent;
  color: var(--text-primary);
  font-weight: 600;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.category-header:hover {
  background: rgba(255, 255, 255, 0.08);
}

.category-header.expanded {
  background: rgba(99, 102, 241, 0.15);
  border-color: rgba(99, 102, 241, 0.3);
  color: #a5b4fc;
}

.category-name {
  flex: 1;
  text-align: left;
  margin-right: 8px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.chevron {
  font-size: 0.7rem;
  transition: transform 0.3s ease;
  flex-shrink: 0;
}

.category-header.expanded .chevron {
  transform: rotate(180deg);
}

.tools-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s cubic-bezier(0.4, 0, 0.2, 1), padding 0.3s ease;
  padding: 0 8px;
}

.tools-list.open {
  max-height: 500px; /* arbitrary large value for transition */
  padding: 8px 8px;
}

.tool-btn {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  width: 100%;
  padding: 10px 14px;
  border-radius: 10px;
  color: var(--text-secondary);
  transition: all 0.2s ease;
  background: transparent;
  border: none;
  cursor: pointer;
  text-align: left;
}

.tool-btn:hover {
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-primary);
}

.tool-btn.active {
  background: var(--accent-color);
  color: white;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
  transform: translateX(4px);
}

.tool-btn .icon {
  font-size: 1.2rem;
  margin-right: 12px;
  width: 24px;
  text-align: center;
}

.tool-btn .label {
  font-size: 0.85rem;
  font-weight: 500;
  white-space: normal;
  line-height: 1.2;
}
</style>
