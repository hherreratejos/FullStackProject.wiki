
  ` entities: {

    users: {
      1: {
        id: 1,
        firstName: 'Demo',
        lastName: 'User',
        email: 'demouser@mail.com,
        description: 'Demo User'
      },

      6: { 
          id: 4,
          firstName: 'Juan',
          lastName: 'Perez',
          email: 'Eljuanzito@mail.com,
          description: 'I travel a lot on buisness'
          }
      }
      
    listings: {
      3: {
          id: 3,
          title: 'Big house near San Francisco',
          address: '123 Fake Street,
          state: 'California'
          city: 'Berkeley',
          zipCode: 123456,
          beds: 4
          price: 210
      },

      6: {
          id: 6,
          title: 'Small apartment in the city',
          address: 'Calle Falsa 123,
          state: 'Providencia'
          city: 'Santiago',
          zipCode: 12345678,
          beds: 2
          price: 55
      }
    },



    reviews: {
      123: {
        id: 123,
        body: 'Nice experience, good host',
        cleanliness: 4,
        communication: 5,
        checkIn: 3,
        accuracy: 4,
        location: 4,
        value: 5,
        guestId: 31,
        listingId: 8
      },

      311: {
        id: 311,
        body: 'Perfect weekend, lovely host',
        cleanliness: 5,
        communication: 4,
        checkIn: 3,
        accuracy: 4,
        location: 5,
        value: 4,
        guestId: 83,
        listingId: 69
      }
    },

    bookings: {
      321: {
        id: 321,
        startDate: '2022-10-12',
        endDate: '2022-10-30',
        numPeople: 3,
        guestId: 31,
        listingId: 8
      },

      275: {
        id: 275,
        startDate: '2022-12-01',
        endDate: '2022-12-31',
        numPeople: 6,
        guestId: 12,
        listingId: 81
      },
    },

    ui: {
      loading: true/false
    },

    errors: {
      login: ['Incorrect credentials'],
      listing: ['Listing can not be empty'],
      Booking: ['Last name can not be empty']
    },

    session: { currentUserId: 23 }
  } `
