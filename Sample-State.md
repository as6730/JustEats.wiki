```javascript
{
  entities: {
    restaurants: {
    "1": {
        "id": 1,
        "name": "Il Cantinori",
        "description": "Italian",
        "phone_number": null,
        "website_link": null,
        "hours": null,
        "dining_style": null,
        "dress_code": null,
        "executive_chef": null,
        "price_range": null,
        "private_party_facilities": null,
        "private_party_contact": null,
        "reservations": [
            {
                "id": 3,
                "party_size": 4,
                "date": "2018-05-11",
                "points": 200,
                "user_id": 3,
                "restaurant_id": 1,
                "created_at": "2018-04-06T05:32:46.187Z",
                "updated_at": "2018-04-06T05:32:46.187Z"
            }
        ],
        "reviews": [],
        "payment_options": [],
        "cuisines": [],
        "favorites": [],
        "restaurant_tags": [],
        "photos": [],
        "location": null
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