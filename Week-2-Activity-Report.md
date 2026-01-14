Activities Completed This Week

General Team Activities

Created the basic Dockerfile and docker-compose.yml structure.

Established connection between the C++ application container and the PostgreSQL container.

Finalized the database schema (Student table: ID, Name, Surname, Department, GPA).

Individual Contributions

Student 1 (Damla Urcan): Managed the timeline, ensured container synchronization, and documented the API endpoints.

Student 2 (Elif Kökden): Configured Docker network and volumes to ensure data persistence for PostgreSQL.

Student 3 (Furkan Çamdalı): Implemented the database connection class in C++ using libpqxx or a similar library.

Problems Encountered

Issue: Initial difficulty in making the C++ container wait for the PostgreSQL container to be fully "Ready."

Solution: Implemented a health check in the docker-compose file.

Plan for Next Week

Develop core CRUD (Create, Read, Update, Delete) logic in C++.

Create a simple command-line interface (CLI) for user interaction.

