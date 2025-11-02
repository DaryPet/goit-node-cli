# GoIT Node.js CLI Contact Manager

A command-line interface application for managing contacts built with Node.js and Commander.

## Features

- **List all contacts** - Display all contacts in a table format
- **Get contact by ID** - Retrieve a specific contact by its ID
- **Add new contact** - Create a new contact with name, email, and phone
- **Remove contact** - Delete a contact by ID

## Installation

1. Clone the repository
2. Install dependencies:
```bash
npm install

# List all contacts
node index.js -a list

# Get contact by ID
node index.js -a get -i <contactId>

# Add new contact
node index.js -a add -n <name> -e <email> -p <phone>

# Remove contact
node index.js -a remove -i <contactId>