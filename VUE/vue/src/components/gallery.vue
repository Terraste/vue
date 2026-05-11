<script setup>
import { ref, computed } from 'vue'
import BuyModal from './BuyModal.vue'
 
const selectedImage = ref(null)
const buyingItem = ref(null)
const filterTag = ref('all')

const images = ref([
  { id: 1, title: 'Black Lamborghini Aventador', category: 'sport car', url: 'sport car/Black Lamborghini Aventador.png',price: '2.06 Billion RWF' },
  { id: 2, title: 'Black Aventador 770 hp', category: 'sport car', url: 'sport car/Black Aventador 770 hp.png',price: '2.01 Billion RWF' },
  { id: 3, title: 'Bugatti Chiron', category: 'sport car', url: 'sport car/Bugatti Chiron.png',price: '4.8 Billion RWF' },
  { id: 4, title: 'BMW 3 G20', category: 'saloon car', url: 'saloon car/BMW 3 G20.png',price: '58 Million RWF' },
  { id: 5, title: 'BMW iX1', category: 'saloon car', url: 'saloon car/BMW iX1.png',price: '75 Million RWF' },
  { id: 6, title: 'BMW X7 G07', category: 'saloon car', url: 'saloon car/BMW X7 G07.png',price: '150 Million RWF' },
  { id: 7, title: 'BMW Z3 Roadster', category: 'saloon car', url: 'saloon car/BMW Z3 Roadster.png',price: '45 Million RWF' },
  { id: 8, title: 'Bugatti Veyron 16.4', category: 'sport car', url: 'sport car/Bugatti Veyron 16.4.png',price: '3.2 Billion RWF' },
  { id: 9, title: 'Chevrolet Corvette ZR1', category: 'sport car', url: 'sport car/Chevrolet Corvette ZR1.png',price: '254 Million RWF' },
  { id: 10, title: 'Ferrari 812 Superfast', category: 'sport car', url: 'sport car/Ferrari 812 Superfast.png',price: '570 Million RWF' },
  { id: 11, title: 'Lamborghini Aventador LP 780-4 Ultimae', category: 'sport car', url: 'sport car/Lamborghini Aventador LP 780-4 Ultimae.png',price: '' },
  { id: 12, title: 'Land Rover Range Rover', category: 'saloon car', url: 'saloon car/Land Rover Range Rover.png',price: '140 Million RWF' },
  { id: 13, title: 'Lexus LX 600', category: 'saloon car', url: 'saloon car/Lexus LX 600.png',price: '130 Million RWF' },
  { id: 14, title: 'Maserati Alfieri', category: 'saloon car', url: 'saloon car/Maserati Alfieri.png',price: '250 Million RWF' },
  { id: 15, title: 'Lamborghini Aventador', category: 'sport car', url: 'sport car/Lamborghini Aventador.png',price: '1.04 Billion RWF' },
  { id: 16, title: 'LP 750-4 Superveloce', category: 'sport car', url: 'sport car/LP 750-4 Superveloce.png',price: '1.01 Billion RWF' },
  { id: 17, title: 'Porsche 911 GT2 RS', category: 'sport car', url: 'sport car/Porsche 911 GT2 RS.png',price: '2.8 Billion RWF' },
  { id: 18, title: 'Tesla Model Y', category: 'saloon car', url: 'saloon car/Tesla Model Y.png',price: '58 Million RWF' },
  { id: 19, title: 'Xiaomi SU7', category: 'saloon car', url: 'saloon car/Xiaomi SU7.png',price: '75 Million RWF' },
  { id: 20, title: 'Curtail Side Truck', category: 'trucks', url: 'trucks/curtail side truck.png',price: '150 Million RWF' },
  { id: 21, title: 'DAF CF', category: 'trucks', url: 'trucks/DAF CF.png',price: '45 Million RWF' },
  { id: 22, title: 'Yangwang U9', category: 'sport car', url: 'sport car/Yangwang U9.png',price: '670 Million RWF' },
  { id: 23, title: 'Hino 700', category: 'trucks', url: 'trucks/Hino 700.png', price: '140 Million RWF' },
  { id: 24, title: 'Kenworth T880', category: 'trucks', url: 'trucks/Kenworth T880.png', price: '130 Million RWF' },
  { id: 25, title: 'Scania Truck', category: 'trucks', url: 'trucks/Scania truck.png', price: '250 Million RWF' },
  { id: 26, title: 'Snowplow Truck', category: 'trucks', url: 'trucks/snowplow truck.png', price: '100 Million RWF' },
  { id: 27, title: 'Tractor Trailer', category: 'trucks', url: 'trucks/tractor trail.png',price: '200 Million RWF' },
  { id: 28, title: 'Volvo FMX', category: 'trucks', url: 'trucks/Volvo FMX.png',price: '180 Million RWF' }
])

const categories = ref(['all', 'sport car', 'saloon car', 'trucks',])

const filteredImages = computed(() => {
  if (filterTag.value === 'all') return images.value
  return images.value.filter(img => img.category === filterTag.value)
})

const handlePurchase = (item) => {
  console.log('Purchase completed for:', item.title)
  // Add your purchase logic here (API call, cart management, etc.)
}
</script>

<template>
  <div class="gallery-container">
    <section class="gallery-hero">
      <div class="container">
        <h1>Gallery</h1>
        <p class="subtitle">Explore our collection of stunning images</p>
      </div>
    </section>

    <section class="gallery-content">
      <div class="container">
        <div class="filter-buttons">
          <button 
            v-for="category in categories" 
            :key="category"
            @click="filterTag = category"
            :class="['filter-btn', { active: filterTag === category }]"
          >
            {{ category.charAt(0).toUpperCase() + category.slice(1) }}
          </button>
        </div>

        <div class="gallery-grid">
          <div 
            v-for="image in filteredImages" 
            :key="image.id" 
            class="gallery-item"
            @click="selectedImage = image"
          >
            <div class="gallery-image-wrapper">
              <img :src="image.url" :alt="image.title" loading="lazy" />
              <div class="gallery-overlay">
                <span class="view-icon">👁️</span>
              </div>
            </div>
            <div class="gallery-info">
              <h3 style="color: white;">{{ image.title }}</h3>
              <h5 style="color: white;">Price</h5>
              <p style="color: white;">{{ image.price }}</p>
              <button class="buy-btn" @click="buyingItem = image">Buy Now</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Lightbox Modal -->
    <div v-if="selectedImage" class="lightbox" @click="selectedImage = null">
      <div class="lightbox-content" @click.stop>
        <button class="close-btn" @click="selectedImage = null">✕</button>
        <img :src="selectedImage.url" :alt="selectedImage.title" />
        <div class="lightbox-info">
          <h2>{{ selectedImage.title }}</h2>
          <p>{{ selectedImage.category }}</p>
        </div>
      </div>
    </div>

    <!-- Buy Modal -->
    <BuyModal 
      :image="buyingItem" 
      :is-open="!!buyingItem" 
      @close="buyingItem = null"
      @purchase="handlePurchase"
    />
  </div>
</template>

<style scoped>
.gallery-container {
  width: 100%;
}

.container {
  max-width: 1500px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* Hero Section */
.gallery-hero {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
  padding: 4rem 2rem;
  text-align: center;
  position: relative;
  overflow: hidden;

}

.gallery-hero::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -10%;
  width: 900px;
  height: 900px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 50%;
  animation: float 20s infinite ease-in-out;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(30px); }
}

.gallery-hero h1 {
  font-size: 3rem;
  margin-bottom: 0.5rem;
  position: relative;
  z-index: 1;
}

.subtitle {
  font-size: 1.2rem;
  opacity: 0.95;
  position: relative;
  z-index: 1;
}

/* Gallery Content */
.gallery-content {
  padding: 3rem 2rem;
  background: #000000;
}

/* Filter Buttons */
.filter-buttons {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 0.75rem 1.5rem;
  background: white;
  border: 2px solid #ddd;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.3s ease;
  color: #666;
}

.filter-btn:hover {
  border-color: #ff6b6b;
  color: #ff6b6b;
}

.filter-btn.active {
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
  border-color: transparent;
  box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
}

/* Gallery Grid */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  animation: fadeIn 0.6s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* Gallery Items */
.gallery-item {
  background: black;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
  border: 1px solid #e0e0e0;
}

.gallery-item:hover {
  transform: translateY(-8px);
  box-shadow: 0 15px 40px white;
}

.gallery-image-wrapper {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
  background: black;
}

.gallery-image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.gallery-item:hover .gallery-image-wrapper img {
  transform: scale(1.1);
}

.gallery-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.gallery-item:hover .gallery-overlay {
  opacity: 1;
}

.view-icon {
  font-size: 2.5rem;
  animation: zoomIn 0.3s ease-out;
}

@keyframes zoomIn {
  from {
    transform: scale(0.5);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.gallery-info {
  padding: 1.5rem;
}

.gallery-info h3 {
  color: #ffffff;
  margin: 0 0 0.5rem 0;
  font-size: 1.1rem;
}

.buy-btn {
  width: 100%;
  padding: 0.75rem;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
}

.buy-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
}

.buy-btn:active {
  transform: translateY(0);
}

.category-badge {
  display: inline-block;
  background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 15px;
  font-size: 0.8rem;
  margin: 0;
  font-weight: 600;
}

/* Lightbox */
.lightbox {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease-out;
  padding: 1rem;
}

.lightbox-content {
  position: relative;
  max-width: 90%;
  max-height: 90vh;
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
}

.lightbox-content img {
  width: 100%;
  height: auto;
  max-height: 70vh;
  object-fit: contain;
}

.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  font-size: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  z-index: 10;
}

.close-btn:hover {
  background: rgba(0, 0, 0, 0.9);
}

.lightbox-info {
  padding: 1.5rem;
  background: white;
}

.lightbox-info h2 {
  color: #333;
  margin: 0 0 0.5rem 0;
}

.lightbox-info p {
  color: #666;
  margin: 0;
}

@media (max-width: 768px) {
  .gallery-hero h1 {
    font-size: 2rem;
  }
  
  .gallery-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
  }
  
  .gallery-image-wrapper {
    height: 150px;
  }
  
  .lightbox-content {
    max-width: 95%;
  }
}
</style>
