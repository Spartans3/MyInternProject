# Hospital Automation – Intern Project

A Java Swing desktop application for managing patients, medicines and patient prescriptions, with printable reports. It was built as an internship project.

## Features

- **Login screen:** users are checked against the `user` table in the database.
- **Patient management:** add, list and delete patients (name, surname, national ID number, phone number, birthday).
- **Medicine management:** add, list and delete medicines (name, barcode, expiry date, producer).
- **Prescriptions:** right-click a patient in the patient table to add a medicine for them (quantity, daily dosage, treatment days, start date) or to list the medicines they are taking.
- **Reports:** right-click a patient to generate a printable prescription with JasperReports.
- **Idle reminder:** the patient page plays a sound alert after 2 minutes without mouse activity.

## Tech stack

- Java with Swing for the UI (including JDatePicker)
- Hibernate 5 (ORM)
- MySQL
- JasperReports 6

All dependency JARs are included in the `lib/` folder.

## Project structure

```
src/main/java/
├── client/          Swing windows (LoginPage, MainPage, PatientPage, MedicinePage, dialogs)
│   └── components/  Custom table models, medicine combo box, sound alarm
├── businessClass/   Managers that create, read and delete records through Hibernate
├── object/          Entity DTOs (User, Patient, Medicine, MedicineOfPatient)
└── dbConnection/    Hibernate session factory and plain JDBC connection (used for reports)
src/main/resources/
├── hibernate.cfg.xml        Database connection settings
├── *.hbm.xml                Hibernate mappings
├── jasperReports/report.jrxml  Prescription report template
├── images/, sounds/         UI images and the alarm sound
```

## Setup

1. **Database:** install MySQL and create a database called `intern_project` with the tables `user`, `patient`, `medicine` and `medicineofpatient`, following the Hibernate mappings in `src/main/resources/*.hbm.xml`. Add at least one row to `user` so you can log in.
2. **Credentials:** set your MySQL username and password in both
   - `src/main/resources/hibernate.cfg.xml`
   - `src/main/java/dbConnection/MySQLConnUtils.java`
3. **Import:** import the folder into Eclipse as an existing project (`.project` and `.classpath` are included) and add the JARs in `lib/` to the build path if Eclipse doesn't pick them up.
4. **Run:** run `client.LoginPage` as a Java application.

> **Note:** the path to the alarm sound file is hard-coded as a Windows path in `client/components/SoundAlarm.java`. Change it to match your machine, or load `sounds/Work.wav` from the classpath.

## License

[GNU General Public License v3.0](LICENSE)
