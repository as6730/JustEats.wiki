```javascript
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Il Mulino",
        description: "For nearly 35 years, Il Mulino New York has prepared authentic Abruzzese cuisine with unparalleled service.",
      },
      2: {
        id: 2,
        name: "Boulevard",
        description: "Since its opening in 1993, Boulevard restaurant has been hailed as one of the best restaurants in San Francisco.",
      },
      3: {
        id: 3,
        name: "Acquerello",
        description: "For 28 years, Acquerello has offered an unparalleled Italian fine-dining experience in San Francisco’s Nob Hill neighborhood.",
      }
    },
    reviews: {
      1: {
        id: 1,
        user_id: 4,
        description: "Loved the food and service.",
      },
      2: {
        id: 2,
        user_id: 23,
        description: "Wished that the service had been better.",
      },
      3: {
        id: 3,
        user_id: 13,
        description: "Definitely taking my girlfriend here!",
      },
    }, 
    user: {
      id: 11,
      username: "asav",
      reservations: {
        // the reservation object
        1: {
          id: 1,
          restaurant_id: 3
        },
      }
    }
  },
  ui: {
    loading: true/false,
    // if you select a restaurant, the other view needs to know which one you picked
    selected_restaurant_id: 2
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    id: 83,
    username: "asav",
  }
}
```