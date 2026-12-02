# Python Payroll CLI

A terminal-based payroll application built with **Python** and **SQLite** for **Algorithms and Programming** coursework. It manages employee records, allowances, deductions, monthly payroll calculation, and payslip output.

## Key Features

- **Employee Management:** Create, filter, update, and delete employee records.
- **Allowances & Deductions:** Manage reusable allowance (`tunjangan`) and deduction (`potongan`) entries and assign them per employee.
- **Payroll & History:** Calculate monthly totals from active components, review payroll history, and process pending transfer statuses.
- **Payslip & Email Utilities:** Includes local PDF payslip generation and email dispatch modules under `gaji/`.
- **Automatic Database Setup:** Initializes SQLite tables and loads sample records (`seed.py`) on first run, with a built-in database reset option.

## Project Structure

```text
├── main.py          # Interactive CLI menu entry point
├── db.py            # SQLite connection and schema initialization
├── seed.py          # Initial sample data seeder
├── karyawan/        # Employee CRUD modules
├── tunjangan/       # Allowance CRUD and assignment
├── potongan/        # Deduction CRUD and assignment
└── gaji/            # Payroll creation, history, PDF payslip, and email utilities
```

## Quick Start

Ensure Python 3 is installed, then run from the repository root:

```bash
python main.py
```

<details>
<summary>Ringkasan Bahasa Indonesia</summary>

Aplikasi terminal (CLI) sederhana dengan Python dan SQLite untuk tugas mata kuliah Algoritma dan Pemrograman—mencakup CRUD karyawan, tunjangan, potongan, perhitungan & riwayat gaji, pembuatan slip PDF, serta inisialisasi database otomatis.

</details>
