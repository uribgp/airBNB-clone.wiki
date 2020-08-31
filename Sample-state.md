users: {
  1: {
      id: 1,
      email: "userone@example.com"
  },
  2: {
      id: 2,
      email: "usertwo@example.com"
  },
  3: {
      id: 3,
      email: "userthree@example.com"
}

listings: {

   1: {  
        id: 1
        name: cozy apartment
        type: apartment
        max_occupancy: 3
        location: New York
        booked: None
      }
   2: {  
        id: 2
        name: luxurious apartment
        type: apartment
        max_occupancy: 10
        location: New York
        booked: 'September 17, 2020'
      }
    3: {  
        id: 3
        name: mansion
        type: house
        max_occupancy: 30
        location: New York
        booked: 'November 17, 2020'
      }
}


Bookings: {
         1: { 
            user_id: 1
            listing_id: 3
            date: 'November 17, 2020'
          }
         2: { 
            user_id: 2
            listing_id: 2
            date: 'September 17, 2020'
          }