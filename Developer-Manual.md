# LitePolis Database Example Developer Manual

This manual provides instructions for developers looking to import and utilize the LitePolis database example code in their projects. The central interface for interacting with the database is the `DatabaseActor` class.

## Introduction

This repository, `LitePolis-database-example`, provides an example of how to structure and interact with a database for a fictional city-building game called LitePolis. It includes example data models for users, conversations, and comments, and the `DatabaseActor` class likely encapsulates the logic for interacting with these models.

> **Python 3.x:** This library is written in Python.

## Installation

You can install the `litepolis-database-example` library using pip:

```bash
pip install litepolis-database-example
```

## Configuration

The database URL for the `litepolis-database-example` library can be configured in different ways depending on the environment:

### Production Configuration

In a production environment, you can configure the database URL by editing the `~/.litepolis/config.conf` file. Look for the `[litepolis_database_example]` section within this file and modify the database URL setting. For example:

```ini
[LitePolis_database_example]
database_url = your_production_database_url
```

### Testing Configuration

For testing purposes, you can configure the default database URL by directly modifying the `litepolis_database_example.DEFAULT_CONFIG["database_url"]` variable within the library's code. This is typically done in your test setup. For example:

```python
import litepolis_database_example

litepolis_database_example.DEFAULT_CONFIG["database_url"] = "your_testing_database_url"
```

## Usage

This section demonstrates how to import and use the `DatabaseActor` class and its methods for interacting with users, conversations, and comments.

### Importing the `DatabaseActor` Class

After installing the library, you can import the `DatabaseActor` class like this:

```python
from litepolis_database_example import DatabaseActor
```

### Interacting with Users (Based on `Users.py`)

The `DatabaseActor` should provide methods to interact with user data. Based on the `Users.py` file, you might expect methods for creating, retrieving, updating, and deleting users.

```python
# Example usage (these method names are illustrative - check the actual implementation):

# Create a new user
user_id = DatabaseActor.create_user(username="Alice", email="alice@example.com")
print(f"Created user with ID: {user_id}")

# Get a user by ID
user = DatabaseActor.get_user(user_id)
if user:
    print(f"Retrieved user: {user}")
    print(f"Username: {user['username']}")

# Get a user by username
user_by_name = DatabaseActor.get_user_by_username("Alice")
if user_by_name:
    print(f"Retrieved user by username: {user_by_name}")

# Update a user's email
DatabaseActor.update_user(user_id, email="alice.updated@example.com")

# Delete a user
# DatabaseActor.delete_user(user_id)
```

**Examine the `Users.py` file:** This file likely defines the structure of the user data (e.g., fields like `user_id`, `username`, `email`). The `DatabaseActor` will likely use this structure when interacting with user data in the database.

### Interacting with Conversations (Based on `Conversations.py`)

Similarly, the `DatabaseActor` should have methods to manage conversations. Based on `Conversations.py`, you might expect methods to create, retrieve, and manage conversations.

```python
# Example usage (these method names are illustrative - check the actual implementation):

# Create a new conversation
conversation_id = DatabaseActor.create_conversation(title="Project Discussion")
print(f"Created conversation with ID: {conversation_id}")

# Get a conversation by ID
conversation = DatabaseActor.get_conversation(conversation_id)
if conversation:
    print(f"Retrieved conversation: {conversation}")
    print(f"Conversation Title: {conversation['title']}")

# Add a user to a conversation
# DatabaseActor.add_user_to_conversation(conversation_id, user_id)

# Get all conversations
# all_conversations = DatabaseActor.get_all_conversations()
# print(f"All Conversations: {all_conversations}")
```

**Examine the `Conversations.py` file:** This file likely defines the structure of conversation data (e.g., fields like `conversation_id`, `title`, participants).

### Interacting with Comments (Based on `Comments.py`)

The `DatabaseActor` should also provide methods to handle comments. Based on `Comments.py`, you can anticipate methods for creating, retrieving, and managing comments within conversations.

```python
# Example usage (these method names are illustrative - check the actual implementation):

# Add a comment to a conversation
comment_id = DatabaseActor.add_comment(
    conversation_id=conversation_id,
    user_id=user_id,
    text="This is the first comment."
)
print(f"Added comment with ID: {comment_id}")

# Get comments for a specific conversation
comments = DatabaseActor.get_comments_for_conversation(conversation_id)
if comments:
    print(f"Comments for conversation {conversation_id}: {comments}")

# Get a specific comment by ID
comment = DatabaseActor.get_comment(comment_id)
if comment:
    print(f"Retrieved comment: {comment}")
    print(f"Comment Text: {comment['text']}")
```

**Examine the `Comments.py` file:** This file likely defines the structure of comment data (e.g., fields like `comment_id`, `conversation_id`, `user_id`, `text`, timestamp).
