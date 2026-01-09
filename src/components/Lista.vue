<template>
  <div class="secao-lista">
    <div class="busca-wrapper">
      <input
        v-model="busca"
        class="campo-busca"
        placeholder="🔍 Buscar por nome, matrícula ou e-mail..."
      />
    </div>

    <div class="tabela-container cartao">
      <table>
        <thead>
          <tr>
            <th>Nome</th>
            <th>Matrícula</th>
            <th>E-mail</th>
            <th style="width: 100px; text-align: center">Ações</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="membro in listaFiltrada" :key="membro.id">
            <td data-label="Nome">{{ membro.nome }}</td>
            <td data-label="Matrícula">
              <span class="tag-matricula">{{ membro.matricula }}</span>
            </td>
            <td data-label="E-mail">{{ membro.email }}</td>
            <td data-label="Ações" class="coluna-acoes">
              <button class="btn-excluir" @click="$emit('remover', membro.id)">
                Remover
              </button>
            </td>
          </tr>
          <tr v-if="listaFiltrada.length === 0">
            <td colspan="3" class="vazio">
              <div class="vazio-content">
                <span>📂</span>
                <p>Nenhum membro encontrado</p>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  membros: {
    type: Array,
    default: () => []
  }
})

defineEmits('remover')

const busca = ref('')

const listaFiltrada = computed(() => {
  const termo = busca.value.toLowerCase()
  return props.membros.filter(m =>
    m.nome.toLowerCase().includes(termo) ||
    m.matricula.includes(termo) ||
    m.email.toLowerCase().includes(termo)
  )
})
</script>

<style scoped>
.cartao {
  background: var(--white);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  border: 1px solid #e2e8f0;
  overflow: hidden;
}

.busca-wrapper { margin-bottom: 1.5rem; }
.campo-busca {
  width: 100%;
  padding: 1rem;
  border-radius: var(--border-radius);
  border: 1px solid #cbd5e1;
  box-shadow: var(--shadow);
  outline: none;
}
.campo-busca:focus { border-color: var(--primary); }

.tabela-container { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; }
thead { background-color: #f1f5f9; }
th {
  text-transform: uppercase;
  font-size: 0.75rem;
  letter-spacing: 0.05em;
  color: var(--text-light);
  padding: 1rem;
  text-align: left;
  font-weight: 700;
}
td { padding: 1rem; border-top: 1px solid #e2e8f0; color: var(--text-main); }

.tag-matricula {
  background-color: var(--accent);
  color: var(--primary-dark);
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 600;
}

.vazio { text-align: center; padding: 3rem; color: var(--text-light); }
.vazio-content span { font-size: 2rem; display: block; margin-bottom: 0.5rem; }

@media (max-width: 650px) {
  table, thead, tbody, th, td, tr { display: block; }
  thead { display: none; }
  tr { margin-bottom: 1rem; border-bottom: 2px solid #f1f5f9; padding-bottom: 1rem; }
  tr:last-child { border-bottom: none; }
  td { border: none; padding: 0.5rem 1rem; padding-left: 40%; position: relative; display: flex; align-items: center; }
  td::before {
    content: attr(data-label);
    position: absolute; left: 1rem; width: 35%;
    font-weight: 700; color: var(--primary); font-size: 0.85rem; text-transform: uppercase;
  }
  .tag-matricula { display: inline-block; }
}

.coluna-acoes {
  text-align: center;
}

.btn-excluir {
  background-color: transparent;
  border: 1px solid var(--danger);
  color: var(--danger);
  padding: 0.4rem 0.8rem;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 600;
  transition: all 0.2s;
}

.btn-excluir:hover {
  background-color: var(--danger);
  color: #fff;
}

@media (max-width: 650px) {
  .coluna-acoes {
    text-align: left;
    padding-left: 40% !important; 
  }
}
</style>