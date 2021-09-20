```json
{
entities: {
  users: {
    1: {
      id: 1,
      username: 'joeyafer',
      email: 'joey.a.fern@gmail.com'
      passwordDigest: 'sdfbsakjdfhkajsdh',
      sessionToken: 'jashdfbhjsbbf'
    },
    2: {
      ...
    }
  },
  restaurants: {
    1: {
      id: 1,
      name: 'Carmine's',
      ownerId: 1
    }
    2: {
      ...
    }
  },
  reservations: {
    1: {
      id: 1,
      makerId: 2,
      restaurantId: 1,
      timeOfRes: 'Feb 12, 2022 / 08:00:00PM'
    }
  },
  reviews: {
    1: {
      id: 1,
      authorId: 1,
      restaurantId: 1,
      title: 'title',
      body: 'body',
      rating: 5;
    }
  }
},
ui: {
  loading: true/false,
  modal: true/false
},
errors: {
  login: ['Incorrect username or password'],
  signUp: ['Username or password cannot be blank'],
  signIn: ['Username or password cannot be blank']
},
session: {
  currentUser: 1
}
```