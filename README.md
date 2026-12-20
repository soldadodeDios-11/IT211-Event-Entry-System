# IT211-Event-Entry-System
Shared repository for the IT211 Event Entry System project, including source code, UML diagrams, and documentation.

# README
## Event Entry and Crowd Control System

### Project Description
The Event Entry and Crowd Control System is a Java-based concert entry simulation that helps staff manage attendee registration, ticket generation, ticket validation, gate access, entry queues, and venue occupancy. It also includes ticket assistance and CSV file storage for keeping event records.

### Group Members and Class Assignments

| Group Member           | Classes Written                          |
|---|---|
| Ron Gabriel Anonuevo   | TicketAssistance, EventEntryApplication  |
| Janice Jazareno        | Ticket, Attendee                         |
| Irish Merca            | TicketValidator, Staff View              |
| Rysa Gobole            | Gate, TicketValidator                    |
| Mark Andrew Funtaniel  | CsvDataStore, AreaAccessController       |
| Raniel Ace Fuller      | OccupancyMonitor, EntryQueue             |

All members contributed to reviewing the system's classes, sharing ideas, giving feedback, and suggesting improvements to make sure the code followed the project requirements. Class development and improvements were done through the group's collaboration.

### Technologies Used
- Java (JDK 8 or later)
- HTML, CSS, and JavaScript
- CSV for data storage

### How to Run the Program

**Requirements:** JDK 8 or later installed on the computer.

1. Extract the project ZIP file.
2. Open Command Prompt or Terminal inside the project folder containing the Java source files.
3. Compile all Java files:

   ```bash
   javac *.java
   ```

4. Run the program using the console interface:

   ```bash
   java Main
   ```

5. To open the web dashboard instead, run:

   ```bash
   java Main --web
   ```

6. Open a browser and visit:

   `http://localhost:8080`

Keep the terminal open while using the web dashboard. Press `Ctrl+C` to stop the application.

### Data Storage
The system automatically saves and loads event records through three CSV files:

- `data/attendees.csv`
- `data/tickets.csv`
- `data/assistance.csv`

### Note
This project is a simulation developed for academic purposes. Ticket scanning, payment processing, and attendee entry are simulated through the application.
