<script setup>
import { ref } from 'vue'
import { actions } from '../state'

const props = defineProps({ product: { type: Object, required: true } })
const qty = ref(1)

function add() {
  actions.addToCart(props.product, qty.value)
  qty.value = 1
}
</script>

<template>
  <div class="card h-100">
    <img :src="product.image" :alt="product.name" class="card-img-top product-img" />
    <div class="card-body d-flex flex-column">
      <h2 class="h6 card-title">{{ product.name }}</h2>
      <p class="card-text text-muted small">{{ product.description }}</p>
      <p class="card-text mb-1">${{ product.price.toLocaleString('es-CL') }}</p>
      <p class="card-text text-success small">En stock: {{ product.stock }}</p>
      <div class="mt-auto d-flex align-items-center gap-2">
        <input v-model.number="qty" type="number" min="1" :max="product.stock" class="form-control" style="width: 90px" />
        <button class="btn btn-primary flex-grow-1" @click="add" :disabled="qty > product.stock || product.stock === 0">
          {{ product.stock === 0 ? 'Agotado' : 'Agregar' }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.product-img {
  max-height: 180px;
  object-fit: contain;
}
</style>
