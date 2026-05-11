<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
  image: Object,
  isOpen: Boolean
})

const emit = defineEmits(['close', 'purchase'])

const handlePurchase = () => {
  emit('purchase', props.image)
  emit('close')
}
</script>

<template>
  <div v-if="isOpen" class="buy-modal-overlay" @click="$emit('close')">
    <div class="buy-modal" @click.stop>
      <button class="modal-close-btn" @click="$emit('close')">✕</button>
      
      <div class="modal-content">
        <div class="modal-image">
          <img :src="image.url" :alt="image.title" />
        </div>
        
        <div class="modal-details">
          <h2>{{ image.title }}</h2>
          <p class="category">{{ image.category }}</p>
          <div class="price-section">
            <p class="price">{{ image.price }}</p>
          </div>
          <div class="modal-buttons">
            <button class="btn-cancel" @click="$emit('close')">Cancel</button>
            <button class="btn-purchase" @click="handlePurchase">Complete Purchase</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.buy-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 1rem;
}

.buy-modal {
  background: white;
  border-radius: 12px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  max-width: 600px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
}

.modal-close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: #f0f0f0;
  border: none;
  width: 35px;
  height: 35px;
  border-radius: 50%;
  font-size: 1.3rem;
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 10;
}

.modal-close-btn:hover {
  background: #e0e0e0;
}

.modal-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  padding: 2rem;
}

.modal-image {
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f8f9fa;
  border-radius: 8px;
  overflow: hidden;
  height: 300px;
}

.modal-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.modal-details {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.modal-details h2 {
  color: #333;
  margin: 0 0 0.5rem 0;
  font-size: 1.5rem;
}

.category {
  color: #999;
  margin: 0 0 1.5rem 0;
  font-size: 0.9rem;
  text-transform: capitalize;
}

.price-section {
  margin: 1rem 0;
}

.price {
  font-size: 2rem;
  color: #ff6b6b;
  font-weight: 700;
  margin: 0;
}

.quantity-section {
  margin: 1.5rem 0;
}

.quantity-section label {
  display: block;
  margin-bottom: 0.5rem;
  color: #333;
  font-weight: 600;
}

.quantity-input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.quantity-input:focus {
  outline: none;
  border-color: #ff6b6b;
}

.modal-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.btn-cancel,
.btn-purchase {
  flex: 1;
  padding: 0.75rem 1rem;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-cancel {
  background: #f0f0f0;
  color: #333;
}

.btn-cancel:hover {
  background: #e0e0e0;
}

.btn-purchase {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
}

.btn-purchase:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
}

.btn-purchase:active {
  transform: translateY(0);
}

@media (max-width: 600px) {
  .modal-content {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }

  .modal-image {
    height: 250px;
  }

  .modal-details h2 {
    font-size: 1.2rem;
  }

  .price {
    font-size: 1.5rem;
  }
}
</style>
