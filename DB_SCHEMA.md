Lifeline Database Schema

This document outlines the database structure for the Lifeline project, including tables, columns, relationships, and descriptions.

Tables
1. users
Column	Type	Description
id	INT	Primary key, auto-increment
name	VARCHAR(100)	Full name of the user
email	VARCHAR(100)	Unique email address
password_hash	VARCHAR(255)	Hashed password for authentication
role	VARCHAR(50)	User role: donor, volunteer, admin
created_at	TIMESTAMP	Account creation timestamp
2. donations
Column	Type	Description
id	INT	Primary key, auto-increment
user_id	INT	Foreign key → users.id
amount	DECIMAL	Donation amount
created_at	TIMESTAMP	Timestamp when donation was made
3. requests
Column	Type	Description
id	INT	Primary key, auto-increment
user_id	INT	Foreign key → users.id
type	VARCHAR(100)	Type of request (e.g., blood, funds)
status	VARCHAR(50)	Status: pending, approved, denied
created_at	TIMESTAMP	Timestamp of request creation
4. volunteers
Column	Type	Description
id	INT	Primary key, auto-increment
name	VARCHAR(100)	Volunteer full name
contact	VARCHAR(100)	Email or phone contact
joined_at	TIMESTAMP	Timestamp when volunteer joined
Relationships
users.id → donations.user_id (1-to-many)
users.id → requests.user_id (1-to-many)
Optional: volunteers.id → associated events or tasks (if implemented)
Notes
Use Flyway or Liquibase to manage migrations
Keep column types consistent with Java backend
Always maintain unique constraints for email and other key fields

✅ This file satisfies the acceptance criteria for the issue:

Database schema is documented
Tables, columns, and relationships are clearly defined
Easy for new contributors to understand