<template>
  <form @submit.prevent="submitForm" class="cartao formulario-grid">
    <div class="cartao-header">
      <h2>Novo Cadastro</h2>
    </div>
    
    <div class="cartao-body">
      <div class="campo">
        <label>Nome Completo</label>
        <input 
          v-model.trim="localForm.nome" 
          type="text" 
          placeholder="Ex: Ana Silva"
          :class="{ 'erro-input': erros.nome }"
          @input="limparErro('nome')"
        />
        <small v-if="erros.nome">{{ erros.nome }}</small>
      </div>

      <div class="campo">
        <label>Matrícula (6 dígitos)</label>
        <input 
          v-model.trim="localForm.matricula" 
          type="text" 
          maxlength="6"
          placeholder="Ex: 123456"
          :class="{ 'erro-input': erros.matricula }"
          @input="limparErro('matricula')"
        />
        <small v-if="erros.matricula">{{ erros.matricula }}</small>
      </div>

      <div class="campo full-width">
        <label>E-mail Institucional (@alu.ufc.br)</label>
        <input 
          v-model.trim="localForm.email" 
          type="email" 
          placeholder="usuario@alu.ufc.br"
          :class="{ 'erro-input': erros.email }"
          @input="limparErro('email')"
        />
        <small v-if="erros.email">{{ erros.email }}</small>
      </div>

      <div class="acoes full-width">
        <button type="submit" class="btn-primary">
          Cadastrar Membro
        </button>
      </div>
    </div>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['novo-membro'])

const localForm = ref({
  nome: '',
  matricula: '',
  email: ''
})

const erros = ref({})

const limparErro = (campo) => {
  if (erros.value[campo]) delete erros.value[campo]
}

const validar = () => {
  erros.value = {}
  const { nome, matricula, email } = localForm.value

  if (!nome) erros.value.nome = 'Nome é obrigatório'

  if (!matricula) erros.value.matricula = 'Matrícula é obrigatória'
  else if (!/^\d{6}$/.test(matricula)) erros.value.matricula = 'Exatamente 6 números.'

  if (!email) erros.value.email = 'E-mail é obrigatório'
  else if (!email.endsWith('@alu.ufc.br')) erros.value.email = 'Deve ser @alu.ufc.br'

  return Object.keys(erros.value).length === 0
}

const submitForm = () => {
  if (!validar()) return

  emit('novo-membro', { ...localForm.value })

  localForm.value = { nome: '', matricula: '', email: '' }
}
</script>

<style scoped>
.cartao {
  background: var(--white);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  border: 1px solid #e2e8f0;
  overflow: hidden;
  margin-bottom: 2.5rem;
}

.cartao-header {
  background: linear-gradient(135deg, var(--primary), var(--primary-dark));
  padding: 1.5rem;
}

.cartao-header h2 {
  color: var(--white);
  margin: 0;
  font-size: 1.25rem;
}

.cartao-body {
  padding: 2rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.full-width { grid-column: 1 / -1; }

.campo { display: flex; flex-direction: column; }
.campo label { font-weight: 600; margin-bottom: 0.5rem; font-size: 0.9rem; color: var(--text-main); }
.campo small { color: var(--danger); margin-top: 0.25rem; font-size: 0.85rem; }

input {
  padding: 0.75rem;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.3s ease;
  outline: none;
}

input:focus { border-color: var(--primary); box-shadow: 0 0 0 3px var(--accent); }
.erro-input { border-color: var(--danger); background-color: #fef2f2; }

.btn-primary {
  background-color: var(--primary);
  color: var(--white);
  border: none;
  padding: 1rem 2rem;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
  width: 100%;
}
.btn-primary:hover { background-color: var(--primary-dark); }

@media (max-width: 650px) {
  .cartao-body { grid-template-columns: 1fr; }
}
</style>