# Redux State Shape

## Basic Structure for our redux state

```javascript
{
  session: {},
  users: {},
  games: {},
  reviews: {},
  scores: {},
  ui: {}
}
```

## Session  
Current user info

```javascript
session: {
  user: { id: 1, username: "gamer123" } || null
}
```

## Users  
All user profiles

```javascript
users: {
  1: { id: 1, username: "gamer123", avatarUrl: "/img1.png", bio: "High score hunter" },
  2: { id: 2, username: "arcadeQueen", avatarUrl: "/img2.png", bio: "Speedrun champ" }
}
```

## Games  
All games, user-submitted games, current game

```javascript
games: {
  allGames: {
    1: { id: 1, title: "Alien Blaster", createdBy: 2 },
    2: { id: 2, title: "Pixel Racer", createdBy: 1 }
  },
  userGames: {
    2: { id: 2, title: "Pixel Racer", createdBy: 1 }
  },
  currentGame: { id: 1, title: "Alien Blaster", createdBy: 2 }
}
```

## Reviews  
Reviews organized by game

```javascript
reviews: {
  byGame: {
    1: [
      { id: 10, userId: 2, content: "Great game!", rating: 5 },
      { id: 11, userId: 3, content: "Not bad", rating: 4 }
    ],
    2: [
      { id: 12, userId: 1, content: "Super fun", rating: 5 }
    ]
  }
}
```

## Scores  
Leaderboard scores organized by game

```javascript
scores: {
  byGame: {
    1: [
      { id: 1, userId: 1, value: 3000 },
      { id: 2, userId: 2, value: 2800 }
    ],
    2: [
      { id: 3, userId: 3, value: 4500 }
    ]
  }
}
```

## UI  
Loading states, modal toggles, and form errors

```javascript
ui: {
  loading: {
    games: false,
    reviews: false
  },
  errors: {
    login: null,
    signup: null
  },
  modals: {
    loginModalOpen: false,
    leaderboardOpen: true
  }
}
```