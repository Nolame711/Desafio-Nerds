<template>
  <div class="main-wrapper">
    <div class="container">
      <header class="header">
        <h1>Membros do <span>NERDS</span></h1>
        <p>Sistema de Gerenciamento</p>
      </header>

      <MembroForm @novo-membro="adicionarMembro" />

      <div v-if="membros.length > 0" class="limpar-container">
        <button @click="limparTudo" class="btn-link">Limpar tudo</button>
      </div>

      <MembroList 
        :membros="membros" 
        @remover="removerMembro" 
      />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import MembroForm from './components/Membro.vue'
import MembroList from './components/Lista.vue'

const CHAVE_DB = 'nerds-membros-db' 

const apiMock = {
  async criarMembro(membro) {
    const membrosAtuais = JSON.parse(localStorage.getItem(CHAVE_DB) || '[]')
    
    const novoMembro = { ...membro, id: Date.now() }
    
    membrosAtuais.push(novoMembro)
    localStorage.setItem(CHAVE_DB, JSON.stringify(membrosAtuais))
    
    return Promise.resolve(novoMembro)
  },

  listarMembros() {
    const dados = localStorage.getItem(CHAVE_DB)
    return Promise.resolve(dados ? JSON.parse(dados) : [])
  },

  limparBanco() {
    localStorage.removeItem(CHAVE_DB)
    return Promise.resolve()
  },

  async deletarMembro(id) {
    let membrosAtuais = JSON.parse(localStorage.getItem(CHAVE_DB) || '[]')
    membrosAtuais = membrosAtuais.filter(membro => membro.id !== id)
    localStorage.setItem(CHAVE_DB, JSON.stringify(membrosAtuais))
    return Promise.resolve()
  }
}

const membros = ref([])

onMounted(async () => {
  membros.value = await apiMock.listarMembros()
})

const adicionarMembro = async (dadosMembro) => {
  const novoMembro = await apiMock.criarMembro(dadosMembro)
  membros.value.push(novoMembro)
}

const removerMembro = async (id) => {
  if (confirm('Tem certeza que deseja remover este membro?')) {
    await apiMock.deletarMembro(id)
    membros.value = membros.value.filter(m => m.id !== id)
  }
}

const limparTudo = async () => {
  if(confirm('Tem certeza que deseja apagar todos os membros?')) {
    await apiMock.limparBanco()
    membros.value = [] 
  }
}
</script>

<style>
.main-wrapper {
  --primary: #0ea5e9;       
  --primary-dark: #0284c7;  
  --accent: #e0f2fe;        
  --text-main: #334155;     
  --text-light: #64748b;    
  --bg-page: #f8fafc;       
  --white: #ffffff;
  --danger: #ef4444;
  --border-radius: 12px;
  --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: var(--bg-page);
  min-height: 100vh;
  padding: 2rem 1rem;
  color: var(--text-main);
}

.container {
  max-width: 900px;
  margin: auto;
}

.header {
  text-align: center;
  margin-bottom: 2.5rem;
}

.header h1 {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--text-main);
  margin: 0;
}

.header h1 span {
  color: var(--primary);
}

.header p {
  color: var(--text-light);
  margin-top: 0.5rem;
}

.limpar-container {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 0.5rem;
}

.btn-link {
  background: none;
  border: none;
  color: var(--text-light);
  text-decoration: underline;
  cursor: pointer;
  font-size: 0.85rem;
}

.btn-link:hover {
  color: var(--danger);
}
</style>