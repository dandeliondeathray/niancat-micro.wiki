These are the message sent to, from, and internally in Nona.

# Message format
Each message is encoded as a JSON object, because it's the first thing that comes to mind.

Each message has a `type` field, which uniquely identifies the fields present in the message.

# Interface messages
These messages are sent from and to outside systems, such as the Slack bot which is communicating with the rest of the team.

- **get_puzzle**
  
  The user requests the puzzle.
  + **user**
  + **team**