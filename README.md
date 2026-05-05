# Tier 2. Module 6 - Fullstack Web Development with Python

## Topic 8. Homework - Building a REST API. Application Architecture

### Description

REST API for storing and managing contacts. The API is built using the FastAPI infrastructure and SQLAlchemy for database management.

### Instruction

Python >=3.14 and Poetry >= 2.3 are required to run the code.

1. Clone The Repo

```bash
git clone https://github.com/Coffee-2-Go/goit-pythonweb-hw-08.git
cd goit-pythonweb-hw-08
```

2. Configure Environment Variables

Create a local `.env` file from `.env.example` and fill in your own values:

```bash
cp .env.example .env
```

3. Start applicaton

```bash
docker compose up --build
```

4. Run migrations

```bash
docker exec -it contacts-app alembic revision --autogenerate -m "Create contacts table"
docker exec -it contacts-app alembic upgrade head
```

5. Stop the container and remove the REST API volume

```bash
docker compose down -v
```

### Technical task

1. **Contacts**

To store your system's contacts, you need to organize a database that will contain all the necessary information.

This information should include:

- First name
- Last name
- Email address
- Phone number
- Birthday
- Additional data (optional)

2. **API**

The API you are developing should support basic data operations. Below is a list of actions that your API should be able to perform:

- Create a new contact
- Get a list of all contacts
- Get a single contact by ID
- Update an existing contact
- Delete a contact

3. **CRUD API**

In addition to the basic CRUD functionality, the API should also have the following features:

- Contacts should be searchable by first name, last name, or email address (Query parameters).
- The API should be able to get a list of contacts with birthdays for the next 7 days.

### General requirements for completing the homework

1. Using the FastAPI framework to create the API
2. Using the SQLAlchemy ORM to work with the database
3. PostgreSQL should be used as the database.
4. Support for CRUD operations for contacts
5. Support for storing the contact's date of birth
6. Provide Swagger documentation for the REST API
7. Using the Pydantic data validation module
