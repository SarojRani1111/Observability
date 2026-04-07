Day 1 - Logging Fundamentals

Overview

In today’s session, I learned the fundamentals of logging and implemented a basic lab to understand how logs are generated and stored. Logging is essential for tracking system activities, debugging issues, and ensuring application reliability.

 What is Logging?

Logging is the process of recording events happening within a system or application.

It helps to:

Track application behavior
Store information for debugging
Maintain audit records


Real-World Examples
ATM transaction logs
Bank SMS alerts
Website access logs


 Why Logging is Important?

Logging plays a key role in:

 Debugging issues
 Tracking user activity
 Security auditing
 Performance analysis



 Monitoring vs Logging
Monitoring	     Logging
Metrics-based	 Event-based
Real-time alerts	Historical data
CPU, Memory usage	Errors, Requests

Types of Logs
Application Logs
System Logs
Access Logs
Error Logs
Security Logs

 Log Levels
DEBUG
INFO
WARN
ERROR
FATAL


 Sample Logs:

info: User logged in {"timestamp":"2026-04-07T20:37:10.398Z"}
warn: Low memory warning {"timestamp":"2026-04-07T20:37:10.401Z"}
error: Database connection failed {"timestamp":"2026-04-07T20:37:10.402Z"}

 Log Flow Architecture
Application → Log File → Log Agent → Storage → Dashboard

 Challenges Without Logging
-No visibility into system behavior
-Difficult to debug issues
-Increased downtime
-Blind troubleshooting

 Hands-on Lab

As part of the lab, I:

-Created a simple Node.js application
-Implemented logging using a logging library
-Generated logs with different levels (INFO, WARN, ERROR)
-Stored logs in a file and displayed them in the console


- Key Takeaways
-Logging is critical for modern applications
-Helps in debugging and monitoring
-Different log types and levels improve clarity and control