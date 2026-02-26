# HOSTEL BOOKING SYSTEM

**A Full-Stack Web Application with DSA Implementation**

**Submitted in partial fulfillment of the requirements**  
**for the course of**  
**B.Tech / MCA / BE**  

**Submitted By:**  
Vivek  

**Guided By:**  
[Your Guide Name]  

**Department of Computer Science & Engineering**  
[Your College Name]  
[Month & Year] - February 2026

---

**PAGE 2**

## CERTIFICATE

This is to certify that the project entitled **“Hostel Booking System”** is a bonafide work carried out by **Vivek** under my guidance and supervision during the academic year 2025-26.

The project has been successfully completed and submitted in partial fulfillment of the requirement for the degree of B.Tech / MCA.

**Signature of Guide**  
[Name & Designation]  
Date: February 2026

**Signature of HOD**  
[Name & Designation]  

---

**PAGE 3**

## DECLARATION

I, **Vivek**, hereby declare that the project work entitled **“Hostel Booking System”** is an original work carried out by me under the guidance of [Guide Name].

This project has not been submitted earlier in any other university or institution for the award of any degree or diploma.

**Signature of Student**  
Vivek  
Date: 25 February 2026  
Place: Ludhiana, Punjab

---

**PAGE 4**

## ACKNOWLEDGEMENT

I would like to express my sincere gratitude to my project guide [Guide Name] for his valuable guidance and continuous support.

I am also thankful to the Department of Computer Science for providing the necessary resources.

Finally, I thank my family and friends for their constant encouragement.

**Vivek**

---

## TABLE OF CONTENTS

1. Abstract ................................................ 5  
2. Chapter 1: Introduction .............................. 6  
3. Chapter 2: System Analysis & Design .............. 7  
4. Chapter 3: DSA Implementation ..................... 8  
5. Chapter 4: Backend Development ................... 9  
6. Chapter 5: Frontend Development & UI/UX ...... 10  
7. Chapter 6: Testing, Results & Screenshots ...... 11  
8. Chapter 7: Conclusion & Future Scope ............ 12  
   References ............................................. 12  

---

**PAGE 5**

## ABSTRACT

The **Hostel Booking System** is a full-stack web application designed to automate the room booking process in college hostels. It provides students with a seamless, step-by-step booking experience while implementing core Data Structures and Algorithms (DSA) concepts.

**Key Features:**
- Hierarchical filtering (Boys/Girls → Hostel Number → Seater)
- Real-time room availability
- Waiting Queue (FIFO) for occupied rooms
- Booking History using Stack (LIFO)
- Manual Linear Search and Bubble Sort
- Modern, responsive UI with dark mode

**Technologies Used:** React.js, Node.js, Express, JSON File Database

The project successfully demonstrates how DSA can be applied in real-world software development. It is fully functional, responsive, and production-ready.

---

**PAGE 6**

## CHAPTER 1: INTRODUCTION

### 1.1 Problem Statement
Manual hostel room allocation is time-consuming, error-prone, and lacks transparency. Students often face difficulties in knowing room availability and waiting status.

### 1.2 Objective
To develop a web-based system that allows students to:
- Browse available rooms using step-wise selection
- Book rooms instantly or join waiting queue
- View booking history
- Enable admin to add new rooms

### 1.3 Scope
- Single hostel management (Boys + Girls)
- JSON-based persistent storage
- Focus on DSA implementation (Linear Search, Bubble Sort, Queue, Stack)

### 1.4 Project Features
- Step-by-step booking wizard
- DSA-driven backend
- Beautiful, mobile-friendly interface
- Toast notifications and loading states

---

**PAGE 7**

## CHAPTER 2: SYSTEM ANALYSIS & DESIGN

### 2.1 Requirements
**Functional:**
- User can filter rooms by type, number, seater
- Book room or join queue
- Cancel booking with auto-reallocation
- View history

**Non-Functional:**
- Responsive design
- Fast performance
- Clean UI/UX

### 2.2 System Architecture