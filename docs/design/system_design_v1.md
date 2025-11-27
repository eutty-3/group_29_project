# System Design Document (SDD) – Version 1  
Group 29 – Local Football League Manager System  

## Architectural Options

### Option 1: Monolithic Architecture  
- Entire system (Flask app, DB, templates) runs as a single unit.  
- Simple deployment  
- Best for small projects  
- Fits the SRS requirement (one admin, local use)

### Option 2: Microservices Architecture  
- Split into services:  
  - Team service  
  - Player service  
  - Fixture service  
  - Results service  
  - Auth service  
- Allows scaling independently  
- More complex to build  
- Overkill for student MVP

## Recommendation (still under discussion)
Pending team decision + client feedback.
## Final chosen Architecture: Microservices
-independent scaling
-Clear separation of component
