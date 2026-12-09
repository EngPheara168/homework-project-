<script setup>
import { reactive, ref } from 'vue'

const form = reactive({
  email: '',
  password: '',
  remember: false,
})

const message = ref('')

function submitForm() {
  if (!form.email || !form.password) {
    message.value = 'Please enter your email and password.'
    return
  }

  message.value = `Welcome back, ${form.email}!`
}
</script>

<template>
  <main class="login-page">
    <section class="login-card" aria-labelledby="login-title">
      <div class="brand">
        <span class="brand-mark" aria-hidden="true">N</span>
        <span>NUBB</span>
      </div>

      <div class="heading">
        <p class="eyebrow">Welcome back</p>
        <h1 id="login-title">Sign in to your account</h1>
        <p>Enter your details to continue.</p>
      </div>

      <form @submit.prevent="submitForm">
        <label for="email">Email address</label>
        <input
          id="email"
          v-model="form.email"
          type="email"
          autocomplete="email"
          placeholder="name@example.com"
        />

        <label for="password">Password</label>
        <input
          id="password"
          v-model="form.password"
          type="password"
          autocomplete="current-password"
          placeholder="Enter your password"
        />

        <div class="form-options">
          <label class="remember" for="remember">
            <input id="remember" v-model="form.remember" type="checkbox" />
            <span>Remember me</span>
          </label>
          <a href="#">Forgot password?</a>
        </div>

        <button type="submit">Sign in</button>
        <p v-if="message" class="message" role="status">{{ message }}</p>
      </form>

      <p class="signup">New here? <a href="#">Create an account</a></p>
    </section>
  </main>
</template>

<style scoped>
.login-page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
  background:
    radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.12), transparent 28%),
    radial-gradient(circle at 85% 85%, rgba(99, 102, 241, 0.14), transparent 30%),
    #f5f7fb;
  color: #172033;
  font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.login-card {
  width: min(100%, 420px);
  padding: 42px;
  border: 1px solid #e7eaf0;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.96);
  box-shadow: 0 18px 55px rgba(30, 41, 59, 0.12);
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 800;
  letter-spacing: 0.08em;
}

.brand-mark {
  width: 38px;
  height: 38px;
  display: grid;
  place-items: center;
  border-radius: 11px;
  background: #4f46e5;
  color: white;
  box-shadow: 0 8px 18px rgba(79, 70, 229, 0.25);
}

.heading {
  margin: 38px 0 28px;
}

.heading h1 {
  margin: 4px 0 8px;
  font-size: clamp(26px, 6vw, 34px);
  line-height: 1.15;
  letter-spacing: -0.03em;
  color: #111827;
}

.heading p,
.signup,
.message {
  color: #687286;
}

.eyebrow {
  color: #4f46e5 !important;
  font-size: 13px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

form {
  display: grid;
  gap: 9px;
}

form > label {
  margin-top: 8px;
  color: #344054;
  font-size: 14px;
  font-weight: 700;
}

input[type="email"],
input[type="password"] {
  width: 100%;
  height: 48px;
  padding: 0 14px;
  border: 1px solid #d8dde7;
  border-radius: 10px;
  background: white;
  color: #172033;
  font: inherit;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

input:focus {
  border-color: #6366f1;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.11);
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 10px 0 14px;
  font-size: 13px;
}

.remember {
  display: flex;
  align-items: center;
  gap: 7px;
  cursor: pointer;
}

.remember input {
  accent-color: #4f46e5;
}

a {
  color: #4f46e5;
  font-weight: 700;
  text-decoration: none;
}

button {
  height: 48px;
  border: 0;
  border-radius: 10px;
  background: #4f46e5;
  color: white;
  font: inherit;
  font-weight: 800;
  cursor: pointer;
  box-shadow: 0 10px 20px rgba(79, 70, 229, 0.18);
  transition: transform 0.2s, background 0.2s;
}

button:hover {
  background: #4338ca;
  transform: translateY(-1px);
}

.message {
  margin-top: 4px;
  text-align: center;
  font-size: 14px;
}

.signup {
  margin-top: 24px;
  text-align: center;
  font-size: 14px;
}

@media (max-width: 480px) {
  .login-card {
    padding: 28px 22px;
  }
}
</style>