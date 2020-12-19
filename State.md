```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bcwan",
        email: "bcwan@gmail.com",
      },
      82: {
        id: 82,
        username: "sammy_the_redux_slug",
        email: "sammy@ucsc.edu",
      }
    },
    goals: {
      21: {
        title: "Invest in 401k in December",
        id: 21,
        user_id: 1,
        description: "Read up on how to set up 401k",
        solved: false,
      },
    },
    comments: {
      10: {
        id: 10,
        goal_id: 21,
        description: "How does this question work?",
        user_id: 1,
      },
    },
  },
  ui: {
      loading: true/false
  },
  errors: {
      login: ["Incorrect username/password combination"],
      questionForm: ["Please fill out question textbox and description"],
      answerForm: ["Please fill an answer"]
  },
  session: { currentUserId: 88 }
}

```