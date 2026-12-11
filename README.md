Module 6: ASP.NET Core & REST API Development

Use Case: Customer Order Tracking System Use Case: Simple Student Directory API

Question: You are building a basic Student Directory API using ASP.NET Core Web API. Store a list of students in memory using a static List inside your controller so the data stays saved while the app is running.

Requirements:

Model: Create a Student class with three properties: Id (int), Name (string), and Department (string).
Endpoints: Create a StudentsController with the following four basic endpoints: GET /api/students — Returns the full list of all students (200 OK). GET /api/students/{id} — Finds a student by Id. If found, return the student (200 OK). If not found, return 404 Not Found. POST /api/students — Adds a new student to the list and returns 201 Created (or 200 OK with the updated list). DELETE /api/students/{id} — Removes a student by Id. Return 200 OK if deleted, or 404 Not Found if the ID doesn't exist.
