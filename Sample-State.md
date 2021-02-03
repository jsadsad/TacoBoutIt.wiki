```js
{

  entities: {
    users: {
      1: {
        id: 1,
        first_name: "Jacob",
        last_name: "Kent",
        email: "jgomez@gmail.com",
        age: 21,
        location: "San Francisco"
      },
      2: {
        id: 2,
        first_name: "Chris",
        last_name: "Adam",
        email: "ca123@yahoo.com",
        age: 25,
        location: "Portland"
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
        review_ids: [1,2]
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
        review_ids: [2]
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