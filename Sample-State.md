## Sample State


```js
{
    entities: {
        users: {
            // There might be different information displayed for each user depending on if the current user is connected as a "friend" or not.
            // 6 is the current user. All the info for 6 will be showing on their own profile page. 
            6: {
               id: 6,
               email: "hulk@smash.com",
               first_name: "Bruce",
               last_name: "Banner",	
               profile_pic: "somepath/angry_green_guy.png",
               work: "Avengers"
               school: "Queens College"
               relationship: "Hulk Smash!"
               bio: "Hulk like talk in third person",
               birthday: "March 15 1989",
               joined: "May 2007" //Month and year
            },
            // The current user can see posts from connected and non-connected friends with the following info:
            18: {
               id: 18,
               first_name: "Tony",
               last_name: "Stark",
               profile_pic: "somepath/cgi_suit.png"
            },
            // After navigating to a specific profile, more details show (whethere they are connected or not)
            24: {
               id: 24,
               first_name: "Steve",
               last_name: "Rogers",
               profile_pic: "somepath/angry_green_guy.png",
               work: "Avengers"
               school: "Brooklyn College"
               relationship: "Complicated"
               profile_pic: "somepath/cap.png",
               bio: "Bucky!",
               joined: "April 2021"
            },
        },
        posts: {
            31: {
               id: 31,
               authorId: 18,
               body: "I am Iron-Man",
               liked: true, // boolean indicating if current user is already liking this post
               num_likes: 12, // Total count of likes for this post
               createdAt: "exact time and date"
            },
            38: {
               id: 38,
               authorId: 24,
               body: "I'm the captian now",
               liked: true, 
               likes: 5,
               createdAt: "exact time and date"
            },
            39: {
               id: 39,
               authorId: 18,
               body: "I'm gonna make another robot",
               liked: false, 
               likes:  3,
               createdAt: "exact time and date"
            },
            42: {
               id: 42,
               authorId: 11,
               body: "Hulk no like this",
               liked: false, 
               likes: 1,
               createdAt: "exact time and date"
            },
            45: {
               id: 45,
               authorId: 18,
               body: "My heart will go on",
               liked: false, 
               likes: 0,
               createdAt: "exact time and date"
            }
        },
        replies: {
            2: {
               id: 2,
               parentPostId: 38,
               body: "I prefer Lord of the Rings!",
               authorId: 11,
               likes: 1,
               createdAt: "exact time and date"
            },
            4: {
               id: 4,
               parentPostId: 38,
               body: "Hobbits are cute",
               authorId: 18,
               likes: 1,
               createdAt: "exact time and date"
            },
            8: {
               id: 2,
               parentPostId: 42,
               body: "What is going on in Afganistan?!",
               authorId: 24,
               likes: 0,
               createdAt: "exact time and date"
            },
        },
        follows: {
            21: {
               id: 21,
               followerId: 11,
               followeeId: 24,
               connected: true
            },
            26: {
               id: 26,
               followerId: 18,
               followeeId: 11,
               connected: true
            },
            27: {
               id: 27,
               followerId: 24,
               followeeId: 11,
               connected: false
            },
            30: {
               id: 30,
               followerId: 18,
               followeeId: 24,
               connected: true
            }
        },
    },
    ui: {
       modal: "signup" // if not signed in
    },
    session: {
        currentUserId: 6,     
    },
    errors: {
        login: ["Nope! Credentials are incorrect"],
    }
}
```
