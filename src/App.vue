<script setup lang="ts">
import { ref } from 'vue';
import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap/dist/js/bootstrap.bundle.min.js';

import type Tarefa from './models/Tarefa';

const tarefa = ref({} as Tarefa)
const lista = ref([] as Tarefa[])

function salvaTarefa() {
  if (!tarefa.value.texto) return;
  const novaTarefa: Tarefa = {
    ...tarefa.value,
    id: Date.now(), 
    completa: !!tarefa.value.completa 
  };

  lista.value.push(novaTarefa);
  tarefa.value = {} as Tarefa;
}

function alternarStatus(id: number) {
  const tarefa = lista.value.find(item => item.id === id)
  if (tarefa) {
    tarefa.completa = !tarefa.completa
  }
}


</script>



<template>
  <div class="container">
    <div class="row">
      <div class="col">
        <form @submit.prevent="salvaTarefa">
          <div class="mb-3">
            <label for="texto" class="form-label">Texto</label>
            <input v-model="tarefa.texto" type="text" class="form-control" id="texto">
          </div>
          <div class="mb-3">
            <label for="completa" class="form-label">Completa</label>
            <input v-model="tarefa.completa" type="checkbox" class="form-check-input" id="completa">
          </div>
          <button type="submit" class="btn btn-primary">Salvar</button>
        </form>
        <table class="table mt-3">
          <thead>
            <tr>
              <th scope="col">#</th>
              <th scope="col">Texto</th>
              <th scope="col">Completa</th>
              <th scope="col">Ações</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in lista" :key="item.id">
              <th scope="row">{{ item.id }}</th>
              <td>{{ item.texto }}</td>
              <td>{{ item.completa ? 'Concluído' : 'Pendente' }}</td>
              <td>
                <button type="button" class="btn btn-secondary" @click="alternarStatus(item.id)">
                  {{ item.completa ? 'Desmarcar' : 'Marcar' }}
                </button>
              </td>
            </tr>

          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>




<style>

.container {
  margin-top: 30px;
}


form {
  margin-bottom: 30px;
}

</style>
