<template>
  <div class="book-card" :class="{ completed: book.completed, favorite: book.favorite }">
    <div class="book-info">
      <h3>
        {{ book.title }}
        <span v-if="book.favorite" class="favorite-star">⭐</span>
      </h3>
      <p class="author">{{ book.author }}</p>
      <p class="genre">{{ book.genre }}</p>
    </div>

    <div class="book-actions">
      <!-- Рейтинг звёздами (только для прочитанных) -->
      <div v-if="book.completed" class="rating">
        <span
          v-for="star in 5"
          :key="star"
          @click="$emit('rate', star)"
          class="star"
        >
          {{ star <= book.rating ? '★' : '☆' }}
        </span>
      </div>

      <!-- Кнопки действий -->
      <button
        @click="$emit('toggle')"
        class="btn"
        :class="book.completed ? 'btn-secondary' : 'btn-primary'"
      >
        {{ book.completed ? 'Не прочитана' : 'Прочитана' }}
      </button>

      <button @click="$emit('toggle-favorite')" class="btn" :class="book.favorite ? 'btn-favorite' : 'btn-outline'">
        {{ book.favorite ? '❤️ В избранном' : '🤍 В избранное' }}
      </button>

      <button @click="$emit('delete')" class="btn btn-danger">🗑 Удалить</button>
    </div>
  </div>
</template>

<script setup>
defineProps(['book'])
defineEmits(['toggle', 'delete', 'rate', 'toggle-favorite'])
</script>

<style scoped>
.book-card {
  background: white;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s;
  border-left: 4px solid transparent;
}

.book-card.completed {
  background: #f0f7f0;
  opacity: 0.9;
  border-left-color: #4CAF50;
}

.book-card.favorite {
  background: #fff9e6;
  border-left-color: #ffc107;
}

.book-info {
  flex: 1;
}

.book-info h3 {
  margin-bottom: 4px;
  color: #333;
  display: flex;
  align-items: center;
  gap: 8px;
}

.favorite-star {
  font-size: 1.2em;
  color: #ffc107;
}

.author {
  color: #666;
  font-size: 0.9em;
  margin-bottom: 4px;
}

.genre {
  background: #e0e0e0;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.8em;
  display: inline-block;
}

.book-actions {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
  justify-content: flex-end;
}

.rating {
  display: flex;
  gap: 2px;
}

.rating span {
  font-size: 20px;
  cursor: pointer;
  color: gold;
  transition: transform 0.2s;
}

.rating span:hover {
  transform: scale(1.2);
}

.btn {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85em;
  transition: all 0.3s;
}

.btn-primary {
  background: #4CAF50;
  color: white;
}
.btn-primary:hover {
  background: #45a049;
}

.btn-secondary {
  background: #2196F3;
  color: white;
}
.btn-secondary:hover {
  background: #1e87db;
}

.btn-favorite {
  background: #ffc107;
  color: #333;
}
.btn-favorite:hover {
  background: #ffb300;
}

.btn-outline {
  background: white;
  color: #666;
  border: 1px solid #ddd;
}
.btn-outline:hover {
  background: #f5f5f5;
}

.btn-danger {
  background: #f44336;
  color: white;
}
.btn-danger:hover {
  background: #da190b;
}
</style>