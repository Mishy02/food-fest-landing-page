<template>
  <div id="app" :class="{ 'dark-mode': darkMode }">
    <Header 
      :eventTitle="eventTitle" 
      :eventDescription="eventDescription"
      @toggle-dark-mode="toggleDarkMode"
    />
    
    <main class="main-content">
      <div class="container">
        <div class="tickets-grid">
          <TicketCard
            v-for="ticket in sortedTickets"
            :key="ticket.id"
            :ticket="ticket"
            @toggle-favorite="toggleFavorite"
          />
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import Header from './components/Header.vue'
import TicketCard from './components/TicketCard.vue'

export default {
  name: 'App',
  components: {
    Header,
    TicketCard
  },
  data() {
    return {
      eventTitle: 'Cape Town Food Fest 2024',
      eventDescription: 'A weekend of exquisite food, live music, and unforgettable experiences',
      darkMode: false,
      tickets: [
        {
          id: 1,
          name: 'Bronze',
          price: 49,
          description: 'Perfect for food enthusiasts on a budget',
          benefits: [
            'Entry to all food stalls',
            'Access to live music area',
            'Festival map & guide',
            'Commemorative wristband'
          ],
          featured: false,
          favorite: false,
          color: '#B76E79' // Bronze color
        },
        {
          id: 2,
          name: 'Silver',
          price: 79,
          description: 'Great value with enhanced experiences',
          benefits: [
            'All Bronze benefits',
            'Priority entry access',
            '2 complimentary drink vouchers',
            'Exclusive chef demo access',
            'Silver lanyard & badge'
          ],
          featured: true,
          favorite: false,
          color: '#C0C0C0' // Silver color
        },
        {
          id: 3,
          name: 'Gold',
          price: 129,
          description: 'The ultimate food festival experience',
          benefits: [
            'All Silver benefits',
            'VIP lounge access',
            'Gourmet tasting menu',
            'Meet & greet with chefs',
            'Premium seating at demos',
            'Gold VIP package'
          ],
          featured: false,
          favorite: false,
          color: '#FFD700' // Gold color
        }
      ]
    }
  },
  computed: {
    sortedTickets() {
      return [...this.tickets].sort((a, b) => a.price - b.price);
    }
  },
  methods: {
    toggleFavorite(ticketId) {
      const ticket = this.tickets.find(t => t.id === ticketId);
      if (ticket) {
        ticket.favorite = !ticket.favorite;
      }
    },
    toggleDarkMode() {
      this.darkMode = !this.darkMode;
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --powder-purple: #B8A9C9;
  --powder-purple-light: #D8CFE3;
  --powder-purple-dark: #8A7AA9;
  --black: #1A1A1A;
  --dark-gray: #2D2D2D;
  --light-gray: #F5F5F5;
  --white: #FFFFFF;
  --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  --transition: all 0.3s ease;
}

#app {
  min-height: 100vh;
  background: linear-gradient(135deg, var(--light-gray) 0%, var(--powder-purple-light) 100%);
  color: var(--black);
  transition: var(--transition);
}

#app.dark-mode {
  background: linear-gradient(135deg, var(--black) 0%, var(--powder-purple-dark) 100%);
  color: var(--white);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.main-content {
  padding: 2rem 0;
}

.tickets-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  padding: 2rem 0;
}

@media (max-width: 768px) {
  .tickets-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .container {
    padding: 0 15px;
  }
}
</style>