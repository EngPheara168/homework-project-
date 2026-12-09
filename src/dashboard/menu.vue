<script setup>
import { ref } from 'vue'

const activeItem = ref('Overview')
const menuItems = ['Overview', 'Analytics', 'Customers', 'Orders', 'Settings']

function selectItem(item) {
  activeItem.value = item
}
</script>

<template>
  <div class="dashboard">
    <aside class="sidebar">
      <div class="brand">
        <span class="brand-mark">N</span>
        <span>NUBB</span>
      </div>

      <nav aria-label="Main menu">
        <button
          v-for="item in menuItems"
          :key="item"
          type="button"
          :class="{ active: activeItem === item }"
          @click="selectItem(item)"
        >
          {{ item }}
        </button>
      </nav>

      <button class="profile" type="button">
        <span class="avatar">AD</span>
        <span>
          <strong>Alex Doe</strong>
          <small>Administrator</small>
        </span>
      </button>
    </aside>

    <main class="content">
      <header class="topbar">
        <div>
          <p>Dashboard</p>
          <h1>{{ activeItem }}</h1>
        </div>
        <button class="notification" type="button" aria-label="Notifications">
          <span aria-hidden="true">●</span>
        </button>
      </header>

      <section class="stats" aria-label="Overview statistics">
        <article>
          <p>Total users</p>
          <strong>24,892</strong>
          <span class="positive">+12.5%</span>
        </article>
        <article>
          <p>Revenue</p>
          <strong>$48,920</strong>
          <span class="positive">+8.2%</span>
        </article>
        <article>
          <p>Orders</p>
          <strong>1,482</strong>
          <span class="negative">-2.4%</span>
        </article>
      </section>

      <section class="panel">
        <div class="panel-heading">
          <div>
            <p>Recent activity</p>
            <h2>Overview</h2>
          </div>
          <button type="button">View all</button>
        </div>

        <div class="activity-list">
          <div class="activity" v-for="name in ['Sokha Chea', 'Dara Kim', 'Mina Chan']" :key="name">
            <span class="activity-avatar">{{ name.split(' ').map(word => word[0]).join('') }}</span>
            <div>
              <strong>{{ name }}</strong>
              <small>Completed a new order</small>
            </div>
            <time>2 min ago</time>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.dashboard {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr);
  background: #f5f7fb;
  color: #172033;
  font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.sidebar {
  display: flex;
  flex-direction: column;
  padding: 28px 18px 20px;
  border-right: 1px solid #e7eaf0;
  background: #fff;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 10px 26px;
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
  color: #fff;
  box-shadow: 0 8px 18px rgba(79, 70, 229, 0.25);
}

nav {
  display: grid;
  gap: 6px;
}

nav button {
  height: 44px;
  padding: 0 14px;
  border: 0;
  border-radius: 10px;
  background: transparent;
  color: #667085;
  font: inherit;
  font-weight: 700;
  text-align: left;
  cursor: pointer;
}

nav button:hover,
nav button.active {
  background: #eeefff;
  color: #4f46e5;
}

.profile {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: auto;
  padding: 12px 8px;
  border: 0;
  background: transparent;
  color: #172033;
  text-align: left;
  cursor: pointer;
}

.avatar,
.activity-avatar {
  display: grid;
  place-items: center;
  flex: none;
  border-radius: 50%;
  background: #e9e8ff;
  color: #4f46e5;
  font-weight: 800;
}

.avatar {
  width: 38px;
  height: 38px;
}

.profile span:last-child {
  display: grid;
}

.profile small,
.activity small,
.activity time {
  color: #8a92a3;
}

.content {
  min-width: 0;
  padding: 32px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.topbar p,
.panel-heading p {
  color: #8a92a3;
  font-size: 13px;
}

.topbar h1,
.panel-heading h2 {
  margin-top: 2px;
  color: #111827;
}

.notification {
  position: relative;
  width: 42px;
  height: 42px;
  border: 1px solid #e7eaf0;
  border-radius: 50%;
  background: #fff;
  color: #4f46e5;
  cursor: pointer;
}

.notification span {
  position: absolute;
  right: 7px;
  top: 6px;
  font-size: 8px;
}

.stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin-bottom: 18px;
}

.stats article,
.panel {
  border: 1px solid #e7eaf0;
  border-radius: 16px;
  background: #fff;
  box-shadow: 0 8px 30px rgba(30, 41, 59, 0.04);
}

.stats article {
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: end;
  padding: 22px;
}

.stats p {
  grid-column: 1 / -1;
  color: #667085;
  font-size: 14px;
}

.stats strong {
  margin-top: 8px;
  color: #111827;
  font-size: 28px;
}

.stats span {
  margin-bottom: 4px;
  font-size: 13px;
  font-weight: 800;
}

.positive {
  color: #16a34a;
}

.negative {
  color: #dc2626;
}

.panel {
  padding: 22px;
}

.panel-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 16px;
  border-bottom: 1px solid #edf0f4;
}

.panel-heading button {
  height: 38px;
  padding: 0 14px;
  border: 1px solid #e1e4ea;
  border-radius: 9px;
  background: #fff;
  color: #4f46e5;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
}

.activity-list {
  display: grid;
}

.activity {
  display: grid;
  grid-template-columns: 42px 1fr auto;
  align-items: center;
  gap: 12px;
  padding: 14px 0;
  border-bottom: 1px solid #f0f2f5;
}

.activity:last-child {
  border-bottom: 0;
}

.activity-avatar {
  width: 42px;
  height: 42px;
  font-size: 13px;
}

.activity div {
  display: grid;
}

.activity time {
  font-size: 12px;
}

@media (max-width: 800px) {
  .dashboard {
    grid-template-columns: 1fr;
  }

  .sidebar {
    position: sticky;
    top: 0;
    z-index: 10;
    display: block;
    padding: 12px 16px;
  }

  .brand {
    display: none;
  }

  nav {
    display: flex;
    overflow-x: auto;
  }

  nav button {
    flex: none;
  }

  .profile {
    display: none;
  }

  .stats {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .content {
    padding: 20px 16px;
  }

  .activity time {
    display: none;
  }
}
</style>