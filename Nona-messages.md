These are the message sent to, from, and internally in Nona.

# Message format
Each message is serialized as Apache Avro, because I say so.

Each message has a `type` field, which uniquely identifies the fields present in the message.

# Topics
These are the topics in Kafka.

- **nona.source.\<team\>.\<user id\>**

    All events sourced from the user is stored here. In

- **nona.chat.\<team\>.\<user id\>**

    All events are sent to the Slack integration.

# Interface messages
These messages are sent from and to outside systems, such as the Slack bot which is communicating with the rest of the team.

## Incoming
- **user_requested_puzzle**
  
  The user requests the puzzle.
  + **user**
  + **team**

## Outgoing
- **puzzle_reply**

  Send the current puzzle to the user.
  + **user**
  + **team**
  + **puzzle**