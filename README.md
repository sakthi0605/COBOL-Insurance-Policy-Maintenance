# COBOL-Insurance-Policy-Maintenance
A COBOL-based Insurance Policy Maintenance project using VSAM, JCL, and dynamic subprogram calls. Supports premium payment processing, policy status changes, client contact updates, validation, reject handling, and client notifications.
# COBOL Insurance Policy Maintenance

## Project Overview

This project is a mainframe-based Insurance Policy Maintenance application developed using COBOL. It processes insurance policy maintenance transactions, updates VSAM files, validates business rules, and generates success, rejection, and client notification reports.

The application uses a main program and a dynamically called subprogram to handle client notifications.

## Technologies Used

- COBOL
- VSAM (Indexed Files)
- JCL
- Dynamic Subprogram CALL
- Sequential Files
- File Status Handling

## Main Program – MINIUPD

The main program processes three types of maintenance transactions:

1. **Premium Payment (PP)**
   - Validates policy status and premium amount.
   - Validates payment date.
   - Calculates the next premium due date based on premium frequency.
   - Updates the policy master VSAM file.

2. **Policy Status Change (ST)**
   - Validates the new policy status.
   - Checks business rules for valid status transitions.
   - Updates policy and coverage records.

3. **Client Contact Update (CA)**
   - Validates client information and active status.
   - Updates address, city, state, PIN, phone number, and email.

## Subprogram – MININOTF

A separate dynamically called COBOL subprogram handles client notifications.

It generates notification messages for:
- Premium payment updates.
- Policy status changes.
- Client contact detail updates.

The notification records are written to a sequential output file.

## Input and Output Files

**Input:**
- UPDTRANS – Maintenance transaction input.

**VSAM Master Files:**
- POLIVSAM – Policy master.
- COVGVSAM – Coverage master.
- CLITVSAM – Client master.

**Output:**
- UPDOUT – Successfully processed transactions.
- REJOUT – Rejected transactions with reasons.
- NOTIFOUT – Client notification messages.

## Key Mainframe Concepts Practiced

- Indexed VSAM file processing.
- Dynamic access and keyed READ operations.
- REWRITE operations.
- COBOL paragraphs and EVALUATE statements.
- File status and error handling.
- Business rule validation.
- Dynamic subprogram communication using LINKAGE SECTION.
- JCL-based batch processing.

## Learning Outcome

This project provided practical experience in developing a COBOL batch application, implementing insurance business rules, maintaining VSAM master files, and integrating a dynamically called notification subprogram.
