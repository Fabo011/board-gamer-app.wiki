![board-game-app-activities-without-login](https://github.com/user-attachments/assets/998baf10-7398-45eb-a7f1-93f275b21188)

1. Group assignment activity. The user can create a group or assign to an existing group. 
- Toggle on means create a new group with entered group name and group password. 
- Check if the group name already exists.
- Toggle of means the group already exist. 
- Search for the group in the database and check the group password.
- Add the player in players database collection if not exist.
- Save "fcm_token" to player.
2. Dashboard activity.

### Implementation
In general we should use MVC (Model View Controller) that we can develop on the same activity for example on the dashboard activity without creating a massive conflicts.

![MVC-Architecture](https://github.com/user-attachments/assets/da29b212-e31a-4c1f-85c7-6e6ced706d5a)

**Differences between sql and document store in terms of naming.**

| SQL Term      | Document Store Equivalent |
|--------------|--------------------------|
| Database     | Database (same term)     |
| Table        | Collection                |
| Row          | Document                  |
| Column       | Field                     |
| Foreign Key  | Reference (if needed)    |
| Index        | Index (same term)         |
| Join         | Embedded Documents / Manual Reference |


### Requirements

Note: Every requirement shall have there own Java Object Model and shall then be imported in controler MainActivity in our case probably dashboard activity.

**Als Spieler:in möchte ich immer wissen, wann und wo der nächste Spieltermin stattfindet, um ihn nicht
zu verpassen.**
- Button to create events collection.
- Save event in events collection, see database docs.
- Fetch data from database events collection.
- Visualize data (events) in app.
- The latest event shall be visualized first.

**Als Spieler:in möchte ich, dass sich die Gruppe immer turnusmäßig bei einem:einer anderen Spieler:in zu
Hause trifft, damit die mit der Einladung verbundenen Aufwände gleich verteilt sind.**
- Players are stored one after the next in document store, so when we fetch players in a array, players are numbered for example from 0 - 6 when the players table consists of 7 players. In "next_host_index" field we save the latest host, so to find out the host just calculate next_host_index +1 and check what player is listed with that certain number.
- Send a notification in the group with fcm_tokens who`s the next in the row to host an event. This person shall create the next event.


**Als Spieler:in möchte ich ein oder mehrere Spiele vorschlagen können, um den Spieleabend mitgestalten
zu können.**
- Create a button in the visualized event to propose games. Save game proposal in database "game_votes" collection.


**Als Spieler:in möchte ich im Vorfeld des Termins über die vorgeschlagenen Spiele abstimmen können,
um den Spieleabend mitgestalten zu können.**
- Create a button in the visualized event for voting. Increase the number in "votes" field.


**Als Spieler:in möchte ich den:die Gastgeber:in, das Essen und den Abend allgemein im Anschluss an den
Termin bewerten können.**
- Create a button in the visualized event to add ratings in "ratings" collection.


**Als Spieler:in möchte ich allen anderen Spieler:innen schnell eine Nachricht zukommen lassen können,
um mich entschuldigen zu können, falls ich mich verspäten sollte.**
- Just send a notification to the players in the group with fcm_tokens
