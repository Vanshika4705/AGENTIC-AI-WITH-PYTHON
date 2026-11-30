
# Day 21 – Delegate AI: Project Setup & Contact Management

**Date:** 22nd July 2026

##  Overview

Today was the first day of working on **Delegate AI**, an AI-powered assistant that aims to make task management and communication easier through intelligent voice interactions.

The main focus of the session was to set up the project properly and prepare the basic infrastructure for future development. We started by creating the project directory, organizing the files, installing the required Python libraries, and configuring the external services.

We also worked on contact management. Since the AI assistant will eventually make outbound phone calls, it needs access to contact information. For this, we created a JSON file containing sample contacts and developed a utility to import those details into MongoDB Atlas.

##  Topics Covered

- Introduction to Delegate AI
- Python project structure and organization
- Modular programming
- Installing Python dependencies
- Environment variable configuration
- OpenAI API setup
- ElevenLabs API setup
- MongoDB Atlas connectivity
- JSON file handling
- Contact management
- Importing data into MongoDB

## 1. Getting Started with Delegate AI

Delegate AI is designed to act as an intelligent assistant that can help users manage tasks and communicate through AI-powered voice interactions.

Before moving towards advanced features, we needed to establish a proper project foundation. This included organizing the application, configuring the required services, and setting up the database.

## 2. Setting Up the Project Structure

The first task was to create the Delegate AI project directory and organize the source files into separate folders.

We followed a modular approach so that different parts of the application could be managed independently.

The main components included:

- **Data:** Stores sample contact information.
- **Database:** Handles MongoDB connections and operations.
- **Utils:** Contains reusable utility functions.
- **Main Application:** Acts as the starting point of the project.
- **Environment File:** Stores API keys and database configuration.
- **Requirements:** Contains the Python dependencies needed for the project.

This structure makes the project easier to understand, maintain, and expand in the future.

## 3. Installing Required Dependencies

After setting up the directory structure, we installed the Python libraries required for the project.

Some of the important technologies and libraries used were:

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenAI | AI integration |
| ElevenLabs | Voice AI functionality |
| PyMongo | Connecting Python with MongoDB |
| Python-dotenv | Managing environment variables |
| JSON | Storing contact information |

These libraries provide the basic tools required to develop the Delegate AI application.

## 4. Configuring External Services

We configured the external services required for the project using environment variables.

The configuration included:

- **OpenAI API:** For future AI-powered functionality.
- **ElevenLabs API:** For voice-based interactions.
- **MongoDB Atlas:** For storing and managing contact information.

Instead of directly writing API keys into the Python files, we used a separate environment configuration file. This helps keep sensitive credentials separate from the application code.

## 5. Working with MongoDB Atlas

We used MongoDB Atlas as the cloud database for Delegate AI.

During this activity, I learned about databases, collections, documents, and how Python applications communicate with MongoDB.

We also implemented a reusable MongoDB helper class to handle database connections and access different collections.

This made database operations easier to manage without repeatedly writing connection logic.

## 6. Contact Management System

One of the main tasks of the day was developing the contact management functionality.

The AI assistant will need contact details whenever it has to initiate an outbound phone call. To manage this information, we created a JSON file containing sample contact records.

The contact information included:

| Field | Description |
|---|---|
| Name | Contact's full name |
| Phone Number | Contact's phone number |
| Email | Contact's email address |

We developed a utility function that reads the JSON file and transfers the contact information into MongoDB Atlas.

The best part of using JSON is that contact details can be added or modified easily without making changes to the main application code.

## 7. Importing Contacts into MongoDB

After creating the JSON file, we worked on importing its data into the MongoDB database.

The process involved:

1. Creating a JSON file with sample contact information.
2. Reading the contact records from the file.
3. Connecting the application to MongoDB Atlas.
4. Accessing the contacts collection.
5. Inserting or updating the contact information.
6. Checking whether the records were successfully stored.

This activity helped me understand how data can be transferred from a local file into a cloud database.

## 8. Practical Work Completed

During today's hands-on session, I completed the following tasks:

- Created the Delegate AI project directory.
- Organized the source files into separate modules.
- Installed the required Python dependencies.
- Configured OpenAI, ElevenLabs, and MongoDB.
- Implemented a reusable MongoDB helper class.
- Created a JSON file containing sample contacts.
- Developed a utility function to read contact information.
- Connected Python with MongoDB Atlas.
- Imported contact details into the database.
- Verified the stored contact records.

## 9. Assignment

The assigned task was to build the initial foundation of the Delegate AI project.

The requirements included:

- Creating the complete project directory structure.
- Installing all required dependencies.
- Configuring external AI services.
- Connecting MongoDB Atlas.
- Creating a reusable database helper class.
- Preparing a JSON file containing sample contacts.
- Importing contact information into MongoDB.
- Verifying that the data was stored successfully.

##  Key Learning Outcomes

By the end of the session, I gained practical knowledge of:

- Organizing a Python project using modular architecture.
- Managing dependencies and environment variables.
- Configuring external APIs securely.
- Connecting Python applications with MongoDB Atlas.
- Working with MongoDB databases and collections.
- Reading and processing JSON files.
- Creating reusable database components.
- Importing and managing contact information.

## Personal Reflection

Today's session gave me a better understanding of what goes into building an AI-powered application from scratch. I realized that before implementing intelligent features, it is important to have a properly organized project, a reliable database connection, and a secure configuration system.

Working on the contact management functionality was especially useful because it showed me how information can be collected from a JSON file and stored in MongoDB for future use.

Overall, Day 1 was about building the foundation of Delegate AI. I am looking forward to implementing more advanced features, especially intelligent task management and AI-powered phone calling, in the upcoming sessions.

---

###  Technologies Used

`Python` `MongoDB Atlas` `OpenAI API` `ElevenLabs` `PyMongo` `JSON` `Python-dotenv`

**GitHub Commit:** `Day 1 - Delegate AI Project Setup and Contact Management`
