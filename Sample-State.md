```javascript
{
  entities: {
        "restaurant": {
            "id": 1,
            "name": "Dinner",
            "description": "Waterbar is a seafood-centric restaurant located on the waterfront with spectacular panoramic             views of the bay and city skyline, exceptional design, and a menu of the freshest sustainable fish and seafood.",
            "phoneNumber": "(415) 284-9922",
            "websiteLink": "http://www.waterbarsf.com/",
            "hours": "Dinner Menu: Sunday - Monday 5:30pm - 9:30pm",
            "diningStyle": null,
            "dressCode": "Casual Elegant",
            "executiveChef": "Parke Ulrich",
            "priceRange": "$50 and over",
            "privatePartyFacilities": null,
            "privatePartyContact": null,
            "location": {
                "id": 1,
                "latitude": 38.8951,
                "longitude": -77.0364,
                "address": null,
                "neighborhood": null,
                "crossStreet": null,
                "parkingDetails": null,
                "locationImageUrl": null,
                "restaurantId": 1,
                "createdAt": "2018-04-08T00:45:21.601Z",
                "updatedAt": "2018-04-08T00:45:21.601Z"
            },
            "menu": {
                "id": 1,
                "name": "Dinner",
                "lastUpdate": "2010-10-12",
                "restaurantId": 1,
                "createdAt": "2018-04-08T00:52:24.843Z",
                "updatedAt": "2018-04-08T00:52:24.843Z"
            },
            "menuSectionIds": [
                {
                    "1": {
                        "id": 1,
                        "title": "The Steaks",
                        "description": "California Cattle, Grass-Fed, Grain Finished, Then Dry-Aged for Succulent Flavor",
                        "dishes": [
                            {
                                "1": {
                                    "id": 1,
                                    "name": "Porterhouse",
                                    "price": "$85.00",
                                    "description": "32 oz"
                                }
                            },
                            {
                                "2": {
                                    "id": 2,
                                    "name": "Boneless Ribeye",
                                    "price": "$65.00",
                                    "description": "14 oz"
                                }
                            }
                        ]
                    }
                },
                {
                    "2": {
                       "id": 2,
                        "title": "Sides",
                        "description": null,
                        "dishes": [
                            {
                                "3": {
                                    "id": 3,
                                    "name": "Kennebec Fries",
                                    "price": "$8.00",
                                    "description": "Russian Dressing"
                                }
                            }
                        ]
                    }
                }
            ],
            "reviews": {
                "1": {
                    "id": 1,
                    "username": "Al",
                    "body": "Would definitely return for the mashed potatoes",
                    "rating": 5
                },
                "2": {
                    "id": 2,
                    "username": "Al",
                    "body": "Would definitely return for the steak",
                    "rating": 4
                }
            },
            "reservations": {
                "1": {
                    "id": 1,
                    "partySize": 3,
                    "date": "0010-12-18",
                    "points": 1000
                },
                "2": {
                    "id": 2,
                    "partySize": 2,
                    "date": "2018-08-12",
                    "points": 300
                }
            },
            "photos": {
                "1": {
                    "id": 1,
                    "url": "https://resizer.otstatic.com/v2/photos/large/24383482.jpg"
                },
                "2": {
                    "id": 2,
                    "url": "https://resizer.otstatic.com/v2/photos/large/25038181.jpg"
                }
            },
            "cuisines": {
                "1": {
                    "id": 1,
                    "name": "American"
                },
                "2": {
                    "id": 2,
                    "name": "Steakhouse"
                },
                "3": {
                    "id": 3,
                    "name": "Californian"
                }
            }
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