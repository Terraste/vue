<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  password: '',
  confirmPassword: ''
})

const errors = ref({})
const isLoading = ref(false)
const registrationSuccess = ref(false)

const validateForm = () => {
  errors.value = {}
  
  if (!form.value.name.trim()) {
    errors.value.name = 'Name is required'
  }
  if (!form.value.email.trim()) {
    errors.value.email = 'Email is required'
  }
  if (form.value.password.length < 6) {
    errors.value.password = 'Password must be at least 6 characters'
  }
  if (form.value.password !== form.value.confirmPassword) {
    errors.value.confirmPassword = 'Passwords do not match'
  }
  
  return Object.keys(errors.value).length === 0
}

const handleRegister = async () => {
  if (!validateForm()) return
  
  isLoading.value = true
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1500))
    registrationSuccess.value = true
    form.value = { name: '', email: '', password: '', confirmPassword: '' }
    setTimeout(() => {
      registrationSuccess.value = false
    }, 3000)
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <section class="register-section">
    <div class="register-container">
      <div class="register-box">
        <div class="register-header">
          <h1>Create Account</h1>
          <p>Join our community today</p>
        </div>
        
        <div v-if="registrationSuccess" class="success-message">
          <span class="success-icon">✓</span>
          Account created successfully! Welcome aboard.
        </div>
        
        <form @submit.prevent="handleRegister" class="register-form">
          <div class="form-group">
            <label for="name">
              <span class="label-icon">👤</span>
              Full Name
            </label>
            <input 
              v-model="form.name" 
              id="name" 
              type="text" 
              placeholder="Full Name"
              :class="{ error: errors.name }"
              :disabled="isLoading"
              required 
            />
            <span v-if="errors.name" class="error-text">{{ errors.name }}</span>
          </div>
          
          <div class="form-group">
            <label for="email">
              <span class="label-icon">✉️</span>
              Email Address
            </label>
            <input 
              v-model="form.email" 
              id="email" 
              type="email" 
              placeholder="your@email.com"
              :class="{ error: errors.email }"
              :disabled="isLoading"
              required 
            />
            <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
          </div>
          
          <div class="form-group">
            <label for="password">
              <span class="label-icon">🔒</span>
              Password
            </label>
            <input 
              v-model="form.password" 
              id="password" 
              type="password" 
              placeholder="••••••"
              :class="{ error: errors.password }"
              :disabled="isLoading"
              required 
            />
            <span v-if="errors.password" class="error-text">{{ errors.password }}</span>
            <span class="password-hint">At least 6 characters</span>
          </div>
          
          <div class="form-group">
            <label for="confirm-password">
              <span class="label-icon">🔐</span>
              Confirm Password
            </label>
            <input 
              v-model="form.confirmPassword" 
              id="confirm-password" 
              type="password" 
              placeholder="••••••"
              :class="{ error: errors.confirmPassword }"
              :disabled="isLoading"
              required 
            />
            <span v-if="errors.confirmPassword" class="error-text">{{ errors.confirmPassword }}</span>
          </div>
          
          <div class="terms-checkbox">
            <input type="checkbox" id="terms" required />
            <label for="terms" class="terms-label">
              I agree to the <a href="#">Terms & Conditions</a>
            </label>
          </div>
          
          <button type="submit" class="submit-btn" :disabled="isLoading">
            <span v-if="!isLoading">Create Account</span>
            <span v-else>Creating account...</span>
          </button>
        </form>
        
        <div class="register-footer">
          <p>Already have an account?
            <router-link to="/login">Login </router-link>
          </p>
        </div>
      </div>
      
      <div class="register-illustration">
        <div class="illustration-content">
          <div class="illustration-steps">
            <div class="step">
              <div class="step-number">1</div>
              <p>Sign Up</p>
            </div>
            <div class="step-arrow">→</div>
            <div class="step">
              <div class="step-number">2</div>
              <p>Verify</p>
            </div>
            <div class="step-arrow">→</div>
            <div class="step">
              <div class="step-number">3</div>
              <p>Explore</p>
            </div>
          </div>
          <p class="illustration-text">Get started in just 3 simple steps</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.register-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #4caf50 0%, #45a049 100%);
  padding: 2rem;
}

.register-container {
  max-width: 1000px;
  width: 100%;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  align-items: center;
}

.register-box {
  background: white;
  border-radius: 16px;
  padding: 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.6s ease-out;
}

.register-header {
  margin-bottom: 2rem;
  text-align: center;
}

.register-header h1 {
  color: #333;
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.register-header p {
  color: #999;
  font-size: 1rem;
}

.success-message {
  background: #efeef5;
  color: #4caf50;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  border-left: 4px solid #4caf50;
  animation: slideInDown 0.3s ease-out;
}

.success-icon {
  font-size: 1.25rem;
  font-weight: bold;
}

.register-form {
  margin-bottom: 1.5rem;
}

.form-group {
  margin-bottom: 1.5rem;
  position: relative;
}

label {
  display: block;
  margin-bottom: 0.75rem;
  font-weight: 600;
  color: #333;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.label-icon {
  font-size: 1.2rem;
}

input[type="text"],
input[type="email"],
input[type="password"] {
  width: 100%;
  padding: 0.875rem 1rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: all 0.3s ease;
  font-family: inherit;
}

input[type="text"]:focus,
input[type="email"]:focus,
input[type="password"]:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.1);
}

input.error {
  border-color: #ff6b6b;
}

input:disabled {
  background: #f5f5f5;
  cursor: not-allowed;
}

input::placeholder {
  color: #ccc;
}

.error-text {
  color: #ff6b6b;
  font-size: 0.85rem;
  display: block;
  margin-top: 0.25rem;
}

.password-hint {
  color: #999;
  font-size: 0.85rem;
  display: block;
  margin-top: 0.25rem;
}

.terms-checkbox {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.terms-checkbox input[type="checkbox"] {
  width: auto;
  cursor: pointer;
}

.terms-label {
  display: inline;
  margin: 0;
  font-weight: 500;
  cursor: pointer;
  color: #666;
}

.terms-label a {
  color: #4caf50;
  text-decoration: none;
  transition: color 0.3s ease;
}

.terms-label a:hover {
  color: #45a049;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #4caf50 0%, #45a049 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(76, 175, 80, 0.4);
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(76, 175, 80, 0.6);
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.register-footer {
  text-align: center;
  padding-top: 1rem;
  border-top: 1px solid #e0e0e0;
}

.register-footer p {
  color: #666;
  margin: 0;
}

.register-footer a {
  color: #4caf50;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s ease;
}

.register-footer a:hover {
  color: #45a049;
}

.register-illustration {
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  animation: slideInRight 0.6s ease-out;
}

.illustration-content {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 3rem 2rem;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  text-align: center;
}

.illustration-steps {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.step {
  background: rgba(255, 255, 255, 0.2);
  padding: 1.5rem 1rem;
  border-radius: 12px;
  min-width: 80px;
}

.step-number {
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.step p {
  margin: 0;
  font-size: 0.9rem;
}

.step-arrow {
  font-size: 1.5rem;
}

.illustration-text {
  font-size: 1.1rem;
  margin: 0;
  opacity: 0.95;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .register-container {
    grid-template-columns: 1fr;
  }
  
  .register-illustration {
    display: none;
  }
  
  .register-box {
    padding: 2rem;
  }
  
  .register-header h1 {
    font-size: 1.5rem;
  }
}
</style>
