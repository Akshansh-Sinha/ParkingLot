# ParkingLot LLD Implementation

A Low-Level Design (LLD) implementation of a Parking Lot system in Java. This project demonstrates clean code practices, object-oriented principles, and the application of common design patterns to solve a real-world problem.

## 🚀 Features

- **Multi-Vehicle Support**: Handles different types of vehicles:
  - 🏍️ **Bike** (Small slots)
  - 🚗 **Car** (Medium slots)
  - 🚌 **Bus** (Large slots)
- **Flexible Slot Allocation**: Uses a strategy pattern to find the best available slot (e.g., `NearestSlotStrategy`).
- **Automated Billing**: Calculates parking fees based on:
  - Slot type (Small: 10/hr, Medium: 20/hr, Large: 30/hr)
  - Duration of stay (rounded up to the nearest hour)
- **Ticket Management**: Generates unique IDs for each parking session using UUIDs.
- **Availability Tracking**: Real-time status updates for available slots per category.

## 🏗️ Architecture & Design Patterns

The project is structured into several core packages to ensure modularity and extensibility:

- **Singleton Pattern**: The `ParkingLot` class uses the Singleton pattern to ensure only one instance of the parking lot exists.
- **Strategy Pattern**: The `SlotAllocationStrategy` interface allows for different algorithms to be plugged in for finding available slots.
- **Factory Pattern**: The `SlotFactory` is used for consistent and clean object creation of different `ParkingSlot` types.

## 📊 UML Class Diagram

```mermaid
classDiagram
    class ParkingLot {
        -SlotManager slotManager
        -BillingService billingService
        -TicketService ticketService
        -ParkingLot instance$
        +getInstance(SlotManager, BillingService, TicketService) ParkingLot
        +park(Vehicle, long, SlotType, int) ParkingTicket
        +exit(ParkingTicket, long) double
        +status() Map~SlotType, Long~
    }

    class SlotManager {
        -List~ParkingSlot~ slots
        -SlotAllocationStrategy strategy
        +findSlot(Vehicle, int, SlotType) ParkingSlot
        +getAvailability() Map~SlotType, Long~
    }

    class BillingService {
        -Map~SlotType, Integer~ rates
        +calculateBill(ParkingTicket, long) double
    }

    class TicketService {
        +createTicket(Vehicle, ParkingSlot, long, int) ParkingTicket
    }

    class ParkingSlot {
        <<abstract>>
        -int id
        -SlotType type
        -boolean isAvailable
        +park()
        +free()
        +getType() SlotType
        +isAvailable() boolean
    }

    class SmallSlot {
    }
    class MediumSlot {
    }
    class LargeSlot {
    }

    class Vehicle {
        <<abstract>>
        -String licensePlate
        -VehicleType type
        +getLicensePlate() String
        +getType() VehicleType
    }

    class Bike {
    }
    class Car {
    }
    class Bus {
    }

    class ParkingTicket {
        +String ticketId
        +Vehicle vehicle
        +ParkingSlot slot
        +long entryTime
        +int gateId
    }

    class SlotAllocationStrategy {
        <<interface>>
        +allocateSlot(Vehicle, int, List~ParkingSlot~, SlotType) ParkingSlot
    }

    class NearestSlotStrategy {
        +allocateSlot(Vehicle, int, List~ParkingSlot~, SlotType) ParkingSlot
    }

    class SlotFactory {
        +createSlot(SlotType, int) ParkingSlot
    }

    class SlotType {
        <<enumeration>>
        SMALL
        MEDIUM
        LARGE
    }

    ParkingLot o-- SlotManager
    ParkingLot o-- BillingService
    ParkingLot o-- TicketService
    SlotManager o-- SlotAllocationStrategy
    SlotManager o-- ParkingSlot : contains
    ParkingSlot <|-- SmallSlot
    ParkingSlot <|-- MediumSlot
    ParkingSlot <|-- LargeSlot
    Vehicle <|-- Bike
    Vehicle <|-- Car
    Vehicle <|-- Bus
    SlotAllocationStrategy <|.. NearestSlotStrategy
    ParkingTicket --> Vehicle
    ParkingTicket --> ParkingSlot
    ParkingSlot --> SlotType
    ParkingLot ..> ParkingTicket : creates via TicketService
    SlotFactory ..> ParkingSlot : creates
```

### Project Structure

```text
ParkingLot/
├── Main.java          # Entry point and demo
├── enums/             # SlotType, VehicleType, etc.
├── factory/           # Object creation logic
├── model/             # Entities (Vehicle, ParkingSlot, Ticket)
├── service/           # Business logic (Billing, SlotManager, TicketService)
└── strategy/          # Allocation algorithms
```

## 🛠️ Getting Started

### Prerequisites

- Java Development Kit (JDK) 8 or higher.
- A Java IDE (IntelliJ IDEA, Eclipse) or command-line tools.

### Running the Demo

1. Navigate to the project root directory:
   ```bash
   cd ParkingLot
   ```
2. Compile the project:
   ```bash
   javac Main.java enums/*.java factory/*.java model/**/*.java service/*.java strategy/*.java
   ```
3. Run the application:
   ```bash
   java Main
   ```

## 📝 Example Usage

```java
// Initialize services
SlotManager manager = new SlotManager(slots, new NearestSlotStrategy());
BillingService billing = new BillingService();
TicketService ticketService = new TicketService();

// Get ParkingLot instance (Singleton)
ParkingLot lot = ParkingLot.getInstance(manager, billing, ticketService);

// Park a vehicle
Vehicle bike = new Bike("KA01-1234");
var ticket = lot.park(bike, System.currentTimeMillis(), null, 1);

// Generate Bill on exit
double bill = lot.exit(ticket, System.currentTimeMillis() + 7200000);
System.out.println("Bill: " + bill);
```

## 📄 License

This project is for educational purposes as part of Low-Level Design learning.
