<script setup>
import { ref } from 'vue'
import heroImg from '../assets/img2.png'

const features = ref([
  { icon: '⚡', title: 'Lightning Fast', desc: 'Optimized performance for the best experience' },
  { icon: '🎨', title: 'Beautiful Design', desc: 'Modern and elegant user interface' },
  { icon: '🔒', title: 'Secure & Safe', desc: 'Enterprise-grade security for your data' },
  { icon: '📱', title: 'Responsive', desc: 'Works perfectly on all devices' },
  { icon: '🌐', title: 'Global Scale', desc: 'Accessible from anywhere in the world' },
  { icon: '💎', title: 'Premium Quality', desc: 'Only the best products and services' }
])

const stats = ref([
  { number: '10K+', label: 'Happy Customers' },
  { number: '100+', label: 'Products' },
  { number: '50+', label: 'Countries' }
])
</script>

<template>
  <div class="home-container">
    <!-- HERO SECTION -->
    <section class="hero">
      <div class="hero-content">
        <div class="hero-text">
          <h1 class="hero-title">Welcome to PrimeStore</h1>
          <p class="hero-subtitle">Your Trusted Destination for Premium Quality Products</p>
          <p class="hero-description">Discover an exceptional shopping experience with our carefully curated collection of quality products, competitive prices, and outstanding customer service.</p>
          <div class="hero-actions">
            <router-link to="/gallery" class="btn btn-primary btn-lg">
              <span>Explore Gallery</span>
              <span class="btn-arrow">→</span>
            </router-link>
            <router-link to="/register" class="btn btn-secondary btn-lg">Sign Up Free</router-link>
          </div>
        </div>
        <div class="hero-image">
          <img :src="heroImg" alt="Hero Image" loading="lazy" />
        </div>
      </div>
    </section>

    <!-- STATS SECTION -->
    <section class="stats">
      <div class="container">
        <div class="stats-grid">
          <div v-for="stat in stats" :key="stat.label" class="stat-item">
            <div class="stat-number">{{ stat.number }}</div>
            <div class="stat-label">{{ stat.label }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- FEATURES SECTION -->
    <section class="features">
      <div class="container">
        <div class="section-header">
          <h2>Why Choose PrimeStore?</h2>
          <p>Experience excellence in every aspect</p>
        </div>

        <div class="features-grid">
          <div v-for="(item, index) in features" :key="index" class="feature-card">
            <div class="feature-icon-wrapper">
              <div class="feature-icon">{{ item.icon }}</div>
            </div>
            <h3>{{ item.title }}</h3>
            <p>{{ item.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA SECTION -->
    <section class="cta">
      <div class="container">
        <h2>Ready to Get Started?</h2>
        <p>Join thousands of satisfied customers today</p>
        <router-link to="/gallery" class="btn btn-primary btn-lg">Start Shopping Now</router-link>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home-container {
  width: 100%;
  overflow-x: hidden;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* HERO SECTION */
.hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 6rem 2rem;
  min-height: 100vh;
  display: flex;
  align-items: center;
}

.hero-content {
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.hero-text {
  animation: slideInLeft 0.8s ease-out;
}

.hero-title {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  line-height: 1.2;
  letter-spacing: -1px;
}

.hero-subtitle {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: 1rem;
  opacity: 0.95;
}

.hero-description {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.9;
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
  margin-top: 2rem;
}

.hero-image {
  animation: slideInRight 0.8s ease-out;
}

.hero-image img {
  width: 100%;
  max-width: 500px;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
}

/* STATS SECTION */
.stats {
  background: white;
  padding: 4rem 2rem;
  border-bottom: 1px solid #f0f0f0;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 3rem;
  text-align: center;
}

.stat-item {
  padding: 2rem;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 800;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 1rem;
  color: #666;
  font-weight: 600;
}

/* FEATURES SECTION */
.features {
  padding: 6rem 2rem;
  background: #f8f9fa;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-header h2 {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 1rem;
  font-weight: 700;
}

.section-header p {
  font-size: 1.1rem;
  color: #666;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.feature-card {
  background: linear-gradient(135deg, #667eea 0%, #8c51c7 100%);
  padding: 2.5rem;
  border-radius: 16px;
  text-align: center;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
  border: 1px solid #f0f0f0;
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 15px 40px rgba(102, 126, 234, 0.15);
  border-color: #667eea;
}

.feature-icon-wrapper {
  margin-bottom: 1.5rem;
}

.feature-icon {
  font-size: 3rem;
  display: inline-block;
  animation: float 3s ease-in-out infinite;
}

.feature-card h3 {
  font-size: 1.3rem;
  color: #000000;
  margin-bottom: 1rem;
  font-weight: 700;
}

.feature-card p {
  color: #fffdfd;
  line-height: 1.6;
}

/* CTA SECTION */
.cta {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 5rem 2rem;
  text-align: center;
}

.cta h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  font-weight: 700;
}

.cta p {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.95;
}

/* BUTTONS */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem 2rem;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1rem;
}

.btn-lg {
  padding: 1.2rem 2.5rem;
  font-size: 1.1rem;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.6);
}

.btn-primary.btn-lg {
  background: white;
  color: #667eea;
}

.cta .btn-primary {
  background: white;
  color: #667eea;
  box-shadow: 0 5px 20px rgba(255, 255, 255, 0.3);
}

.cta .btn-primary:hover {
  box-shadow: 0 10px 30px rgba(255, 255, 255, 0.5);
}

.btn-secondary {
  background: transparent;
  color: white;
  border: 2px solid white;
}

.btn-secondary:hover {
  background: white;
  color: #667eea;
}

.btn-arrow {
  transition: transform 0.3s ease;
}

.btn:hover .btn-arrow {
  transform: translateX(4px);
}

/* ANIMATIONS */
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
}

/* RESPONSIVE */
@media (max-width: 1024px) {
  .hero-content {
    grid-template-columns: 1fr;
  }

  .hero-title {
    font-size: 2.5rem;
  }

  .hero {
    min-height: auto;
    padding: 4rem 2rem;
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 3rem 1rem;
  }

  .hero-title {
    font-size: 2rem;
  }

  .hero-subtitle {
    font-size: 1.2rem;
  }

  .hero-actions {
    flex-direction: column;
  }

  .section-header h2 {
    font-size: 1.8rem;
  }

  .features {
    padding: 3rem 1rem;
  }

  .cta {
    padding: 3rem 1rem;
  }

  .cta h2 {
    font-size: 1.8rem;
  }
}
</style>
