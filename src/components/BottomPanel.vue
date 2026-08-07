<template>
  <footer class="bottom-panel" v-if="showPanel">
    <div class="properties-container">
      <h3>Propriedades de {{ toolName }}</h3>
      
      <!-- Variant Selector -->
      <div class="property-group" v-if="selectedTool === 'solid'">
        <label>Textura / Variante:</label>
        <div class="variants-list">
          <button 
            v-for="v in solidVariants" 
            :key="v.id" 
            :class="['variant-btn', { active: blockVariant === v.id }]"
            @click="$emit('update-block-variant', v.id)"
          >
            <div class="variant-preview" :class="v.id"></div>
            <span>{{ v.name }}</span>
          </button>
        </div>
      </div>

      <!-- Size Selector -->
      <div class="property-group" v-if="canResize">
        <label>Tamanho do Bloco:</label>
        <div class="size-inputs">
          <label>
            Largura (L):
            <input type="number" :value="blockWidth" @change="$emit('update-block-width', parseInt($event.target.value))" min="1" max="20" />
          </label>
          <label>
            Altura (A):
            <input type="number" :value="blockHeight" @change="$emit('update-block-height', parseInt($event.target.value))" min="1" max="20" />
          </label>
        </div>
      </div>

      <!-- Portal Settings -->
      <div class="property-group" v-if="selectedTool === 'portal'">
        <label>Conexão (Cor/ID):</label>
        <div class="size-inputs">
          <label>
            ID do Portal:
            <input type="number" :value="customProps.portalTarget" @change="$emit('update-custom-props', 'portalTarget', parseInt($event.target.value))" min="1" max="100" />
          </label>
        </div>
        <span class="portal-help">Portais com o mesmo ID estarão conectados.</span>
      </div>

      <!-- Background Settings -->
      <div class="property-group" v-if="bgSettings && bgSettings.image && selectedTool === 'background'">
        <label>Alinhamento do Fundo:</label>
        <div class="size-inputs">
          <label>
            X (Dir/Esq):
            <input type="number" :value="bgSettings.offsetX" @change="$emit('update-bg-settings', 'offsetX', parseInt($event.target.value) || 0)" />
          </label>
          <label>
            Y (Cima/Baixo):
            <input type="number" :value="bgSettings.offsetY" @change="$emit('update-bg-settings', 'offsetY', parseInt($event.target.value) || 0)" />
          </label>
          <label>
            Escala (%):
            <input type="number" :value="bgSettings.scale" @change="$emit('update-bg-settings', 'scale', parseInt($event.target.value) || 100)" min="10" max="1000" />
          </label>
        </div>
      </div>

    </div>
  </footer>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  selectedTool: String,
  blockWidth: Number,
  blockHeight: Number,
  blockVariant: String,
  customProps: { type: Object, default: () => ({}) },
  bgSettings: { type: Object, default: () => ({}) }
});

const emit = defineEmits(['update-block-width', 'update-block-height', 'update-block-variant', 'update-custom-props', 'update-bg-settings']);

const solidVariants = [
  { id: 'grass', name: 'Grama' },
  { id: 'stone', name: 'Pedra' },
  { id: 'wood', name: 'Madeira' },
  { id: 'brick', name: 'Tijolo' }
];

const toolNames = {
  solid: 'Bloco Sólido',
  eraser: 'Borracha',
  cursor: 'Cursor',
  moving: 'Bloco Empurrável',
  bouncy: 'Bloco Elástico',
  ice: 'Bloco de Gelo',
  sand: 'Areia Que Cai',
  sticky: 'Bloco Pegajoso',
  gravity: 'Muda Gravidade',
  lava: 'Lava',
  spike: 'Espinhos',
  portal: 'Portal',
  spawn: 'Nascimento (Player)',
  flag: 'Bandeira (Fim)',
  enemy: 'Inimigo Simples',
  enemy_chaser: 'Inimigo Perseguidor',
  enemy_smart: 'Inimigo Inteligente',
  enemy_shooter: 'Inimigo Atirador',
  coin: 'Moeda',
  star: 'Estrela'
};

const toolName = computed(() => {
  if (props.bgSettings && props.bgSettings.image) {
     return `${toolNames[props.selectedTool] || props.selectedTool} | Configuração de Cenário Ativa`;
  }
  return toolNames[props.selectedTool] || props.selectedTool;
});

const showPanel = computed(() => {
  const resizeableOrConfigurable = ['solid', 'moving', 'bouncy', 'ice', 'sand', 'sticky', 'gravity', 'lava', 'spike', 'portal'];
  return resizeableOrConfigurable.includes(props.selectedTool) || (props.bgSettings && props.bgSettings.image);
});

const canResize = computed(() => {
  const resizeable = ['solid', 'moving', 'bouncy', 'ice', 'sand', 'sticky', 'gravity', 'lava', 'spike'];
  return resizeable.includes(props.selectedTool);
});
</script>

<style scoped>
.bottom-panel {
  height: 120px;
  background: var(--panel-bg);
  backdrop-filter: blur(10px);
  border-top: 1px solid var(--border-color);
  padding: 16px 24px;
  z-index: 10;
  display: flex;
  align-items: center;
}

.properties-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
}

h3 {
  font-size: 0.9rem;
  color: var(--text-secondary);
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.property-group {
  display: flex;
  align-items: center;
  gap: 16px;
}
.property-group > label {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--text-primary);
  width: 130px;
}

.variants-list {
  display: flex;
  gap: 12px;
}
.variant-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background: transparent;
  border: 1px solid var(--border-color);
  padding: 6px 12px;
  border-radius: 8px;
  color: var(--text-primary);
  cursor: pointer;
  transition: all 0.2s;
}
.variant-btn:hover {
  background: rgba(255,255,255,0.05);
}
.variant-btn.active {
  border-color: var(--accent-color);
  background: rgba(99, 102, 241, 0.2);
}

.variant-preview {
  width: 16px;
  height: 16px;
  border-radius: 4px;
}
.variant-preview.grass { background: #4cd137; }
.variant-preview.stone { background: #95a5a6; }
.variant-preview.wood { background: #d35400; }
.variant-preview.brick { background: #c0392b; }

.size-inputs {
  display: flex;
  gap: 16px;
}
.size-inputs label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
  color: var(--text-primary);
}
.size-inputs input {
  width: 60px;
  padding: 4px 8px;
  border-radius: 6px;
  border: 1px solid var(--border-color);
  background: rgba(0, 0, 0, 0.2);
  color: white;
}
.portal-help {
  font-size: 0.8rem;
  color: var(--text-secondary);
  font-style: italic;
  margin-left: 12px;
}
</style>
