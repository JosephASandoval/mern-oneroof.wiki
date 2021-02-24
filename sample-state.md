```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: 'helloworld',
        firstName: 'Hello',
        lastName: 'World',
        email: "hello_world@gmail.com",       
      },
      25: {
        id: 25,
        username: 'nicetry',
        firstName: 'Nice',
        lastName: 'Try',
        email: "nicetry@gmail.com",
      }
    },
   house: {
      20: {
        id: 20,
        user_id: 11,
      },
    },
  posts: {
    6: {
      id: 6,
      user_id: 11,
      body: 'House meeting tonight!',
      is_expired: false,
    },
  },

  chores: {
    1: {
      id: 1,
      user_id: 11,
      house_id: 20,
      is_done: false,
      body: 'Wash the dishes',
     },
   },

  expenses: {
    1: {
      id: 1,
      poster_id: 11,
      house_id: 20,
      body: 'February Internet',
      amount: 49.99
      is_paid: false,
      person_paid: [25],
     },
   },
  },

  ui: {
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    OfferForm: ["price not be blank"],
  },
  session: { currentUserId: 25 }
}
```