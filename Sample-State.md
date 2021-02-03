```js
{
  entities: {
    users: {
      37: {
        id: 37,
        username: "Federico",
        email: "la_dolce8@gmail.com",
        password_digest: "fsad7ty27f13t52731t5w6347f812y5",
        session_token: "ash378hg12476y"
      },
      69: {
        id: 69,
        username: "Akira",
        email: "camellia30@yahoo.com",
        password_digest: "uah532y10598yq364q3h46n4qg85yq",
        session_token: "a8w35yna098356"
      }
    },
    movies: {
      1: {
        id: 1,
        title: "Casablanca",
        year: 1942,
        synopsis: "You don't need to know what it's about. It's a perfect movie. Just watch it.",
        director_id: 45
      },
      42: {
        id: 42,
        title: "Come and See",
        year: 1985,
        synopsis: "Watch it and see.",
        director_id: 12
      }
    },
    actors: {
      78: {
        id: 78,
        name: "Daniel Day-Lewis",
      },
      54: {
        id: 54,
        name: "Ingrid Bergman"
      },
      27: {
        id: 27,
        name: "Philip Seymour Hoffman"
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
    castings: {
      4: {
        id: 4,
        actor_id: 76,
        movie_id: 82
      }
    },
    movie_genres: {
      90: {
        id: 90,
        actor_id: 52,
        movie_id: 56
      }
    },
    my_list: {
      21: {
        id: 21,
        actor_id: 7,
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
    email: ["Sorry, we can't find an account with this email address. Please try again or create a new account"],
    password: ["Incorrect password. Please try again."],
    sessionErrors: []
  }
}
```