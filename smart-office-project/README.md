# Smart Office Facility (Java Console App)

This is the Exercise 2 solution (Smart Office Facility) implemented in Java with design patterns.

## How to run

```bash
mvn clean package
java -cp target/smart-office-1.0-SNAPSHOT.jar com.example.smartoffice.app.MainSmartOffice
```

## Patterns used
- Singleton: OfficeConfiguration
- Observer: RoomObserver (LightController, ACController)
- Command: BookingCommand, CancelBookingCommand, AddOccupantCommand
