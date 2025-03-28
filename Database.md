Since Firebase uses a NoSQL structure, we should think in terms of documents rather than traditional relational tables. The best approach is to have a single Firestore collection where each document represents a game group and contains embedded data for all functionalities.

### Database document store schema
```json
{
  "groupname": "Friday Gamers",
  "grouppassword": "secure123",
  "created_at": "2024-03-19T18:30:00Z",
  "players": [
    {
      "name": "Alice",
      "fcm_token": "fcm_token_123"
    },
    {
      "name": "Bob",
      "fcm_token": "fcm_token_456"
    },
    {
      "name": "Charlie",
      "fcm_token": "fcm_token_789"
    }
  ],
  "next_host_index": 0, // Default is 0
  "events": [
    {
      "event_id": "evt123",
      "event_status": "created", // created or done 
      "date": "2024-03-22T20:00:00Z",
      "location": "Alice's House",
      "host": "player1@example.com",
      "game_votes": [
        {
          "game": "Chess",
          "votes": 1 // Default value is 0
        },
        {
          "game": "Memory",
          "votes": 1
        }
      ],
      "ratings": {
        "host": 5,
        "food": 4,
        "overall_experience": 5
      }
     "cuisine": [
       {
          "kind": "Österreichisch",
          "count": 0 // Default value is 0
      },
    ]
    }
  ]
}
```