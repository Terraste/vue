<script setup>
import { ref } from 'vue'

const teamMembers = ref([
  { id: 1, name: 'Terraste', role: 'Lead Developer', icon: '👩‍💻' },
  { id: 2, name: 'Denyse', role: 'UI/UX Designer', icon: '🎨' },
  { id: 3, name: 'Mucyo', role: 'Product Manager', icon: '📊' },
  { id: 4, name: 'James', role: 'DevOps Engineer', icon: '⚙️' }
])

const features = ref([
  { title: 'Fast Performance', description: 'Optimized for speed and efficiency', icon: '⚡' },
  { title: 'Responsive Design', description: 'Works seamlessly on all devices', icon: '📱' },
  { title: 'User Friendly', description: 'Intuitive interface for all users', icon: '👥' },
  { title: 'Secure', description: 'Enterprise-grade security features', icon: '🔒' }
])

const values = ref([
  { icon: '💡', title: 'Innovation', desc: 'We constantly push boundaries and embrace new technologies' },
  { icon: '⭐', title: 'Quality', desc: 'Excellence is not an act but a habit in everything we do' },
  { icon: '🤝', title: 'Collaboration', desc: 'We believe in the power of teamwork and open communication' },
  { icon: '✨', title: 'Integrity', desc: 'We operate with honesty and transparency in all our dealings' }
])
</script>

<template>
  <div class="about-container">
    <!-- HERO SECTION -->
    <section class="about-hero">
      <div class="hero-overlay"></div>
      <div class="container">
        <h1>About PrimeStore</h1>
        <p class="tagline">Excellence in Everything We Do</p>
      </div>
    </section>

    <!-- STORY SECTION -->
    <section class="story-section">
      <div class="container">
        <div class="story-grid">
          <div class="story-content">
            <h2>Our Story</h2>
            <p>
              We are a passionate team dedicated to creating innovative solutions that make a real difference. Founded on the principles of excellence and user-centric design, we have been building remarkable applications since day one.
            </p>
            <p>
              At PrimeStore, we believe that quality products and exceptional service go hand in hand. Our commitment to excellence drives everything we do, from product selection to customer support.
            </p>
          </div>
          <div class="story-content">
            <h2>Our Mission</h2>
            <p>
              Our mission is to provide seamless and intuitive digital experiences using cutting-edge technologies. We believe in the power of technology to solve real-world problems and improve people's lives.
            </p>
            <p>
              We're dedicated to making online shopping effortless, secure, and enjoyable for everyone. Every decision we make is guided by our commitment to our customers' satisfaction and success.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- FEATURES SECTION -->
    <section class="features-section">
      <div class="container">
        <div class="section-header">
          <h2>What Makes Us Different</h2>
          <p>Discover what sets PrimeStore apart</p>
        </div>
        <div class="features-grid">
          <div v-for="feature in features" :key="feature.title" class="feature-card">
            <div class="feature-icon">{{ feature.icon }}</div>
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.description }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- VALUES SECTION -->
    <section class="values-section">
      <div class="container">
        <div class="section-header">
          <h2>Our Core Values</h2>
          <p>Principles that guide our path</p>
        </div>
        <div class="values-grid">
          <div v-for="value in values" :key="value.title" class="value-card">
            <div class="value-icon">{{ value.icon }}</div>
            <h3>{{ value.title }}</h3>
            <p>{{ value.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- TEAM SECTION -->
    <section class="team-section">
      <div class="container">
        <div class="section-header">
          <h2>Meet Our Team</h2>
          <p>Talented individuals with a shared vision</p>
        </div>
        <div class="team-grid">
          <div v-for="member in teamMembers" :key="member.id" class="team-card">
            <div class="member-avatar">{{ member.icon }}</div>
            <h3>{{ member.name }}</h3>
            <p class="member-role">{{ member.role }}</p>
            <div class="member-social">
              <a href="#" class="social-icon">f</a>
              <a href="#" class="social-icon">t</a>
              <a href="#" class="social-icon">in</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA SECTION -->
    <section class="cta-section">
      <div class="container">
        <h2>Join Us on This Photos</h2>
        <p>Experience the PrimeStore difference today</p>
        <router-link to="/gallery" class="btn btn-primary">Explore Our Photos</router-link>
      </div>
    </section>
  </div>
</template>

<style scoped>
.about-container {
  width: 100%;
  overflow-x: hidden;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-header h2 {
  font-size: 2.5rem;
  color: #ffffff;
  margin-bottom: 1rem;
  font-weight: 700;
}

.section-header p {
  font-size: 1.1rem;
  color: #ffffff;
}

/* HERO SECTION */
.about-hero {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 6rem 2rem;
  text-align: center;
  position: relative;
  overflow: hidden;
  min-height: 60vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M30 0L30 60M0 30L60 30' stroke='rgba(255,255,255,0.05)' stroke-width='2'/%3E%3C/svg%3E");
  z-index: 1;
}

.about-hero .container {
  position: relative;
  z-index: 2;
}

.about-hero h1 {
  font-size: 3.5rem;
  margin-bottom: 1rem;
  font-weight: 800;
  line-height: 1.2;
}

.tagline {
  font-size: 1.3rem;
  opacity: 0.95;
}

/* STORY SECTION */
.story-section {
  padding: 6rem 2rem;
  background: rgb(0, 0, 0);
  color: white;
}

.story-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
}

.story-content {
  animation: fadeInUp 0.8s ease-out;
}

.story-content h2 {
  font-size: 2rem;
  color: #ffffff;
  margin-bottom: 1.5rem;
  font-weight: 700;
}

.story-content p {
  color: #ffffff;
  line-height: 1.8;
  margin-bottom: 1.5rem;
  font-size: 1.05rem;
}

/* FEATURES SECTION */
.features-section {
  padding: 6rem 2rem;
  background: #000000;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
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


/* VALUES SECTION */
.values-section {
  padding: 6rem 2rem;
  background: rgb(0, 0, 0);
}

.values-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
}

.value-card {
  padding: 2.5rem;
  border-radius: 16px;
  text-align: center;
  background: linear-gradient(135deg, #667eea 0%, #8c51c7 100%);
  border: 1px solid rgba(102, 126, 234, 0.1);
  transition: all 0.3s ease;
}

.value-card:hover {
  border-color: #667eea;
  background: linear-gradient(135deg, #667eea 0%, #8c51c7 100%);
  transform: translateY(-4px);
}

.value-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
  display: inline-block;
   animation: float 6s ease-in-out infinite;
}

.value-card h3 {
  font-size: 1.3rem;
  color: #000000;
  margin-bottom: 1rem;
  font-weight: 700;
}

.value-card p {
  color: #ffffff;
  line-height: 1.6;
  font-size: 0.95rem;
}

/* TEAM SECTION */
.team-section {
  padding: 6rem 2rem;
  background: #000000;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 3rem;
}

.team-card {
  background: rgb(128, 24, 226);
  padding: 2.5rem;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  border: 1px solid #f0f0f0;
}

.team-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 15px 40px rgba(255, 255, 255, 0.15);
}

.member-avatar {
  font-size: 3.5rem;
  margin-bottom: 1rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
}

.team-card h3 {
  font-size: 1.3rem;
  color: #000000;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.member-role {
  color: #ffffff;
  font-weight: 600;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
}

.member-social {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
}

.social-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 35px;
  height: 35px;
  background: #f0f0f0;
  border-radius: 50%;
  text-decoration: none;
  color: #667eea;
  transition: all 0.3s ease;
  font-weight: 600;
  font-size: 0.8rem;
}

.social-icon:hover {
  background: #667eea;
  color: white;
}

/* CTA SECTION */
.cta-section {
  padding: 5rem 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  text-align: center;
}

.cta-section h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  font-weight: 700;
}

.cta-section p {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  opacity: 0.95;
}

.btn {
  display: inline-block;
  padding: 1.2rem 2.5rem;
  background: white;
  color: #667eea;
  border-radius: 12px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 5px 20px rgba(255, 255, 255, 0.3);
}

.btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(255, 255, 255, 0.5);
}

/* ANIMATIONS */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .about-hero {
    padding: 3rem 1rem;
    min-height: auto;
  }

  .about-hero h1 {
    font-size: 2.5rem;
  }

  .story-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .story-content h2 {
    font-size: 1.5rem;
  }

  .section-header h2 {
    font-size: 2rem;
  }

  .team-grid {
    gap: 1.5rem;
  }
}
</style>
