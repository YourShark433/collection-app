<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Моя коллекция</h1>
    
    <div class="row">
      <div class="col-md-8 offset-md-2">
        <form @submit.prevent="addItem" class="card p-4 mb-4 shadow-sm">
          <div class="mb-3">
            <input
              v-model="newItem.title"
              type="text"
              class="form-control"
              placeholder="Название"
              required
            />
          </div>
          <div class="mb-3">
            <textarea
              v-model="newItem.description"
              class="form-control"
              rows="3"
              placeholder="Описание"
            ></textarea>
          </div>
          <div class="mb-3">
            <input
              v-model="newItem.image"
              type="text"
              class="form-control"
              placeholder="Ссылка на изображение"
            />
          </div>
          <div class="d-flex gap-2">
            <button type="submit" class="btn btn-primary">Добавить</button>
            <button type="button" @click="clearForm" class="btn btn-secondary">Очистить</button>
          </div>
        </form>
      </div>
    </div>

    <div class="row mb-4">
      <div class="col-md-6 offset-md-3">
        <div class="d-flex gap-2">
          <button 
            @click="currentFilter = 'all'" 
            class="btn" 
            :class="currentFilter === 'all' ? 'btn-primary' : 'btn-outline-secondary'"
          >
            Все
          </button>
          <button 
            @click="currentFilter = 'favorites'" 
            class="btn" 
            :class="currentFilter === 'favorites' ? 'btn-primary' : 'btn-outline-secondary'"
          >
            Избранное
          </button>
          <button 
            @click="sortOrder = sortOrder === 'asc' ? 'desc' : 'asc'" 
            class="btn btn-outline-secondary ms-auto"
          >
            Сортировка {{ sortOrder === 'asc' ? '↑' : '↓' }}
          </button>
        </div>
      </div>
    </div>

    <div class="row">
      <div v-for="item in filteredAndSortedItems" :key="item.id" class="col-md-4 mb-4">
        <div class="card h-100 shadow-sm">
          <img 
            v-if="item.image" 
            :src="item.image" 
            class="card-img-top" 
            alt="Изображение"
            style="height: 200px; object-fit: cover;"
          />
          <div v-else class="card-img-top bg-secondary d-flex align-items-center justify-content-center" style="height: 200px;">
            <span class="text-white">Нет изображения</span>
          </div>
          <div class="card-body">
            <h5 class="card-title">{{ item.title }}</h5>
            <p class="card-text text-muted">{{ item.description || 'Нет описания' }}</p>
          </div>
          <div class="card-footer bg-transparent d-flex justify-content-between">
            <button 
              @click="toggleFavorite(item.id)" 
              class="btn btn-sm"
              :class="item.favorite ? 'btn-warning' : 'btn-outline-warning'"
            >
              {{ item.favorite ? '★' : '☆' }} Избранное
            </button>
            <button 
              @click="removeItem(item.id)" 
              class="btn btn-sm btn-danger"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="filteredAndSortedItems.length === 0" class="text-center text-muted mt-5">
      <p>Коллекция пуста. Добавьте первый элемент!</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const items = ref([])
const newItem = ref({
  title: '',
  description: '',
  image: ''
})
const currentFilter = ref('all')
const sortOrder = ref('asc')

const loadFromStorage = () => {
  const saved = localStorage.getItem('collection')
  if (saved) {
    items.value = JSON.parse(saved)
  }
}

const saveToStorage = () => {
  localStorage.setItem('collection', JSON.stringify(items.value))
}

loadFromStorage()

const addItem = () => {
  if (newItem.value.title.trim()) {
    const item = {
      id: Date.now(),
      title: newItem.value.title,
      description: newItem.value.description,
      image: newItem.value.image,
      favorite: false
    }
    items.value.push(item)
    clearForm()
    saveToStorage()
  }
}

const clearForm = () => {
  newItem.value = {
    title: '',
    description: '',
    image: ''
  }
}

const removeItem = (id) => {
  items.value = items.value.filter(item => item.id !== id)
  saveToStorage()
}

const toggleFavorite = (id) => {
  const item = items.value.find(item => item.id === id)
  if (item) {
    item.favorite = !item.favorite
    saveToStorage()
  }
}

const filteredAndSortedItems = computed(() => {
  let result = items.value
  
  if (currentFilter.value === 'favorites') {
    result = result.filter(item => item.favorite)
  }
  
  result = [...result].sort((a, b) => {
    if (sortOrder.value === 'asc') {
      return a.title.localeCompare(b.title)
    } else {
      return b.title.localeCompare(a.title)
    }
  })
  
  return result
})
</script>

<style scoped>
.card-img-top {
  background-color: #f8f9fa;
}

.card-footer {
  border-top: none;
}
</style>