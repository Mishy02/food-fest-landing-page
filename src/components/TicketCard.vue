<template>
  <div 
    class="ticket-card" 
    :class="{ 
      'featured': ticket.featured, 
      'favorite': ticket.favorite,
      'dark-mode': $parent.darkMode
    }"
    @mouseenter="isHovered = true"
    @mouseleave="isHovered = false"
  >
    <div class="card-header">
      <h3 class="ticket-name" :style="{ color: ticket.color }">
        {{ ticket.name }}
      </h3>
      <button 
        class="favorite-btn"
        @click.stop="$emit('toggle-favorite', ticket.id)"
        :aria-label="ticket.favorite ? 'Remove from favorites' : 'Add to favorites'"
      >
        <span class="heart" :class="{ 'filled': ticket.favorite }">❤</span>
      </button>
    </div>
    
    <div class="price-section">
      <span class="currency">R</span>
      <span class="price">{{ ticket.price }}</span>
    </div>
    
    <p class="ticket-description">{{ ticket.description }}</p>
    
    <div class="benefits-list">
      <h4>What's Included:</h4>
      <ul>
        <li v-for="(benefit, index) in ticket.benefits" :key="index">
          {{ benefit }}
        </li>
      </ul>
    </div>
    
    <button class="cta-button" :style="{ backgroundColor: ticket.color }">
      {{ ticket.featured ? 'Get Premium' : 'Learn More' }}
    </button>
    
    <div v-if="ticket.featured" class="featured-badge">
      ⭐ Most Popular
    </div>
  </div>
</template>

<script>
export default {
  name: 'TicketCard',
  props: {
    ticket: {
      type: Object,
      required: true
    }
  },
  emits: ['toggle-favorite'],
  data() {
    return {
      isHovered: false
    }
  }
}
</script>

<style scoped>
.ticket-card {
  background: var(--white);
  border-radius: 15px;
  padding: 2rem;
  box-shadow: var(--shadow);
  transition: var(--transition);
  position: relative;
  border: 2px solid transparent;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.ticket-card.dark-mode {
  background: var(--dark-gray);
}

.ticket-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.ticket-card.featured {
  border-color: var(--powder-purple);
  transform: scale(1.05);
}

.ticket-card.featured:hover {
  transform: scale(1.05) translateY(-5px);
}

.ticket-card.favorite {
  border-color: #ff4757;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.ticket-name {
  font-size: 1.8rem;
  font-weight: 700;
  margin: 0;
}

.favorite-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 50%;
  transition: var(--transition);
}

.favorite-btn:hover {
  background: rgba(255, 71, 87, 0.1);
}

.heart {
  font-size: 1.5rem;
  opacity: 0.3;
  transition: var(--transition);
}

.heart.filled {
  opacity: 1;
  color: #ff4757;
}

.price-section {
  margin: 1rem 0;
  text-align: center;
}

.currency {
  font-size: 1.5rem;
  font-weight: 600;
  color: var(--powder-purple);
}

.dark-mode .currency {
  color: var(--powder-purple-light);
}

.price {
  font-size: 3rem;
  font-weight: 700;
  color: var(--black);
  margin-left: 0.2rem;
}

.dark-mode .price {
  color: var(--white);
}

.ticket-description {
  color: var(--dark-gray);
  margin-bottom: 1.5rem;
  line-height: 1.5;
  flex-grow: 1;
}

.dark-mode .ticket-description {
  color: var(--light-gray);
}

.benefits-list h4 {
  color: var(--powder-purple-dark);
  margin-bottom: 1rem;
  font-weight: 600;
}

.dark-mode .benefits-list h4 {
  color: var(--powder-purple-light);
}

.benefits-list ul {
  list-style: none;
  margin-bottom: 2rem;
}

.benefits-list li {
  padding: 0.5rem 0;
  border-bottom: 1px solid rgba(184, 169, 201, 0.2);
  position: relative;
  padding-left: 1.5rem;
}

.benefits-list li:before {
  content: '✓';
  color: var(--powder-purple);
  position: absolute;
  left: 0;
  font-weight: bold;
}

.dark-mode .benefits-list li:before {
  color: var(--powder-purple-light);
}

.cta-button {
  background: var(--powder-purple);
  color: white;
  border: none;
  padding: 1rem 2rem;
  border-radius: 50px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.cta-button:hover {
  transform: scale(1.05);
  box-shadow: 0 4px 15px rgba(184, 169, 201, 0.4);
}

.featured-badge {
  position: absolute;
  top: -10px;
  right: 20px;
  background: linear-gradient(135deg, var(--powder-purple) 0%, var(--powder-purple-dark) 100%);
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

@media (max-width: 768px) {
  .ticket-card {
    padding: 1.5rem;
  }
  
  .ticket-card.featured {
    transform: none;
  }
  
  .ticket-card.featured:hover {
    transform: translateY(-5px);
  }
  
  .price {
    font-size: 2.5rem;
  }
}
</style>