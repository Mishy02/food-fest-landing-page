<template>
  <header class="header" :class="{ 'dark-mode': $parent.darkMode }">
    <div class="container">
      <div class="header-content">
        <div class="header-text">
          <h1 class="event-title">{{ eventTitle }}</h1>
          <p class="event-description">{{ eventDescription }}</p>
        </div>
        <button 
          class="theme-toggle"
          @click="$emit('toggle-dark-mode')"
          :aria-label="'Switch to ' + ($parent.darkMode ? 'light' : 'dark') + ' mode'"
        >
          <span class="theme-icon">{{ $parent.darkMode ? '☀️' : '🌙' }}</span>
        </button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'Header',
  props: {
    eventTitle: {
      type: String,
      required: true
    },
    eventDescription: {
      type: String,
      required: true
    }
  },
  emits: ['toggle-dark-mode']
}
</script>

<style scoped>
.header {
  background: var(--powder-purple);
  padding: 3rem 0;
  text-align: center;
  box-shadow: var(--shadow);
  transition: var(--transition);
}

.header.dark-mode {
  background: var(--powder-purple-dark);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 800px;
  margin: 0 auto;
}

.header-text {
  flex: 1;
}

.event-title {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  background: linear-gradient(135deg, var(--black) 0%, var(--powder-purple-dark) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.dark-mode .event-title {
  background: linear-gradient(135deg, var(--white) 0%, var(--powder-purple-light) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.event-description {
  font-size: 1.2rem;
  color: var(--dark-gray);
  max-width: 600px;
  margin: 0 auto;
}

.dark-mode .event-description {
  color: var(--light-gray);
}

.theme-toggle {
  background: var(--white);
  border: 2px solid var(--powder-purple-dark);
  border-radius: 50%;
  width: 50px;
  height: 50px;
  cursor: pointer;
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
}

.theme-toggle:hover {
  transform: scale(1.1);
  background: var(--powder-purple-light);
}

.theme-icon {
  font-size: 1.2rem;
}

@media (max-width: 768px) {
  .header {
    padding: 2rem 0;
  }
  
  .event-title {
    font-size: 2rem;
  }
  
  .event-description {
    font-size: 1rem;
  }
  
  .header-content {
    flex-direction: column;
    gap: 1rem;
  }
}
</style>