# System Calls in Operating Systems

## Introduction

A **System Call** is a request made by a user program to the Operating System for accessing system resources or hardware services.

Applications cannot directly communicate with hardware. Instead, they use system calls to request services from the Operating System.

### Real-Life Analogy

Think of a bank.

* Customers cannot enter the vault directly.
* They request money through a bank employee.
* The employee accesses the vault and provides the service.

Similarly:

* User Program = Customer
* Operating System = Bank Employee
* Hardware Resources = Vault
* System Call = Request

---

## Why Do We Need System Calls?

System calls provide a secure way for applications to access system resources.

Without system calls:

* Programs could directly access hardware.
* Security risks would increase.
* The system could become unstable.

Therefore, the Operating System acts as an intermediary between applications and hardware.

---

## How System Calls Work

1. User interacts with an application.
2. Application makes a system call.
3. Operating System receives the request.
4. OS performs the required operation.
5. Result is returned to the application.

### Flow

User → Application → System Call → Operating System → Hardware

---

# Types of System Calls

## 1. Process Control System Calls

Used to create, execute, and terminate processes.

### Common Functions

### fork()

**Purpose:** Creates a new child process.

**Example:**
When a program starts another process, it uses `fork()`.

**Definition:**

> fork() is used to create a child process from an existing parent process.

---

### exec()

**Purpose:** Loads and executes a new program.

**Example:**
After creating a child process, the child can use `exec()` to run another program.

**Definition:**

> exec() is used to replace the current process with a new program.

---

### wait()

**Purpose:** Makes the parent process wait for the child process to finish.

**Definition:**

> wait() is used by a parent process to wait until its child process completes execution.

---

### exit()

**Purpose:** Terminates a process.

**Example:**
When an application is closed, `exit()` is called.

**Definition:**

> exit() is used to stop a process and release its resources.

---

### Easy Story to Remember

1. `fork()` → Parent creates a child.
2. `exec()` → Child starts a new program.
3. `wait()` → Parent waits.
4. `exit()` → Child finishes and exits.

---

## 2. File Management System Calls

Used to perform operations on files.

### Common Functions

### open()

Opens a file.

### read()

Reads data from a file.

### write()

Writes data to a file.

### close()

Closes a file after use.

### Example

When saving a document:

1. open()
2. write()
3. close()

---

## 3. Device Management System Calls

Used to communicate with hardware devices.

### Examples

* Keyboard
* Mouse
* Printer
* Scanner

### Usage

Applications use system calls to send requests to hardware devices.

---

## 4. Information Maintenance System Calls

Used to obtain system-related information.

### Examples

* Current date
* Current time
* Process information
* System status

---

## 5. Communication System Calls

Used for communication between processes.

### Examples

* Messaging applications
* Client-server communication
* Network communication

---

# Advantages of System Calls

* Provides security
* Prevents direct hardware access
* Efficient resource management
* Supports process communication
* Makes programming easier

---

# Real-Life Example

When saving a file in Microsoft Word:

1. User clicks Save.
2. Application calls `open()`.
3. Application uses `write()` to save data.
4. Application calls `close()`.
5. Operating System stores the file on disk.

---

# Conclusion

System Calls act as a bridge between user applications and the Operating System.

They allow applications to safely access hardware and system resources.

Everyday operations such as opening files, saving documents, running applications, printing, and accessing networks use system calls behind the scenes.

---

# Viva Questions

### 1. What is a System Call?

A system call is a request made by a user program to the Operating System for accessing system resources.

### 2. Why are System Calls needed?

They provide secure access to hardware and system resources.

### 3. Name four Process Control System Calls.

* fork()
* exec()
* wait()
* exit()

### 4. What is fork()?

It creates a child process.

### 5. What is exec()?

It executes a new program within a process.

### 6. What is wait()?

It makes the parent process wait for the child process to complete.

### 7. What is exit()?

It terminates a process.

### 8. Give examples of File Management System Calls.

* open()
* read()
* write()
* close()

### 9. What are the main types of System Calls?

* Process Control
* File Management
* Device Management
* Information Maintenance
* Communication

### 10. What is the role of System Calls?

They provide an interface between user programs and the Operating System.
