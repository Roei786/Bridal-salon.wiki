<html>
<body>
<!--StartFragment--><hr data-start="90" data-end="93" class="">
<h1 data-start="95" data-end="127" class="">System Architecture and Design</h1>
<h2 data-start="129" data-end="153" class="">Architecture Overview</h2>
<p data-start="154" data-end="428" class="">The system is based on a <strong data-start="179" data-end="206">Three-Tier Architecture</strong> model, ensuring clear separation of concerns between user interaction, business processing, and data storage.<br data-start="316" data-end="319">
This structure enhances maintainability, scalability, and security across the bridal salon management system.</p>
<hr data-start="430" data-end="433" class="">
<h2 data-start="435" data-end="473" class="">1. Presentation Layer (Application)</h2>
<p data-start="474" data-end="568" class=""><strong data-start="474" data-end="485">Purpose</strong>:<br data-start="486" data-end="489">
Handles direct interactions with users: Admin (Manager), Employees, and Brides.</p>
<p data-start="570" data-end="591" class=""><strong data-start="570" data-end="590">Responsibilities</strong>:</p>
<ul data-start="592" data-end="1135">
<li data-start="592" data-end="655" class="">
<p data-start="594" data-end="655" class="">Display and manage <strong data-start="613" data-end="631">Bride Profiles</strong> (create, view, update).</p>
</li>
<li data-start="656" data-end="696" class="">
<p data-start="658" data-end="696" class="">Fill and update <strong data-start="674" data-end="695">Measurement Forms</strong>.</p>
</li>
<li data-start="697" data-end="781" class="">
<p data-start="699" data-end="781" class="">Fill and update <strong data-start="715" data-end="736">Preparation Forms</strong> (makeup, hair styling, breakfast, cleaning).</p>
</li>
<li data-start="782" data-end="848" class="">
<p data-start="784" data-end="848" class="">Manage and schedule <strong data-start="804" data-end="820">Appointments</strong> (measurement, preparation).</p>
</li>
<li data-start="849" data-end="895" class="">
<p data-start="851" data-end="895" class="">View and update <strong data-start="867" data-end="885">Payment Status</strong> manually.</p>
</li>
<li data-start="896" data-end="948" class="">
<p data-start="898" data-end="948" class="">Track <strong data-start="904" data-end="921">Bride History</strong> (completed / in-progress).</p>
</li>
<li data-start="949" data-end="1005" class="">
<p data-start="951" data-end="1005" class="">Allow <strong data-start="957" data-end="979">Clock In/Clock Out</strong> operations for employees.</p>
</li>
<li data-start="1006" data-end="1064" class="">
<p data-start="1008" data-end="1064" class="">Enable <strong data-start="1015" data-end="1040">Admin to manage users</strong> (add/update Employees).</p>
</li>
<li data-start="1065" data-end="1135" class="">
<p data-start="1067" data-end="1135" class="">Provide a <strong data-start="1077" data-end="1093">Login System</strong> for authentication and role-based access.</p>
</li>
</ul>
<p data-start="1137" data-end="1158" class=""><strong data-start="1137" data-end="1157">Technology Stack</strong>:</p>
<ul data-start="1159" data-end="1304">
<li data-start="1159" data-end="1195" class="">
<p data-start="1161" data-end="1195" class="">React.js (Vite) frontend framework</p>
</li>
<li data-start="1196" data-end="1261" class="">
<p data-start="1198" data-end="1261" class="">Firebase Authentication for secure login and session management</p>
</li>
<li data-start="1262" data-end="1304" class="">
<p data-start="1264" data-end="1304" class="">Mobile-responsive design for all devices</p>
</li>
</ul>
<hr data-start="1306" data-end="1309" class="">
<h2 data-start="1311" data-end="1347" class="">2. Business Logic Layer (Backend)</h2>
<p data-start="1348" data-end="1479" class=""><strong data-start="1348" data-end="1359">Purpose</strong>:<br data-start="1360" data-end="1363">
Manages all application rules, processes user inputs, and coordinates data operations between frontend and database.</p>
<p data-start="1481" data-end="1502" class=""><strong data-start="1481" data-end="1501">Responsibilities</strong>:</p>
<ul data-start="1503" data-end="2038">
<li data-start="1503" data-end="1585" class="">
<p data-start="1505" data-end="1585" class="">Validate user inputs in forms (bride profiles, measurements, preparation forms).</p>
</li>
<li data-start="1586" data-end="1651" class="">
<p data-start="1588" data-end="1651" class="">Manage appointment scheduling, rescheduling, and cancellations.</p>
</li>
<li data-start="1652" data-end="1733" class="">
<p data-start="1654" data-end="1733" class="">Send automated <strong data-start="1669" data-end="1690">SMS notifications</strong> to brides (reminders) and staff (changes).</p>
</li>
<li data-start="1734" data-end="1806" class="">
<p data-start="1736" data-end="1806" class="">Update and track <strong data-start="1753" data-end="1771">Payment Status</strong> manually (not real-time payments).</p>
</li>
<li data-start="1807" data-end="1877" class="">
<p data-start="1809" data-end="1877" class="">Track employee working hours and generate <strong data-start="1851" data-end="1876">Monthly Shift Reports</strong>.</p>
</li>
<li data-start="1878" data-end="1928" class="">
<p data-start="1880" data-end="1928" class="">Manage bride statuses (In Progress / Completed).</p>
</li>
<li data-start="1929" data-end="1979" class="">
<p data-start="1931" data-end="1979" class="">Manage user accounts (add employees, set roles).</p>
</li>
<li data-start="1980" data-end="2038" class="">
<p data-start="1982" data-end="2038" class="">Authenticate users and enforce role-based authorization.</p>
</li>
</ul>
<p data-start="2040" data-end="2061" class=""><strong data-start="2040" data-end="2060">Technology Stack</strong>:</p>
<ul data-start="2062" data-end="2212">
<li data-start="2062" data-end="2130" class="">
<p data-start="2064" data-end="2130" class="">Node.js server (optional), or Firebase Functions for backend logic</p>
</li>
<li data-start="2131" data-end="2177" class="">
<p data-start="2133" data-end="2177" class="">Integration with Firebase Firestore Database</p>
</li>
<li data-start="2178" data-end="2212" class="">
<p data-start="2180" data-end="2212" class="">Secure APIs and validation rules</p>
</li>
</ul>
<hr data-start="2214" data-end="2217" class="">
<h2 data-start="2219" data-end="2246" class="">3. Data Layer (Database)</h2>
<p data-start="2247" data-end="2335" class=""><strong data-start="2247" data-end="2258">Purpose</strong>:<br data-start="2259" data-end="2262">
Stores all persistent application data in a structured and secure manner.</p>
<p data-start="2337" data-end="2350" class=""><strong data-start="2337" data-end="2349">Database</strong>:</p>
<ul data-start="2351" data-end="2386">
<li data-start="2351" data-end="2386" class="">
<p data-start="2353" data-end="2386" class="">Google Firebase Firestore (NoSQL)</p>
</li>
</ul>
<p data-start="2388" data-end="2409" class=""><strong data-start="2388" data-end="2408">Main Collections</strong>:</p>
<ul data-start="2410" data-end="2884">
<li data-start="2410" data-end="2453" class="">
<p data-start="2412" data-end="2453" class=""><code data-start="2412" data-end="2419">Users</code>: Employees and Admins with roles.</p>
</li>
<li data-start="2454" data-end="2548" class="">
<p data-start="2456" data-end="2548" class=""><code data-start="2456" data-end="2464">Brides</code>: Bride profiles including measurements, preparation forms, payment status, history.</p>
</li>
<li data-start="2549" data-end="2607" class="">
<p data-start="2551" data-end="2607" class=""><code data-start="2551" data-end="2565">Appointments</code>: Bride appointment details and schedules.</p>
</li>
<li data-start="2608" data-end="2675" class="">
<p data-start="2610" data-end="2675" class=""><code data-start="2610" data-end="2620">Payments</code>: Manual tracking of due payments, statuses, due dates.</p>
</li>
<li data-start="2676" data-end="2745" class="">
<p data-start="2678" data-end="2745" class=""><code data-start="2678" data-end="2692">Measurements</code>: (Optional subcollection for detailed measurements).</p>
</li>
<li data-start="2746" data-end="2803" class="">
<p data-start="2748" data-end="2803" class=""><code data-start="2748" data-end="2756">Shifts</code>: Clock-in and clock-out records for employees.</p>
</li>
<li data-start="2804" data-end="2884" class="">
<p data-start="2806" data-end="2884" class=""><code data-start="2806" data-end="2815">Reports</code>: Monthly generated reports for payments, shifts, and bride statuses.</p>
</li>
</ul>
<p data-start="2886" data-end="2913" class=""><strong data-start="2886" data-end="2912">Bride Document Example</strong>:</p>
<pre class="overflow-visible!" data-start="2914" data-end="3427"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"fullName"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Sara Cohen"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"phoneNumber"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"050-1234567"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"sara@example.com"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"weddingDate"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2024-09-15"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"assignedSeamstress"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Orly Levi"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"paymentStatus"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">false</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"historyStatus"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"In Progress"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"measurements"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>...</span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"preparationForm"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">{</span></span><span>
    </span><span><span class="hljs-attr">"makeupConfirmed"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"hairStylingConfirmed"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"breakfastOrdered"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">false</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"salonCleaningConfirmed"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-literal"><span class="hljs-keyword">true</span></span></span><span></span><span><span class="hljs-punctuation">,</span></span><span>
    </span><span><span class="hljs-attr">"notes"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Bride requested vegan breakfast."</span></span><span>
  </span><span><span class="hljs-punctuation">}</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"beforeImages"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>...</span><span><span class="hljs-punctuation">]</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"afterImages"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-punctuation">[</span></span><span>...</span><span><span class="hljs-punctuation">]</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3429" data-end="3432" class="">
<h2 data-start="3434" data-end="3455" class="">Communication Flow</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Step | Description
-- | --
1 | User interacts with the React web application (frontend).
2 | Frontend sends validated actions/requests to Backend services.
3 | Backend processes business rules, validates, and updates Firestore Database.
4 | Firestore Database stores and synchronizes real-time updates.
5 | Frontend reflects changes live via Firestore listeners and triggers notifications if needed.

## Layered Architecture Diagram

Here is the high-level overview of the system architecture based on three-tier design:
![architecture layer](https://github.com/user-attachments/assets/77f976cc-0519-48a4-949e-55cc2dba39c1)

## Summary
The bridal salon management system is designed with modularity, real-time synchronization, and role-based access control in mind.
Using a three-tier architecture guarantees that presentation, business logic, and data storage are well-separated, making the system scalable, maintainable, and user-friendly for both administrative staff and brides.

# Detailed Design

## 1. Object Identification
The following are the main objects identified in the Bridal Salon Management System:

- **Bride**: Represents a registered bride using the salon services.
- **Employee**: Represents staff members managing the salon operations.
- **Admin**: A specialized Employee with elevated permissions.
- **Appointment**: Represents a scheduled event (measurement, preparation).
- **PreparationForm**: Contains information about the bride's preparation day (makeup, hair styling, breakfast, cleaning).
- **Measurement**: Stores dress fitting measurements.
- **Payment**: Tracks manual payment status for each bride.
- **Shift**: Represents an employee's work session (clock-in/out).
- **Report**: Represents a generated monthly report for management.

---

## 2. Class Structure
Each main object is represented by a class with relevant attributes and methods:

### 2.1 Bride
- **Attributes**:
  - fullName
  - phoneNumber
  - email
  - weddingDate
  - assignedSeamstress
  - paymentStatus
  - historyStatus
  - measurements
  - preparationForm
  - images
- **Methods**:
  - updateProfile()
  - uploadImages()
  - viewHistory()

### 2.2 Employee
- **Attributes**:
  - fullName
  - email
  - role (Admin/Employee)
- **Methods**:
  - clockIn()
  - clockOut()
  - viewAssignedBrides()

### 2.3 Admin (inherits from Employee)
- **Methods**:
  - addEmployee()
  - manageShifts()
  - generateReports()

### 2.4 Appointment
- **Attributes**:
  - brideId
  - date
  - time
  - type (measurement/preparation)
  - status
- **Methods**:
  - scheduleAppointment()
  - cancelAppointment()

### 2.5 PreparationForm
- **Attributes**:
  - makeupConfirmed
  - hairStylingConfirmed
  - breakfastOrdered
  - salonCleaningConfirmed
  - notes
- **Methods**:
  - updatePreparationForm()

### 2.6 Measurement
- **Attributes**:
  - bust
  - waist
  - hips
  - notes
- **Methods**:
  - updateMeasurement()

### 2.7 Payment
- **Attributes**:
  - brideId
  - amountDue
  - isPaid
  - dueDate
- **Methods**:
  - updatePaymentStatus()
  - sendReminder()

### 2.8 Shift
- **Attributes**:
  - employeeId
  - clockInTime
  - clockOutTime
  - totalHours
- **Methods**:
  - calculateShiftDuration()

### 2.9 Report
- **Attributes**:
  - reportType
  - month
  - year
  - data
  - generatedAt
  - generatedBy
- **Methods**:
  - generateMonthlyReport()

---

## 3. Class Relationships
- A **Bride** can have multiple **Appointments**.
- A **Bride** has one **PreparationForm** and multiple **Measurements**.
- An **Employee** can manage multiple **Brides** and multiple **Shifts**.
- An **Admin** manages **Employees** and generates **Reports**.
- **Payments** are linked to a **Bride** profile manually by staff.

---

## 4. Design Patterns
- **DTO (Data Transfer Objects)**: Used to safely and efficiently transfer data between layers.
- **Role-Based Access Control (RBAC)**: Different functionalities for Admin and Employee users.
- **Real-Time Listeners (Firestore feature)**: Used to automatically update frontend when data changes in Firestore.

---

## 5. Class Diagram
Visual representation of the main objects and their relations:

![class diagram](https://github.com/user-attachments/assets/679512ee-84dc-4ec2-882e-fae6cf72773d)

---
# Sequence Diagrams

1. Bride fills Measurement Form

![Bride fills Measurement Form - sequence diagram](https://github.com/user-attachments/assets/533b4e21-654d-457e-93f2-9918472f048b)


2. Admin or Employee manages Bride Profile

![Admin or Employee manages Bride Profile - sequence diagram](https://github.com/user-attachments/assets/c8ea1e7d-92e0-46e1-a329-b151fff0686f)

3. Admin or Employee Updates Preparation Form

![Update Preparation Form - sequence diagram](https://github.com/user-attachments/assets/35139b74-787b-48b2-b3bf-f0e2c6663a4c)

4. Admin or Employee Books Appointment

![Employee Books Appointment - sequence diagram](https://github.com/user-attachments/assets/2913047a-43db-482a-a817-f0efa42e46ca)

5. Admin or Employee Tracks Payments

![Track Payments - sequence diagram](https://github.com/user-attachments/assets/3bb0c219-bbf9-4659-a973-38ae5a09c303)

6. Admin or Employee Views Bride History

![View Bride History - sequence diagram](https://github.com/user-attachments/assets/423cb9d5-b9da-45c9-90bd-ea61a6072f8c)

7. Admin or Employee Clock In/Clock Out

![Clock In or Clock Out Employee - sequence diagram](https://github.com/user-attachments/assets/4ff209c1-8863-41bf-a07f-aaabe78ff6ee)

8. Admin Manages Users

![Manage Users - sequence diagram](https://github.com/user-attachments/assets/73d7a42f-3292-4072-a697-ad9759bf5183)

9. User Login System

![Login System - sequence diagram](https://github.com/user-attachments/assets/a7357472-f64a-4af9-ae8c-edc753d36151)

10. Automatic Staff Notifications (Optional Bonus)

![Automatic Staff Notification - sequence diagram](https://github.com/user-attachments/assets/72337b87-d6cf-4eb4-9595-a2bfe42cd094)

---
</div></div>
<!--EndFragment-->
</body>
</html>