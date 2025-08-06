User Profile Routes: 

GET    /api/users/:userId              # Get a single user's profile

GET    /api/users/:userId/scores       # Get all scores by a specific user

PUT    /api/users/:userId              # Update a user profile

DELETE /api/users/:userId              # Delete a user profile

POST   /api/users                      # Sign up (create user)



Game Library Routes:

GET    /api/games                      # Get all games

GET    /api/games/:gameId               # Get single game by ID

POST   /api/games                      # Create a new game

PUT    /api/games/:gameId               # Update a game

DELETE /api/games/:gameId               # Delete a game



Review Routes

GET    /api/games/:gameId/reviews       # Get all reviews for a game

POST   /api/games/:gameId/reviews       # Create a review for a game

PUT    /api/reviews/:reviewId           # Update a review

DELETE /api/reviews/:reviewId           # Delete a review



High Score Routes:

GET    /api/games/:gameId/scores        # Get leaderboard for a game

POST   /api/games/:gameId/scores        # Submit a new score

PUT    /api/scores/:scoreId             # Update an existing score

DELETE /api/scores/:scoreId             # Delete a score
