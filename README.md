# SQL_Hospital_Management

-- PROJECT: HOSPITAL MANAGEMENT SYSTEM
-- DATABASE: MySQL

CREATE DATABASE HospitalManagement;
USE HospitalManagement;

-- 1. Create Patients Table
CREATE TABLE Patients (
    patient_id INT PRIMARY KEY,
    patient_name VARCHAR(100),
    age INT,
    gender VARCHAR(10),
    city VARCHAR(50)
);

-- 2. Create Doctors Table
CREATE TABLE Doctors (
    doctor_id INT PRIMARY KEY,
    doctor_name VARCHAR(100),
    specialization VARCHAR(100)
);

-- 3. Create Appointments Table
CREATE TABLE Appointments (
    appointment_id INT PRIMARY KEY,
    patient_id INT,
    doctor_id INT,
    appointment_date DATE,
    status VARCHAR(30),
    FOREIGN KEY (patient_id) REFERENCES Patients(patient_id),
    FOREIGN KEY (doctor_id) REFERENCES Doctors(doctor_id)
);

-- 4. Insert Patient Records
INSERT INTO Patients VALUES
(1, 'Arun', 25, 'Male', 'Karur'),
(2, 'Priya', 30, 'Female', 'Chennai'),
(3, 'Karthik', 40, 'Male', 'Trichy'),
(4, 'Divya', 28, 'Female', 'Coimbatore'),
(5, 'Rahul', 35, 'Male', 'Bangalore');

-- 5. Insert Doctor Records
INSERT INTO Doctors VALUES
(101, 'Dr. Kumar', 'Cardiology'),
(102, 'Dr. Priya', 'Neurology'),
(103, 'Dr. Raj', 'Orthopedics'),
(104, 'Dr. Meena', 'General Medicine');

-- 6. Insert Appointment Records
INSERT INTO Appointments VALUES
(1001, 1, 101, '2026-12-01', 'Completed'),
(1002, 2, 102, '2026-12-02', 'Pending'),
(1003, 3, 103, '2026-12-03', 'Completed'),
(1004, 4, 104, '2026-12-04', 'Cancelled'),
(1005, 5, 101, '2026-12-05', 'Completed');

-- 7. Display All Patients
SELECT * FROM Patients;

-- 8. Find Patients Above 30 Years
SELECT * FROM Patients
WHERE age > 30;

-- 9. Sort Patients by Age
SELECT * FROM Patients
ORDER BY age DESC;

-- 10. Count Total Patients
SELECT COUNT(*) AS Total_Patients
FROM Patients;

-- 11. Count Patients by City
SELECT city, COUNT(*) AS Patient_Count
FROM Patients
GROUP BY city;

-- 12. Find Doctors and Their Appointments
SELECT
    d.doctor_name,
    d.specialization,
    COUNT(a.appointment_id) AS Total_Appointments
FROM Doctors d
INNER JOIN Appointments a
ON d.doctor_id = a.doctor_id
GROUP BY d.doctor_id, d.doctor_name,
         d.specialization;

-- 13. Display Patient Appointment Details
SELECT
    p.patient_name,
    d.doctor_name,
    d.specialization,
    a.appointment_date,
    a.status
FROM Appointments a
INNER JOIN Patients p
ON a.patient_id = p.patient_id
INNER JOIN Doctors d
ON a.doctor_id = d.doctor_id;

-- 14. Count Appointments by Status
SELECT status, COUNT(*) AS Total
FROM Appointments
GROUP BY status;

-- 15. Find Doctors Having More Than One Appointment
SELECT doctor_id, COUNT(*) AS Total
FROM Appointments
GROUP BY doctor_id
HAVING COUNT(*) > 1;

-- 16. Find Patients With Completed Appointments
SELECT patient_name
FROM Patients
WHERE patient_id IN (
    SELECT patient_id
    FROM Appointments
    WHERE status = 'Completed'
);

-- 17. Update Appointment Status
UPDATE Appointments
SET status = 'Completed'
WHERE appointment_id = 1002;

-- 18. Find Patients Whose Names Start With A
SELECT * FROM Patients
WHERE patient_name LIKE 'A%';

-- 19. Find Average Patient Age
SELECT AVG(age) AS Average_Age
FROM Patients;
