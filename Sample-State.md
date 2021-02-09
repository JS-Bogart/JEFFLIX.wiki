```js
{
  entities: {
    users: {
      37: {
        id: 37,
        username: "Federico",
        email: "la_dolce8@gmail.com"
      },
      61: {
        id: 61,
        username: "Akira",
        email: "camellia30@yahoo.com"
      }
    },
    movies: {
      1: {
        id: 1,
        title: "Casablanca",
        year: 1942,
        synopsis: "You don't need to know what it's about. It's a perfect movie. Just watch it.",
        imageUrl: "../../app/assets/posters/poster1423.jpeg",
        videoUrl: "../../app/assets/trailers/trailer1423.mp4"
      },
      42: {
        id: 42,
        title: "Come and See",
        year: 1985,
        synopsis: "Watch it and see.",
        imageUrl: "../../app/assets/posters/poster163.jpeg",
        videoUrl: "../../app/assets/trailers/trailer163.mp4"
      }
    },
    genres: {
      23: {
        id: 23,
        genre: "Spaghetti Western"
      },
      24: {
        id: 24,
        genre: "Ramen Western"
      },
      6: {
        id: 6,
        genre: "Italian Neorealist"
      }
    },
    my_list: {
      21: {
        id: 21,
        user_id: 7,
        movie_id: 11
      }
    }
  },
  session: {
    currentUser: 42
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    sessionErrors: ["Sorry, we can't find an account with this email address. Please try again or create a new account"]
  }
}
```