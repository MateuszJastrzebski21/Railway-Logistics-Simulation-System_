# Railway Logistics Simulation System

> Java simulation of a railway network with real-time multithreaded train movement, dynamic route planning, and full logistics management.  
> Developed in **Semester 2** (2023) as part of the Object-Oriented Programming & GUI course at PJATK.

---

## Overview

A console-based application simulating a real railway logistics infrastructure. The system manages locomotives, railroad cars, railway stations, and connections — with trains moving autonomously across the network in real time using Java threads.

---

## Features

### Network
- Generates **100+ railway stations** with randomized connections
- Bidirectional weighted graph of station connections
- **Dijkstra's algorithm** for shortest route calculation between any two stations

### Trainsets
- **25+ trainsets** generated with 5–10 randomly assigned railroad cars each
- Each trainset moves continuously: Home → Source → Destination → Home (cycle)
- Stops **2 seconds** at each intermediate station; waits **30 seconds** at destination before return
- Speed updates randomly by ±3% every second (simulating real train dynamics)

### Railroad Cars (12 types via inheritance)
- Passenger car, post office car, baggage & mail car, restaurant car *(electrical grid)*
- Basic freight car, heavy freight car
- Refrigerated car *(electrical grid)*
- Liquid materials car, gaseous materials car
- Explosives car, toxic materials car, liquid toxic materials car
- Weight and electrical grid constraints validated on attachment

### Concurrency
- Each trainset runs in its **own thread** (`TrainsetMovement implements Runnable`)
- **Collision prevention**: max one trainset between any two stations at a time (synchronized queue)
- `AppState.txt` updated every 5 seconds with full trainset list (sorted by route length desc, cars sorted by weight asc)
- All threads properly synchronized — no Timer class used

### Safety
- `RailroadHazard` exception thrown when speed exceeds 200 km/h — trainset automatically slowed to 150 km/h
- Full exception handling throughout — no application crashes

### Menu (interactive CLI)
1. Create locomotive
2. Create railroad car
3. Create railway station
4. Create connection between stations
5. Perform special action on railroad car
6. Remove object (locomotive, car, station, connection)
7. Display trainset report by ID (progress %, car summary)
8. Display all trainsets
9. Display all railway stations
10. Exit

---

## Project Structure
```
src/
├── Presentation.java                    # Entry point with usage examples
├── RailwayApp.java                      # Main application logic
├── exception/
│   └── RailroadHazard.java              # Custom exception for overspeed
├── generators/
│   ├── StationsAndConnectionsGenerator.java
│   ├── TrainsetGenerator.java
│   └── TrainsetAndCarList.java
├── menu/
│   ├── MenuHandler.java
│   ├── LocomotiveCreator.java
│   ├── RailroadCarCreator.java
│   ├── SpecialActionHandler.java
│   └── ObjectRemover.java
├── railwaystation/
│   ├── RailwayStation.java
│   ├── RailwayStationConnection.java
│   └── RailwayStationNetwork.java       # Dijkstra's algorithm
└── trainset/
    ├── Trainset.java
    ├── TrainsetMovement.java             # Runnable thread per trainset
    ├── locomotive/
    │   └── Locomotive.java
    └── railroadcar/
        ├── RailroadCar.java              # Abstract base class
        ├── ElectricalGrid.java           # Interface
        ├── passenger/
        ├── freight/
        ├── postoffice/
        ├── restaurant/
        └── baggageandmail/
```

---

## Tech Stack

- **Java** (OOP, abstract classes, interfaces, generics, lambda expressions)
- **Multithreading** (`Thread`, `synchronized`, `Runnable`)
- **Graph algorithms** (Dijkstra's shortest path)
- **Collections** (`HashMap`, `ArrayList`, `List`, `Map`)
- **File I/O** (persistent state to `AppState.txt`)
- **Custom exceptions**

---

## Requirements

See [`requirements.pdf`](requirements.pdf) for the full project specification (PJATK GUI course, Semester 2).

---

*Developed by Mateusz Jastrzębski · PJATK · Semester 2, 2023*
