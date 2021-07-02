# Sample State

``` {
  entities: {
    users: {
      1: {
           id: 1
           email: "sohrobyrobrob@gmail.com"
           fname: "Sohrob"
           lname: "Ibrahimi"
           birthday: "04-08-1999" //month-day-year
           gender: "m"
           school: "gmu"
           city: "Washington DC"
           work: "Software Engineer"
           bio: "i make things"
           profile_photo_url: "photo_url.png"
           cover_photo_url: "cover_photo_url.png"
         },
      2: {
           id: 2
           email: "captaina123@hotmail.com"
           fname: "Steve"
           lname: "Rogers"
           birthday: "07-04-1918"
           gender: "m"
           school: "n/a"
           city: "Brookyln"
           work: "Avenger"
           bio: "I can do this all day"
           profile_photo_url: "photo_url.png"
           cover_photo_url: "cover_photo_url.png"
         },
      3: {
           id: 3
           email: "autobotleader@whitehouse.gov"
           fname: "Optimus"
           lname: "Prime"
           birthday: "01-01-0001"
           gender: "m"
           school: "Cybertron University"
           city: "Iacon"
           work: "Commander of the Autobots"
           bio: "You got the touch... You got the power, YEAH!"
           profile_photo_url: "photo_url.png"
           cover_photo_url: "cover_photo_url.png"
         },
         ...
    },
    posts: {
      1: {
        id: 1,
        wallId: 1
        body: "Where's my shield?",
        authorId: 2,
        createdAt: `dataTimeFormatofSomeSort`
      },
      2: {
        id: 2,
        wallId: 1
        body: "Just destroyed Megatron LOL",
        authorId: 3,
        createdAt: `dataTimeFormatofSomeSort`
      }
    },
    comments: {
      1: {
        id: 1,
        body: "I hid it somewhere - TS",
        postId: 1,
        commentAuthorId: 7
        createdAt: `dataTimeFormatofSomeSort`
      },
      2: {
        id: 2,
        body: "decepticons r trash",
        postId: 3,
        commentAuthorId: 5
        createdAt: `dataTimeFormatofSomeSort`
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        entityType: "post",
        entityId: 1
      },
      2: {
        id: 2,
        userId: 1,
        entityType: "comment",
        entityId: 1
      }
    },
    friends: {
      1: {
        id: 1,
        userId1: 1,
        userId2: 2,

      },
      2: {
        id: 2,
        userId1: 2,
        userId2: 1,
      }
    },
    friendRequests: {
      1: {
        id: 1,
        requesterId: 1,
        requesteeId: 3,
      },
      2: {
        id: 2,
        requesterId: 3,
        requesteeId: 1,
      }
    }
  },
    ui: {
        loading: false,
        modal: "signup" 
    },
    session: {
        currentUserId: 11,
    },
    errors: {
        login: ["Invalid login"],
        postSubmit: ["Post cannot be blank"]
        commentSubmit: ["Comments cannot be blank"]
    }
}
 ```