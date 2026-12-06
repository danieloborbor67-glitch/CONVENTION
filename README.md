 Power Outage Reporting System

PROG101 Final Group Project | Limkokwing University of Creative Technology, Sierra Leone
Group 7 | Class: BIT1101F | Lecturer: Mr. Elijah Laggah

About the project
Almost everything we do needs electricity. In Sierra Leone, when the light goes off or a wire or transformer is damaged, many customers do not know where to report it, or whether anyone will listen. Reports made by phone or in person are not written down in one place, so nobody can follow them up. The same fault can be reported ten times, or never, and repairs take longer than they should.
This project is our design for a Power Outage Reporting System. A customer reports a fault, an officer assigns a technician, and everyone can follow the repair until it is fixed.
This is a design project. The brief asked for the logic and planning, not a working program, so the repository has no source code.

Who it is for

| User | What they do |
| Customer | Registers, logs in, reports an outage and checks the status |
| Technician | Receives repair jobs and updates the status of a fault |
| Administrator (electricity officer) | Manages users, assigns technicians and views summary reports |

How it works
1. A customer registers and logs in.
2. The customer reports a fault by entering the area, street and type of fault.
3. The system checks for empty fields and duplicate reports, then creates a ticket number.
4. The nearest free technician is assigned, and an SMS goes to the technician and the customer.
5. The technician updates the status: Reported, Assigned, In Repair or Fixed.
6. The customer is told whenever the status changes.
7. Reports can be searched by area and status, and the administrator can view a summary.

Main rules
- A user gets three login attempts only.
- Only one open ticket is allowed for the same fault.
- Dangerous faults, such as fallen wires, are handled first.
- Only technicians can change the repair status.
- Customers’ phone numbers are kept private.

The six modules
| Module | Purpose |
| M1 Accounts | Register and log in users, and give each one a role |
| M2 Report Outage | Take the report, check it, look for duplicates and create a ticket |
| M3 Assignment | Find the nearest technician, set the priority and send alerts |
| M4 Repair Update | Let the technician update the status and inform the customer |
| M5 Search | Find reports by area and status |
| M6 Reports | Count outages by area and status |

What is in this repository
├── README.md
├── Final_Report.pdf
├── flowcharts/        Flowcharts for the main program and each module
├── pseudocode/        Pseudocode for the main program and all modules
├── presentation/      Slides for the group presentation
├── minutes/           Minutes of our group meetings
└── docs/              Supporting documentation

Open source and Digital Public Goods
We think this system should be open source because electricity is a public service, and the tool for reporting faults should not belong to one company. Anyone can reuse the design for another district or country.

Licences: MIT for the design and any code, Creative Commons CC BY 4.0 for the documents.
SDGs: SDG 7 (main goal), SDG 9, SDG 3, SDG 4 and SDG 8.
DPG principles:it works through SMS and the web, outage data can be exported as CSV, and we collect only the data we need.

How you can contribute
- Developers can turn the design into a working app.
- Students can translate it into Krio, Mende and Temne and help test it.
- Electricity staff and technicians can tell us which fault types and statuses are really used.
- Anyone can improve the documentation, open an issue or send a pull request.

Status
Design complete (algorithms, pseudocode, flowcharts, module and IPO design). Not yet built.

Team: Group 7
| Name   |      Student ID |
 Daniel Borbor| 905006593
 Edward Emmanuel Juma Sandi|905006596
 Emerson Kamara| 905006594
 Aina B C E Davies |
Licence
Design and code: MIT Licence. Documents: CC BY 4.0. 
