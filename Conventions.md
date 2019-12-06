# Conventions

## Coding
- Use the default IntelliJ Formatting (Strg + Alt + L)
- Use the default Java naming conventions
- Package names should always be singular

## Package Structure
- The according Spring Elements go in packages named as follows:
  - adapter
  - controller
  - model
  - repository
  - service
  - util

## Branch-Naming
Each Userstory is assigned a tag, which consists of the service abbreviation, a hyphen and a 3-digit index (leading zeros included).
Feature Branches which concern a Userstory should be named with the Tag only.
Service abbreviations:
- UserService -> USER
- CarService -> CAR
- OrderManagementService -> ORDER
- AccountingService -> ACCT
- PaymentService -> PAY

