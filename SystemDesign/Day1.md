SYSTEM DESIGN Notes
Date: 17 June 2026
Topic: Introduction to System Design

--------------------------------------------------
SYSTEM DESIGN
--------------------------------------------------

What is System Design?

System Design is the process of designing the overall structure, architecture, components, and data flow of a software application.

It helps in building applications that are:
- Scalable
- Reliable
- Efficient
- Maintainable

Why is System Design Useful?

- Helps design applications for large numbers of users.
- Improves performance and reliability.
- Makes applications easier to maintain.
- Supports future growth and scalability.
- Ensures efficient resource utilization.

--------------------------------------------------
COMPUTER ARCHITECTURE
--------------------------------------------------

Computer architecture refers to the hardware components that help run software applications.

RAM (Random Access Memory)

- Temporary memory used while applications are running.
- Very fast compared to storage devices.
- Data is lost when power is turned off.
- Used for executing programs and processing data.

SSD (Solid State Drive)

- Permanent storage device.
- Stores data even after power is turned off.
- Faster than HDD.
- Uses flash memory technology.

HDD (Hard Disk Drive)

- Traditional storage device.
- Stores data permanently.
- Slower than SSD.
- Uses magnetic spinning disks for storage.

--------------------------------------------------
APPLICATION ARCHITECTURE
--------------------------------------------------

Definition

Application Architecture is the structural blueprint of a software system. It defines how components such as user interfaces, databases, and third-party services are organized and interact with one another.

Main Components

- Frontend (User Interface)
- Backend Server
- Database
- Third-Party Services

Application Flow

User → Frontend → Backend → Database

Responsibilities

Frontend
- Displays information to users.
- Collects user input.

Backend
- Processes requests.
- Implements business logic.
- Communicates with the database.

Database
- Stores and retrieves application data.

--------------------------------------------------
SRS (SOFTWARE REQUIREMENT SPECIFICATION)
--------------------------------------------------

Definition

SRS is a document that describes the complete requirements, functionality, agenda, and structure of a software application before development begins.

Contents of SRS

- Functional Requirements
- Non-Functional Requirements
- Business Requirements
- User Requirements
- System Features

Importance

- Provides a clear understanding of project requirements.
- Acts as a reference throughout development.
- Reduces misunderstandings and development errors.

--------------------------------------------------
SOFTWARE PRACTICES – AGILE
--------------------------------------------------

Agile Methodology

Agile is a software development practice that focuses on iterative development, collaboration, continuous feedback, and frequent releases.

Benefits

- Faster development cycles.
- Better collaboration.
- Easier adaptation to changing requirements.
- Continuous improvement of the product.

--------------------------------------------------
DEVELOPMENT AND DEPLOYMENT FLOW
--------------------------------------------------

Developer → Build & Deploy → Server → Database
                                    ↑
                                  User

Process

1. Developer writes the application code.
2. The application is built and deployed to a server.
3. Users access the application through the server.
4. The server processes requests and interacts with the database.
5. Data is stored and retrieved from the database.

--------------------------------------------------
SCALING
--------------------------------------------------

As application traffic increases, server load also increases.

To handle increasing traffic, we scale resources.

Vertical Scaling

Increasing the resources of a single server.

Examples:
- More RAM
- More CPU
- More Storage

Advantages:
- Easy to implement.
- No major architecture changes.

Disadvantages:
- Hardware limitations.
- Can become expensive.

Horizontal Scaling

Adding multiple servers to distribute workload.

Advantages:
- Supports large-scale applications.
- Better fault tolerance.
- Improved availability.

Disadvantages:
- More complex architecture.

--------------------------------------------------
LOAD BALANCER
--------------------------------------------------

Definition

A Load Balancer is a component that distributes incoming traffic across multiple servers to ensure efficient utilization of resources.

Example

Suppose there are 10 servers.

If 10,000 users access the application simultaneously, the load balancer decides which server should handle each request.

This ensures:
- Balanced traffic distribution.
- Better performance.
- High availability.
- Reduced server overload.

Architecture

Users → Load Balancer → Multiple Servers → Database

Benefits

- Improved performance.
- High availability.
- Better resource utilization.
- Fault tolerance.

--------------------------------------------------
LOGS
--------------------------------------------------

Definition

A log is a text file that automatically records a chronological, timestamped history of events, actions, or transactions occurring within a system.

Example

A log works like a black box recorder in an aircraft. It records everything happening inside the application or server.

Sample Log

2026-06-17 10:00:15 INFO User Login Successful
2026-06-17 10:01:20 INFO Product Added to Cart
2026-06-17 10:02:05 ERROR Payment Failed

Uses of Logs

- Debugging issues.
- Monitoring system health.
- Security tracking.
- Auditing activities.
- Performance analysis.
- Identifying failures and errors.

--------------------------------------------------
QUICK REVISION
--------------------------------------------------

System Design
Designing the overall architecture of a software system.

Application Architecture
Blueprint showing how application components interact.

RAM
Fast temporary memory.

SSD
Fast permanent storage.

HDD
Traditional permanent storage.

SRS
Document containing software requirements and specifications.

Agile
Iterative software development methodology.

Scaling
Increasing resources to handle more traffic.

Vertical Scaling
Upgrading a single server.

Horizontal Scaling
Adding more servers.

Load Balancer
Distributes traffic among servers.

Logs
Timestamped records of system events
