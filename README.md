# Automated Invoice Processing (`Invoice_Dispatcher` & `Invoice_Performer`)

## Overview

This project automates end-to-end invoice intake, field extraction, business-rule validation, and ledger tracking using **UiPath Studio** and **UiPath REFramework**. It splits work into two projects—`Invoice_Dispatcher` (fetches invoice PDFs, extracts data, and pushes items to a queue) and `Invoice_Performer` (validates each item and writes results to Excel).

## How It Works

* **Dispatcher (`Invoice_Dispatcher`):** Reads invoice files from the input source/folder, extracts invoice fields (`InvoiceNumber`, `VendorName`, `Address`, `TotalAmount`), and adds each record as a transaction item to the Orchestrator queue.
* **Performer (`Invoice_Performer` - REFramework):** Pulls transactions from the queue one at a time, checks validation rules (`VendorName` not blank, `TotalAmount` numeric, and `TotalAmount` not exceeding the `Config` limit), writes valid rows to `Approved_Invoices` in `Data\Output\Master_Invoices_Ledger.xlsx`, and writes rejected rows to `Failed` with `"Not approved"` status while throwing a `BusinessRuleException`.

---

## How to Run Locally in UiPath Studio

1. **Clone the repository and open both projects:** 2 mins.
1. Clone your GitHub repository onto your local machine and open the `Invoice_Dispatcher` folder (`project.json`) in **UiPath Studio**.
2. Open a second Studio window (or switch projects) for `Invoice_Performer` (`project.json`) so both project dependencies resolve cleanly.
*Verification:* Both projects open in UiPath Studio without missing-dependency errors in the **Project** / **Dependencies** panel.


2. **Verify Config, queue name, and local ledger file:** 2 mins.
1. In `Invoice_Performer`, open `Data\Config.xlsx` (or `Config.json`) and confirm the queue name and approval threshold (`MaxAutoApproveAmount`) match your setup.
2. Make sure `Data\Output\Master_Invoices_Ledger.xlsx` is closed in Excel before running so file locks do not block writes.
*Verification:* Config values are saved and `Master_Invoices_Ledger.xlsx` is not open in Excel.


3. **Run Invoice_Dispatcher first to populate the queue:** 3 mins.
1. In `Invoice_Dispatcher`, open `Main.xaml` and click **Run** (or **Debug**).
2. Confirm test invoice PDFs are available and extracted fields are pushed into the queue.
*Verification:* The Dispatcher run finishes without errors and new items appear in your queue.


4. **Run Invoice_Performer to validate and update Excel:** 3 mins.
1. Switch to `Invoice_Performer`, open `Main.xaml`, and click **Run**.
2. Open `Data\Output\Master_Invoices_Ledger.xlsx` after execution to check the results.
*Verification:* Valid invoices appear in `Approved_Invoices`, invalid or over-limit invoices appear in `Failed` with `"Not approved"`, and the run completes cleanly.
