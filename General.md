
Kuiperbowl uses WebSockets to connect clients to a room. Real-time updates
are handled client-side with the server acting as a central source of truth for timing
and scoring. The client is responsible for retrieving and displaying the current state
of a room, providing an interface for user commands, and telling the server to update its
state. The server is responsible for checking user buzzes against answers and updating
room state upon request by clients.

## WebSocket

WebSocket payloads have the following form:

    {
        user_id : string
        request_type : string
        content : string
    }

### Request types
  - `new_user`: Assigns a new user to client
  - `join`: Joins room
  - `leave`: Leaves room
  - `ping`: Updates room and retrieves info from room
  - `buzz_init`: Claims buzz for a question
  - `buzz_answer`: Submits answer for question after claiming buzz
  - `next`: Requests next question
  - `set_name`: Sets user handle
  - `get_answer`: Requests answer to question
  - `set_category`: Sets room category
  - `set_difficulty`: Sets room difficulty
  - `reset_score`: Resets user score
  - `chat`: Posts chat message

## Room states
  - `IDLE`: Question has ended and no new question has been loaded
  - `PLAYING`: Question is being read out
  - `CONTEST`: A player has claimed the current question

## Database models
  - `Room`: Room that serves quizbowl questions
  - `User`: User with name and ID tied to site
  - `Player`: Player with points tied to room
  - `Question`: Quizbowl question
  - `Message`: Message posted by a player in a room