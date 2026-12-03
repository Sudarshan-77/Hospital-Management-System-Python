# HOSPITAL_MANAGEMENT_SYSTEM

## 📌 Project Overview

A desktop **Hospital Management System** built with Python and **tkinter**. It manages patients, doctors, and appointments through a simple tabbed window, and stores all data in plain **CSV files**. There is nothing to install beyond Python itself.

**Author:** Sudarshan

## 📁 Project Structure

```text
Hospital Management System/
│
├── Hospital Management System/
│   ├── main.py
│   ├── patients.csv
│   ├── doctors.csv
│   └── appointments.csv
│
└── README.md
```

`main.py` and the three CSV files are inside the inner `Hospital Management System` folder. The CSV files must stay in the same folder as `main.py`. If a file is missing, the program starts with an empty list and creates it on the first save.

## 🛠️ Technologies Used

- Python 3
- `tkinter` / `ttk` (GUI, built into Python)
- `csv`, `os`, `shutil`, `datetime`, `unicodedata` (standard library)

## ✨ Features

- **Patients tab:** add a patient (name, age, phone, disease), view all patients, delete a selected patient.
- **Doctors tab:** add a doctor (name, age, phone, specialization), view all doctors, delete a selected doctor.
- **Appointments tab:** pick a patient and doctor from dropdowns, enter a date, book, view (sorted by date), and cancel appointments.
- **Search tab:** search patients and doctors by name (partial, not case-sensitive).
- **Auto-generated IDs:** patients `P0001`, doctors `D0001`, appointments `Apt0001`.
- **Cascade delete:** deleting a patient or doctor also removes their appointments, after a confirmation message.

## ✅ Validation Rules

| Field | Rule |
|---|---|
| Name | 2 - 50 characters, letters (including Nepali/Devanagari), spaces, `-`, `'`, `.`; no double spaces |
| Age | Whole number, 0 - 130 (doctors must be 21 or older) |
| Phone | Exactly 10 digits, starts with `98` or `97`, not one repeated digit, unique per patient and per doctor |
| Disease / Specialization | 2 - 50 characters; letters, numbers, spaces and `- , . / ( )` |
| Appointment date | `YYYY-MM-DD`, today or later |
| Appointment clash | A doctor cannot have two appointments on the same day, and neither can a patient |

## 🗄️ Data Files

| File | Columns |
|---|---|
| `patients.csv` | `id, name, age, phone, disease` |
| `doctors.csv` | `id, name, age, phone, specialization` |
| `appointments.csv` | `id, patient_id, doctor_id, date` |

Files use `utf-8-sig` encoding, so Excel shows Nepali text correctly.

## 🛡️ Data Safety

- **Safe saving:** data is written to a temporary file first, then swapped in, so a crash cannot leave a half-written CSV.
- **Undo on failure:** if saving fails (for example the CSV is open in Excel), the change is rolled back and an error is shown.
- **Bad rows don't crash the app:** invalid rows are skipped and listed in a warning when the program starts.
- **Automatic backup:** if any row is invalid, a timestamped `.bak` copy of that file is saved before anything can be overwritten.
- **Orphan check:** a warning is shown if an appointment points to a patient or doctor that no longer exists.

## ▶️ How to Run

**1. Check that Python 3 is installed**
```bash
python --version
```

**2. Open the inner `Hospital Management System` folder** (it contains `main.py`, `patients.csv`, `doctors.csv`, and `appointments.csv`).

**3. Run the program**
```bash
python main.py
```

No `pip install` is needed. On some Linux systems, install tkinter first: `sudo apt install python3-tk`.

## ⚠️ Notes

- Close the CSV files in Excel before adding or deleting records, otherwise saving will fail.
- Booking rejects past dates, but old appointments already in the CSV still load.
- IDs are limited to 4 digits (up to 9999 records per table).
- Do not edit the CSV headers, as the program checks that all columns are present.

## 🚀 Future Improvements

- Add appointment time slots, not just dates.
- Add edit/update for patients and doctors.
- Replace CSV storage with SQLite or SQL Server.
- Add a table view (`ttk.Treeview`) with sortable columns.
- Add billing and medical history records.
