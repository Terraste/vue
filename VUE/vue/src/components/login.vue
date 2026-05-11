<script setup>
import { ref } from 'vue'

const email = ref('')
const password = ref('')
const isLoading = ref(false)
const loginError = ref('')

const handleLogin = async () => {
  loginError.value = ''
  
  if (!email.value || !password.value) {
    loginError.value = 'Please fill in all fields'
    return
  }
  
  isLoading.value = true
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000))
    console.log('Login successful:', { email: email.value })
    email.value = ''
    password.value = ''
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <section class="login-section">
    <div class="login-container">
      <div class="login-box">
        <div class="login-header">
          <h1>Welcome Back</h1>
          <p>Sign in to your account</p>
        </div>
        
        <form @submit.prevent="handleLogin" class="login-form">
          <div v-if="loginError" class="error-message">
            <span class="error-icon">⚠️</span>
            {{ loginError }}
          </div>
          
          <div class="form-group">
            <label for="email">
              <span class="label-icon">✉️</span>
              Email Address
            </label>
            <input 
              v-model="email" 
              id="email" 
              type="email" 
              placeholder="your@email.com"
              :disabled="isLoading"
              required 
            />
          </div>
          
          <div class="form-group">
            <label for="password">
              <span class="label-icon">🔒</span>
              Password
            </label>
            <input 
              v-model="password" 
              id="password" 
              type="password" 
              placeholder="••••••••"
              :disabled="isLoading"
              required 
            />
          </div>
          
          <div class="form-options">
            <label class="remember-me">
              <input type="checkbox" />
              Remember me
            </label>
            <a href="#" class="forgot-password">Forgot password?</a>
          </div>
          
          <button type="submit" class="submit-btn" :disabled="isLoading">
            <span v-if="!isLoading">Sign In</span>
            <span v-else class="loading-spinner">Signing in...</span>
          </button>
        </form>
        
        <div class="login-footer">
          <p>Don't have an account? <router-link to="/register">Sign up</router-link></p>
        </div>
      </div>
      
      <div class="login-illustration">
        <div class="illustration-content">
          <div class="illustration-icon">🔐</div>
          <h2>Secure Login</h2>
          <p>Your data is protected with industry-standard encryption</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.login-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 2rem;
}

.login-container {
  max-width: 1000px;
  width: 100%;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  align-items: center;
}

.login-box {
  background: white;
  border-radius: 16px;
  padding: 3rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.6s ease-out;
}

.login-header {
  margin-bottom: 2rem;
  text-align: center;
}

.login-header h1 {
  color: #333;
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.login-header p {
  color: #999;
  font-size: 1rem;
}

.login-form {
  margin-bottom: 1.5rem;
}

.error-message {
  background: #fee;
  color: #c33;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  border-left: 4px solid #c33;
  animation: slideInDown 0.3s ease-out;
}

.error-icon {
  font-size: 1.25rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
  font-weight: 600;
  color: #333;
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
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

input:disabled {
  background: #f5f5f5;
  cursor: not-allowed;
}

input::placeholder {
  color: #ccc;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
  font-size: 0.95rem;
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  color: #666;
  font-weight: 500;
}

.remember-me input {
  cursor: pointer;
  width: auto;
  border: none;
}

.forgot-password {
  color: #667eea;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.3s ease;
}

.forgot-password:hover {
  color: #764ba2;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
}

.submit-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.6);
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.loading-spinner {
  display: inline-block;
}

.login-footer {
  text-align: center;
  padding-top: 1rem;
  border-top: 1px solid #e0e0e0;
}

.login-footer p {
  color: #666;
  margin: 0;
}

.login-footer a {
  color: #667eea;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.3s ease;
}

.login-footer a:hover {
  color: #764ba2;
}

.login-illustration {
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
  animation: slideInRight 0.6s ease-out;
}

.illustration-content {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  padding: 3rem 2rem;
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.illustration-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.illustration-content h2 {
  font-size: 1.75rem;
  margin-bottom: 0.75rem;
}

.illustration-content p {
  opacity: 0.9;
  line-height: 1.6;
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
  .login-container {
    grid-template-columns: 1fr;
  }
  
  .login-illustration {
    display: none;
  }
  
  .login-box {
    padding: 2rem;
  }
  
  .login-header h1 {
    font-size: 1.5rem;
  }
}
</style>
