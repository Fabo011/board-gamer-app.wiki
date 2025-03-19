Since Firebase uses a NoSQL structure, we should think in terms of documents rather than traditional relational tables. The best approach is to have a single Firestore collection where each document represents a game group and contains embedded data for all functionalities.

Here is the database document store schema:
```json
{
  "groupname": "Friday Gamers",
  "grouppassword": "secure123",
  "created_at": "2024-03-19T18:30:00Z",
  "users": [
    {
      "usermail": "player1@example.com",
      "name": "Alice"
    },
    {
      "usermail": "player2@example.com",
      "name": "Bob"
    },
    {
      "usermail": "player3@example.com",
      "name": "Charlie"
    }
  ],
  "next_host_index": 0,
  "events": [
    {
      "event_id": "evt123",
      "event_status": "created", // created or done 
      "date": "2024-03-22T20:00:00Z",
      "location": "Alice's House",
      "host": "player1@example.com",
      "suggested_games": ["Catan", "Carcassonne"],
      "votes": {
        "player1@example.com": "Catan",
        "player2@example.com": "Carcassonne"
      },
      "ratings": {
        "host": 5,
        "food": 4,
        "overall_experience": 5
      }
    }
  ],
  "messages": [
    {
      "sender": "player2@example.com",
      "message": "I'm running late, sorry!",
      "timestamp": "2024-03-22T19:45:00Z"
    }
  ]
}
```