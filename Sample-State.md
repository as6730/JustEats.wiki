```javascript
{
  entities: {
    restaurants: {
    "1": {
        "id": 1,
        "name": "Il Cantinori",
        "description": "Italian",
        "phoneNumber": null,
        "websiteLink": null,
        "hours": null,
        "diningStyle": null,
        "dressCode": null,
        "executiveChef": null,
        "priceRange": null,
        "privatePartyFacilities": null,
        "private_party_contact": null,
        "reservations": [
            {
                "id": 3,
                "partySize": 4,
                "date": "2018-05-11",
                "points": 200,
                "userId": 3,
                "restaurantId": 1,
                "createdAt": "2018-04-06T05:32:46.187Z",
                "updatedAt": "2018-04-06T05:32:46.187Z"
            }
        ],
        "reviews": [],
        "paymentOptions": [],
        "cuisines": [],
        "favorites": [],
        "restaurantTags": [],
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
        userId: 4,
        description: "Loved the food and service.",
      },
      2: {
        id: 2,
        userId: 23,
        description: "Wished that the service had been better.",
      },
      3: {
        id: 3,
        userId: 13,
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
          restaurantId: 3
        },
      }
    }
  },
  ui: {
    loading: true/false,
    // if you select a restaurant, the other view needs to know which one you picked
    selectedRestaurantId: 2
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