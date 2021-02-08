```js
{

  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Jacob",
        lastName: "Kent",
        email: "jgomez@gmail.com",
        age: 21,
        location: "San Francisco",
        imageUrl: ""
      },
      2: {
        id: 2,
        firstName: "Chris",
        lastName: "Adam",
        email: "ca123@yahoo.com",
        age: 25,
        location: "Portland",
        imageUrl: ""
      }
    },
    businesses: {
      1: {
        id: 1,
        name: "House of Prime Rib",
        category: "Steakhouse",
        address: "1906 Van Ness Ave",
        city: "San Francisco",
        state: "CA",
        zip_code: 94109,
        phone_number: (415) 885-4605,
        imageUrl: ""
      },
      2: {
        id: 2,
        name: "Sushi Nakazawa",
        category: "Japanese",
        address: "23 Commerce St",
        city: "New York",
        state: "NY",
        zip_code: 10014,
        phone_number: (212) 924-2212,
        imageUrl: ""
      }
    },
    reviews: {
      1: {
        id: 1,
        author_id: 2,
        business_id: 2,
        content: "Sushi was great and fresh!!",
        rating: 5
      },
      2: {
        id: 2,
        author_id: 1,
        business_id: 1,
        content: "Our steak was too overcooked...",
        rating: 2
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password"]
    },
    session: { currentUserId: 2 }
  }

}