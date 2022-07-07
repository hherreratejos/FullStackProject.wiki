{
  entities: {

    users: {
      1: {
        id: 1,
        first_name: 'Demo',
        last_name: 'User',
        email: 'demouser@mail.com,
        description: 'Demo User'
      },

      6: { 
          id: 4,
          first_name: 'Juan',
          last_name: 'Perez',
          email: 'Eljuanzito@mail.com,
          description: 'I travel a lot on buisness'
          }
      }
      
    listings: {
      3: {
          id: 3,
          title: 'Big house near San Francisco',
          host_id: 4,
          adress: '123 Fake Street,
          state: 'California'
          city: 'Berkeley',
          zip_code: 123456,
          beds: 4
          price: 210
      },

      6: {
          id: 6,
          title: 'Small apartment in the city',
          host_id: 13,
          adress: 'Calle Falsa 123,
          state: 'Providencia'
          city: 'Santiago',
          zip_code: 12345678,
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
        check-in: 3,
        accuracy: 4,
        location: 4,
        value: 5,
        guest_id: 31,
        listing_id: 8
      },

      311: {
        id: 311,
        body: 'Perfect weekend, lovely host',
        cleanliness: 5,
        communication: 4,
        check-in: 3,
        accuracy: 4,
        location: 5,
        value: 4,
        guest_id: 83,
        listing_id: 69
      }
    },

    bookings: {
      321: {
        id: 321,
        start_date: '2022-10-12',
        end_date: '2022-10-30',
        num_people: 3,
        guest_id: 31,
        listing_id: 8
      },

      275: {
        id: 275,
        start_date: '2022-12-01',
        end_date: '2022-12-31',
        num_people: 6,
        guest_id: 12,
        listing_id: 81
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
  }
}