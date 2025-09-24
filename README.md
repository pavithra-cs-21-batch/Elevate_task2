# Elevate_task2

1.Use INSERT INTO for adding rows

INSERT INTO ParkingLot (ParkingLotID, Name, Location, TotalSlots, AvailableSlots)
VALUES (1, 'Central Park Lot', 'Downtown', 50, 50);

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/8f0b6f5e-3df7-4a9a-8433-c8b7ba87aca8" />

INSERT INTO ParkingSlot (SlotID, ParkingLotID, SlotNumber, SlotType, Status)
VALUES (1, 1, 'A1', 'Regular', 'Available');

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/20a2ee04-c14c-400c-9370-9f2341c4393e" />

INSERT INTO Vehicle (VehicleID, OwnerName, VehicleNumber, VehicleType, ContactNumber)
VALUES (1, 'John Doe', 'TN01AB1234', 'Car', '9876543210');

INSERT INTO Booking (BookingID, VehicleID, SlotID, StartTime, EndTime, Status, PaymentStatus)
VALUES (1, 1, 1, '2025-09-24 10:00:00', '2025-09-24 12:00:00', 'Active', 'Pending');

INSERT INTO Payment (PaymentID, BookingID, Amount, PaymentMode, PaymentDate)
VALUES (1, 1, 100.00, 'Cash', '2025-09-24 10:00:00');

2.Handle missing values using NULL or default

INSERT INTO ParkingLot (ParkingLotID, Name, Location, TotalSlots)
VALUES (2, 'East Side Lot', 'East District', 30); 

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/866528f1-e826-42c7-ab92-cc5d4bfba8fe" />

ALTER TABLE ParkingLot
MODIFY COLUMN AvailableSlots INT DEFAULT 0;

INSERT INTO ParkingLot (ParkingLotID, Name, Location, TotalSlots)
VALUES (3, 'West Lot', 'West District', 40);

3.Use UPDATE and DELETE with WHERE conditions

UPDATE

UPDATE ParkingSlot
SET Status = 'Occupied'
WHERE SlotID = 1;

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/ef656d69-1e7a-4964-9d66-4102024d9a86" />

UPDATE Booking
SET PaymentStatus = 'Paid'
WHERE BookingID = 1;

DELETE

DELETE FROM Vehicle
WHERE VehicleID = 1;

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/fae59bb7-e3cf-4909-9289-1fe64ee869db" />

DELETE FROM Booking
WHERE BookingID = 1;
