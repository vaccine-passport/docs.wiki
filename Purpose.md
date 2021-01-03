# Why this org exists

## Impetus

The enabling event for this project was COVID-19 and tracking vaccines for schools, employers, and travel. Tracking vaccines has always been difficult but this is a solvable problem.

## Project Scope

This is not and should not be limited to the various COVID-19 vaccines. Everyone should have access to vaccines and an easy way to maintain their vaccine record. We should be able to help with the latter.

### Key Elements

- Obfuscate anything personally identifying from medical data and segregate the two
- Track vaccine
  - Date given
  - Medicine information (e.g., vaccine name, manufacturer, lot number)
  - Medical facility
- Booster requirements to remind passport holder and show completion
- Recall based on linked credentials (e.g., Passport Chip/NFC, Driver's License)
- Support recall with credentials
  - Schools
  - Employers
  - Travel/Customs
  - Vaccine Passport Holder
- Handle incoming medical EDI data to populate system without manual input (authenticated source)
- Handle self-reported information (paper source)
- Handle medical provider reported information (possible license based authenticated source?)

## Project Components

- User mobile application
- Web application
- Open API
- EDI translation