# ghjch




flowchart TD
    %% ================================
    %% ENTRY LAYER
    %% ================================
    subgraph Entry["🌐 Entry Layer"]
        P1[🌍 Public Portal<br/>Home / About / Events / Contact]
        P2[🔐 Login / Register / Password Reset]
        P3[🔑 Parent Activation<br/>/parent/activate/{token}]
        P4[🌐 Locale Switching<br/>EN / ने]
    end

    %% ================================
    %% AUTHENTICATION & SECURITY
    %% ================================
    subgraph Auth["🛡️ Authentication & Security"]
        A1[Bcrypt Password Hashing]
        A2[Role-Based Access Control<br/>7 Roles]
        A3[Session Expiration]
        A4[HTTPS-Only Cookies]
        A5[Rate Limiting / Throttle]
        A6[Anti-SSRF Push Validation]
        A7[NoStorePrivateResponses Cache Control]
        A8[Audit Log & Security Trail]
    end

    %% ================================
    %% 7 USER ROLES
    %% ================================
    subgraph Roles["👥 Seven User Roles"]
        R1[👑 Super Admin<br/>Full Access]
        R2[🏢 Admin<br/>Operations Manager]
        R3[💳 Accountant<br/>Finance & Billing]
        R4[📚 Librarian<br/>Library Management]
        R5[👩‍🏫 Teacher<br/>Assigned Classes Only]
        R6[🎓 Student<br/>Own Records Only]
        R7[👨‍👩‍👧‍👦 Parent<br/>Linked Children Only]
    end

    %% ================================
    %% CORE MODULES
    %% ================================
    subgraph Students["🎓 Student Management"]
        S1[Admission Registration & ADM_No]
        S2[Student Profiles & Photos]
        S3[Demographic & Health Data]
        S4[Parent Linkage / Siblings]
        S5[Bulk Promotion Engine]
        S6[Graduated / Alumni Archive]
    end

    subgraph Academics["🏫 Academic Structure"]
        AC1[Classes, Sections, Subjects]
        AC2[Class Tiers & Grading Systems]
        AC3[Academic Years Activate/Close/Reopen]
        AC4[Teacher Subject Mapping]
    end

    subgraph Timetable["🕒 Timetable Builder"]
        T1[Time-Slot Scheduling]
        T2[Conflict-Free Scheduling]
        T3[Weekly Class Timetable]
        T4[Examination Timetable]
    end

    subgraph Attendance["📊 Attendance Tracking"]
        AT1[Daily Roll Call]
        AT2[Student & Staff Attendance]
        AT3[Monthly Attendance Reports]
    end

    subgraph Exams["📝 Exams & Marking"]
        EX1[Continuous Assessment CA]
        EX2[Batch Mark Entry]
        EX3[Print-Ready Marksheets]
        EX4[Broadsheet Tabulation]
        EX5[Marksheet Scratch PINs]
        EX6[Exam Publish/Unpublish]
    end

    subgraph Finance["💳 Finance & Payments"]
        F1[Fee Structures per Class]
        F2[Invoice Generation]
        F3[Monthly Billing]
        F4[Idempotent Payment Engine]
        F5[Partial Payments & Balances]
        F6[Dual-Dated PDF Receipts BS/AD]
        F7[Payment Reports]
        F8[Fee Concessions]
        F9[Accounting Ledger & Fiscal Years]
        F10[Staff Payroll & Payslips]
    end

    subgraph Library["📚 Library Management"]
        L1[Book Catalog & Inventory]
        L2[Book Categories]
        L3[Issue / Return / Renewal]
        L4[Online Book Reservations]
        L5[Overdue Fine Calculation]
    end

    subgraph Facilities["🏢 Facilities"]
        FA1[Hostel & Dormitory Allocation]
        FA2[Room & Bed Assignment]
        FA3[Transport Routes & Assignment]
        FA4[Transport Attendance]
        FA5[Visitor Logs Check-in/out]
        FA6[Canteen Lunch Logs]
    end

    subgraph Notices["📢 Notice Board & Events"]
        N1[Targeted Announcements<br/>All/Teachers/Parents/Students]
        N2[Event Calendar]
        N3[School Holidays BS/AD]
    end

    subgraph StudyMaterials["📁 Study Materials & E-Learning"]
        SM1[Teacher Upload Repository]
        SM2[Class-Section Access Isolation]
        SM3[Homework & Daily Diary]
        SM4[Lesson Plans]
        SM5[Online Classes & Quizzes]
        SM6[Discussion Forum]
        SM7[Homework Submission & Evaluation]
    end

    subgraph Certificates["📜 Certificates & Documents"]
        CE1[Certificate Generation & Printing]
        CE2[Digital Vault]
        CE3[Smart ID Cards]
        CE4[Exam Admit Cards]
        CE5[Student Documents]
    end

    subgraph Wellness["🏥 Wellness & Leave"]
        W1[Student Wellness Logs]
        W2[Wellness Groups]
        W3[Leave Requests & Review]
    end

    subgraph Nepal["🇳🇵 Nepal Localization"]
        NP1[7 Provinces]
        NP2[77 Districts]
        NP3[753 Local Levels]
        NP4[Wards & Toles]
        NP5[Bilingual EN/Devanagari]
        NP6[NPR Currency]
        NP7[BS ↔ AD Dual Calendar]
        NP8[Nepali Datepicker]
    end

    subgraph Communication["💬 Communication"]
        CM1[Direct Messages]
        CM2[Surveys & Responses]
        CM3[Broadcast Notifications]
        CM4[Notification Logs]
        CM5[Feedback & Complaints]
    end

    subgraph Inventory["📦 Inventory"]
        IV1[Inventory Categories]
        IV2[Inventory Items]
        IV3[Inventory Transactions]
    end

    subgraph NepalIEMIS["🇳🇵 Nepal IEMIS / SEE"]
        IE1[EMIS Profile]
        IE2[Curriculum Management]
        IE3[SEE Candidate Management]
        IE4[JSON Export]
    end

    subgraph PWA["📱 PWA & Web Push"]
        PW1[Installable PWA]
        PW2[VAPID Web Push Notifications]
        PW3[Service Worker Offline Cache]
        PW4[Mobile Touch Dock]
        PW5[Liquid Glass Navigation]
    end

    subgraph Public["🌐 Public Portal Features"]
        PU1[Landing Pages Home/About/Events/Contact]
        PU2[Contact Inquiry Form]
        PU3[Entrance Exam Results]
        PU4[Privacy Policy & Terms]
        PU5[Locale Switching]
    end

    subgraph CLI["💻 CLI Artisan Commands"]
        CL1[sms:install]
        CL2[db:backup / db:restore]
        CL3[create-database]
        CL4[generate-vapid-keys]
        CL5[import-nepal-locations]
    end

    subgraph Storage["💾 Data & Storage Layer"]
        DB1[(MySQL 8.0 InnoDB<br/>ACID Transactions)]
        DB2[Private & Public Storage]
        DB3[VAPID Keyring]
    end

    %% ================================
    %% FLOWS
    %% ================================

    %% Entry -> Auth
    P1 --> P2
    P2 --> P3
    P3 --> P4

    %% Auth -> Roles
    A1 --> A2
    A2 --> R1 & R2 & R3 & R4 & R5 & R6 & R7
    A3 & A4 & A5 & A6 & A7 & A8 --> A2

    %% Roles -> Modules (Super Admin = All)
    R1 --> Students & Academics & Timetable & Attendance & Exams & Finance & Library & Facilities & Notices & StudyMaterials & Certificates & Wellness & Nepal & Communication & Inventory & NepalIEMIS & PWA & Public & CLI

    %% Roles -> Modules (Admin)
    R2 --> Students & Academics & Timetable & Attendance & Exams & StudyMaterials & Facilities & Notices & Nepal & Communication

    %% Roles -> Modules (Accountant)
    R3 --> Finance & Students & Timetable & Notices & Nepal

    %% Roles -> Modules (Librarian)
    R4 --> Library & Timetable & Notices & Nepal

    %% Roles -> Modules (Teacher)
    R5 --> Attendance & Exams & StudyMaterials & Timetable & Notices & Nepal & Library & Certificates & Wellness

    %% Roles -> Modules (Student)
    R6 --> Timetable & Attendance & Exams & Finance & Notices & StudyMaterials & Library & Certificates & Facilities & Wellness

    %% Roles -> Modules (Parent)
    R7 --> Timetable & Attendance & Exams & Finance & Notices & StudyMaterials & Library & Facilities

    %% Modules -> Storage
    Students --> DB1
    Academics --> DB1
    Timetable --> DB1
    Attendance --> DB1
    Exams --> DB1
    Finance --> DB1
    Library --> DB1
    Facilities --> DB1
    Notices --> DB1
    StudyMaterials --> DB1
    Certificates --> DB1
    Wellness --> DB1
    Nepal --> DB1
    Communication --> DB1
    Inventory --> DB1
    NepalIEMIS --> DB1

    %% PWA -> Storage
    PW2 --> DB3

    %% CLI -> Storage
    CL1 & CL2 & CL3 & CL4 & CL5 --> DB1

    %% Security wraps everything
    Auth -.-> Roles
    Auth -.-> Students
    Auth -.-> Academics
    Auth -.-> Timetable
    Auth -.-> Attendance
    Auth -.-> Exams
    Auth -.-> Finance
    Auth -.-> Library
    Auth -.-> Facilities
    Auth -.-> Notices
    Auth -.-> StudyMaterials
    Auth -.-> Certificates
    Auth -.-> Wellness
    Auth -.-> Nepal
    Auth -.-> Communication
    Auth -.-> Inventory
    Auth -.-> NepalIEMIS
    Auth -.-> PWA
    Auth -.-> Public

    %% ================================
    %% STYLING
    %% ================================
    classDef entry fill:#EAF2F8,stroke:#356A91,stroke-width:2px;
    classDef auth fill:#0A1931,stroke:#4A7FA7,color:#FFFFFF,stroke-width:3px;
    classDef role fill:#1A3D63,stroke:#4A7FA7,color:#FFFFFF,stroke-width:3px;
    classDef module fill:#F6FAFD,stroke:#4A7FA7,stroke-width:2px;
    classDef storage fill:#F0FDF4,stroke:#16A34A,stroke-width:3px;
    classDef pwa fill:#F3E8FF,stroke:#8B5CF6,stroke-width:2px;
    classDef public fill:#FEF2F2,stroke:#DC143C,stroke-width:2px;
    classDef cli fill:#FFF7ED,stroke:#F59E0B,stroke-width:2px;

    class P1,P2,P3,P4 entry;
    class A1,A2,A3,A4,A5,A6,A7,A8 auth;
    class R1,R2,R3,R4,R5,R6,R7 role;
    class S1,S2,S3,S4,S5,S6,AC1,AC2,AC3,AC4,T1,T2,T3,T4,AT1,AT2,AT3,EX1,EX2,EX3,EX4,EX5,EX6,F1,F2,F3,F4,F5,F6,F7,F8,F9,F10,L1,L2,L3,L4,L5,FA1,FA2,FA3,FA4,FA5,FA6,N1,N2,N3,SM1,SM2,SM3,SM4,SM5,SM6,SM7,CE1,CE2,CE3,CE4,CE5,W1,W2,W3,NP1,NP2,NP3,NP4,NP5,NP6,NP7,NP8,CM1,CM2,CM3,CM4,CM5,IV1,IV2,IV3,IE1,IE2,IE3,IE4 module;
    class PW1,PW2,PW3,PW4,PW5 pwa;
    class PU1,PU2,PU3,PU4,PU5 public;
    class CL1,CL2,CL3,CL4,CL5 cli;
    class DB1,DB2,DB3 storage;

    linkStyle default stroke:#4A7FA7,stroke-width:1px;
