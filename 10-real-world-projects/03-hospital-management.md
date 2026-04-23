# 03. Hospital Management

## 1) Project Overview
This database tracks patients, doctors, appointments, prescriptions, and billing. It is useful because hospitals need accurate scheduling and reliable records.

## 2) Requirements and Entities
- Patients
- Doctors
- Appointments
- Prescriptions
- Bills

```mermaid
erDiagram
  PATIENTS ||--o{ APPOINTMENTS : books
  DOCTORS ||--o{ APPOINTMENTS : attends
  APPOINTMENTS ||--o{ PRESCRIPTIONS : creates
  APPOINTMENTS ||--o| BILLS : generates
```

## 3) CREATE TABLE Statements
```sql
CREATE TABLE patients (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    gender VARCHAR(10) NOT NULL,
    birth_date DATE NOT NULL,
    phone VARCHAR(20) NOT NULL
);

CREATE TABLE doctors (
    id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    specialty VARCHAR(50) NOT NULL
);

CREATE TABLE appointments (
    id INT PRIMARY KEY,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    appointment_date DATE NOT NULL,
    appointment_status VARCHAR(20) NOT NULL,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);

CREATE TABLE prescriptions (
    id INT PRIMARY KEY,
    appointment_id INT NOT NULL,
    medicine_name VARCHAR(100) NOT NULL,
    dosage VARCHAR(50) NOT NULL,
    FOREIGN KEY (appointment_id) REFERENCES appointments(id)
);

CREATE TABLE bills (
    id INT PRIMARY KEY,
    appointment_id INT NOT NULL UNIQUE,
    total_amount DECIMAL(10, 2) NOT NULL,
    paid TINYINT(1) NOT NULL DEFAULT 0,
    FOREIGN KEY (appointment_id) REFERENCES appointments(id)
);
```

## 4) Sample Data
```sql
INSERT INTO patients VALUES
(1, 'Asha Patel', 'Female', '1995-04-10', '111-111'),
(2, 'Ben Lee', 'Male', '1988-09-20', '222-222');

INSERT INTO doctors VALUES
(1, 'Dr. Smith', 'Cardiology'),
(2, 'Dr. Khan', 'General Medicine');

INSERT INTO appointments VALUES
(1, 1, 2, '2026-02-10', 'COMPLETED'),
(2, 2, 1, '2026-02-11', 'SCHEDULED');

INSERT INTO prescriptions VALUES
(1, 1, 'Paracetamol', '500mg twice a day');

INSERT INTO bills VALUES
(1, 1, 120.00, 1),
(2, 2, 200.00, 0);
```

## 5) Useful Queries
```sql
SELECT a.id, p.full_name AS patient, d.full_name AS doctor, a.appointment_status
FROM appointments a
JOIN patients p ON a.patient_id = p.id
JOIN doctors d ON a.doctor_id = d.id;

SELECT d.specialty, COUNT(*) AS total_appointments
FROM appointments a
JOIN doctors d ON a.doctor_id = d.id
GROUP BY d.specialty;

SELECT p.full_name, COUNT(*) AS visit_count
FROM appointments a
JOIN patients p ON a.patient_id = p.id
GROUP BY p.full_name;

SELECT b.id, b.total_amount
FROM bills b
WHERE b.paid = 0;

SELECT a.id, pr.medicine_name
FROM appointments a
LEFT JOIN prescriptions pr ON a.id = pr.appointment_id;
```

## 6) Common Reports
- Daily appointments
- Doctor workload
- Unpaid bills
- Patient visit history
- Prescription summary

## 📝 Quick Revision
- Patients book appointments with doctors.
- Prescriptions belong to appointments.
- Bills also link to appointments.
- This design uses one-to-many relationships.
- Joins are essential for hospital reports.

## 🎯 Interview Questions
1. Why do appointments need patient and doctor keys? - To connect the visit to both people.
2. What table stores medicine details? - Prescriptions.
3. How do we find unpaid bills? - Check `paid = 0`.
4. Why use a unique bill per appointment? - One appointment should have one bill record.
