# Sample State

``` {
  entities: {
    users: {
      1: {
           id: 1
           email: "sohrobyrobrob@gmail.com"
           name: "Sohrob Ibrahimi"
           birthday: "04-08-1999" //month-day-year
           gender: "m"
           school: "gmu"
           city: "Washington DC"
           work: "Software Engineer"
           bio: "i make things"
         },
      2: {
           id: 2
           email: "captaina123@hotmail.com"
           name: "Steve Rogers"
           birthday: "07-04-1918"
           gender: "m"
           school: "n/a"
           city: "Brookyln"
           work: "Avenger"
           bio: "I can do this all day"
         },
      3: {
           id: 3
           email: "autobotleader@whitehouse.gov"
           name: "Optimus Prime"
           birthday: "01-01-0001"
           gender: "m"
           school: "Cybertron University"
           city: "Iacon"
           work: "Commander of the Autobots"
           bio: "You got the touch... You got the power, YEAH!"
         },
         ...
    },
    posts: {
      1: {
        id: 1,
        body: "Where's my shield?",
        authorId: 2,
      },
      2: {
        id: 2,
        body: "Just destroyed Megatron LOL",
        authorId: 3
      }
    },
    comments: {
      1: {
        id: 1,
        body: "I hid it somewhere - TS",
        postId: 1,
        commentAuthorId: 7
      },
      2: {
        id: 2,
        body: "decepticons r trash",
        postId: 3,
        commentAuthorId: 5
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
        userId1: 1,
        userId2: 3,
      },
      2: {
        id: 2,
        userId1: 3,
        userId2: 1,
      }
    }
  }
}
 ```