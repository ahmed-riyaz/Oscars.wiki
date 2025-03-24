
```markdown
# Vehicle Maintenance System Wiki

## Project Overview
The Vehicle Maintenance System (VMS) is a Java-based application designed to manage vehicle maintenance operations for a service center. It allows users to manage customers, vehicles, services, appointments, payments, and inventory, with features for user authentication, auditing, and reporting. The project uses JavaFX for the frontend, Hibernate ORM for database interaction, and Oracle Database with PL/SQL for backend logic.

### Team Members
- **Riyasdeen**
- **Jaya Surya Reddy**
- **Hari Krishna**
- **Sri Bindu**

---

## Project Setup

### Prerequisites
- **Java**: JDK 21
- **JavaFX**: JavaFX SDK 23.0.2
- **Oracle Database**: Oracle 19c or compatible
- **Maven**: For dependency management
- **IntelliJ IDEA**: Recommended IDE

### Installation
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-repo/vehicle-maintenance-system.git
   cd vehicle-maintenance-system
   ```

2. **Set Up JavaFX**:
   - Download JavaFX SDK 23.0.2 from [Gluon](https://gluonhq.com/products/javafx/).
   - Add the JavaFX SDK to your project:
     - In IntelliJ: File > Project Structure > Libraries > Add JavaFX SDK.
   - Update your run configuration with VM options:
     ```plaintext
     --module-path "C:\Program Files\Java\javafx-sdk-23.0.2\lib" --add-modules javafx.controls,javafx.fxml --add-opens com.oscars.vehiclemaintenancesystem/com.oscars.vehiclemaintenancesystem.entity=org.hibernate.orm.core
     ```

3. **Set Up Oracle JDBC Driver**:
   - Add the Oracle JDBC driver (`ojdbc11.jar`) to your project:
     - In `pom.xml`:
       ```xml
       <dependency>
           <groupId>com.oracle.database.jdbc</groupId>
           <artifactId>ojdbc11</artifactId>
           <version>23.2.0.0</version>
       </dependency>
       ```
     - Or manually add `ojdbc11.jar` to your project libraries in IntelliJ.

4. **Configure Database**:
   - Create an Oracle database schema with the following tables: `Customers`, `Vehicles`, `Services`, `Service_Packages`, `Service_Package_Details`, `Appointments`, `Payments`, `Inventory`, `Roles`, `Users`, `Notifications`, `Audit_Log`, `Error_Log`.
   - Update `hibernate.cfg.xml` with your database credentials:
     ```xml
     <property name="hibernate.connection.url">jdbc:oracle:thin:@calvin.humber.ca:1521:grok</property>
     <property name="hibernate.connection.username">oscars</property>
     <property name="hibernate.connection.password">your_password</property>
     ```

5. **Run the Application**:
   - Open the project in IntelliJ.
   - Run `Main.java` to launch the application.
   - Log in with credentials (e.g., username: `surya`, password: `surya123`).

---

## Progress Made

### Phase 1 (Up to March 16, 2025)
- **Database Design**: Designed the database schema with 14 tables and established relationships using foreign key constraints.
- **Initial Backend Setup**: Set up Hibernate ORM to map database tables to Java entities.

### Phase 2 (March 17–March 23, 2025)
- **Database Setup**:
  - Created the database schema with 14 tables (e.g., `Customers`, `Vehicles`, `Services`, `Appointments`).
  - Integrated Hibernate ORM to map tables to Java entities and implemented HQL joins for relational data retrieval (e.g., joining `Appointments` with `Vehicles` and `Customers`).

- **PL/SQL Development**:
  - **Stored Procedure**: `CalculateAppointmentCost` to calculate the total cost of an appointment, including service and package costs.
    ```sql
    CREATE OR REPLACE PROCEDURE CalculateAppointmentCost (
        p_appointment_id IN VARCHAR2,
        p_total_cost OUT NUMBER
    ) AS
    BEGIN
        SELECT SUM(s.base_cost + COALESCE(sp.discount_price, 0))
        INTO p_total_cost
        FROM Appointments a
        JOIN Services s ON a.service_id = s.service_id
        LEFT JOIN Service_Packages sp ON a.package_id = sp.package_id
        WHERE a.appointment_id = p_appointment_id;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            p_total_cost := 0;
    END;
    ```
  - **Function**: `CheckInventoryForService` to check inventory availability for a service.
    ```sql
    CREATE OR REPLACE FUNCTION CheckInventoryForService (
        p_service_id IN VARCHAR2
    ) RETURN BOOLEAN AS
        v_quantity NUMBER;
    BEGIN
        SELECT i.quantity
        INTO v_quantity
        FROM Inventory i
        JOIN Services s ON s.service_id = p_service_id
        WHERE i.item_name = 'Oil Filter';
        RETURN v_quantity > 0;
    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RETURN FALSE;
    END;
    ```
  - **Trigger**: `PaymentAuditTrigger` to log changes to the `Payments` table into the `Audit_Log` table.
    ```sql
    CREATE OR REPLACE TRIGGER PaymentAuditTrigger
    AFTER UPDATE ON Payments
    FOR EACH ROW
    BEGIN
        INSERT INTO Audit_Log (log_id, table_name, action, details, timestamp, user_id)
        VALUES (
            'LOG' || TO_CHAR(seq_audit.NEXTVAL, 'FM00000'),
            'Payments',
            'UPDATE',
            'Payment ID: ' || :OLD.payment_id || ' Amount changed from ' || :OLD.amount || ' to ' || :NEW.amount,
            SYSDATE,
            USER
        );
    END;
    ```

- **User Authentication**:
  - Designed and implemented the login screen UI using JavaFX, with a header ("Vehicle Service Management System"), menu bar, and styled login form.
  - Implemented user authentication logic to validate username and password against the `Users` table, transitioning to the admin dashboard on successful login.

- **Admin Dashboard UI**:
  - Designed the admin dashboard sidebar with buttons for "User Management," "Inventory Management," "Payment and Invoice," "Audit Logs," "Reports," and "Modify Variables."
  - Implemented the main content area with four panels (System Status, Database Status, Active Users, Active Services), fetching dynamic data for Active Users and Active Services.

- **Customer Management Backend**:
  - Implemented the `CustomerDAO` with CRUD operations for managing customers, integrated with Hibernate.

- **Vehicle Service Management Backend**:
  - Implemented the `ServiceDAO` and `ServicePackageDAO` with CRUD operations for managing vehicle services, integrated with Hibernate.
  - Tested the backend logic to ensure functionality.

#### Task Division in Phase 2
- **Riyasdeen**: Database setup, Hibernate integration, PL/SQL development (stored procedures, functions, triggers), `CustomerDAO` implementation.
- **Jaya Surya Reddy**: Login screen UI design and user authentication implementation.
- **Hari Krishna**: Admin dashboard UI design and implementation, including sidebar and status panels.
- **Sri Bindu**: Vehicle service management backend (`ServiceDAO`, `ServicePackageDAO`), testing and debugging.

#### Challenges Faced
- **Missing Image Resources**: Encountered an error (`javafx.fxml.LoadException: Invalid resource: /images/logo.png not found`) due to missing `logo.png`. Resolved by removing `ImageView` elements temporarily.
- **PL/SQL Debugging**: Debugging PL/SQL triggers was challenging; used `DBMS_OUTPUT.PUT_LINE` and `USER_ERRORS` view to resolve issues.
- **Styling Consistency**: Adjusted `styles.css` to ensure hover effects and UI styling matched the design.

---

## Project Plan for Phase 3 (March 24–March 30, 2025)

### Remaining Tasks
| **Task**                     | **Assigned Member**   | **Deadline** | **Status**   |
|------------------------------|-----------------------|--------------|--------------|
| Complete Appointment Management UI | Hari Krishna         | March 27     | In Progress  |
| Develop Invoice and Revenue Report UI | Sri Bindu           | March 28     | In Progress  |
| Integrate FrontEnd/Backend   | Riyasdeen            | March 29     | Not Started  |
| Add Password Hashing         | Jaya Surya Reddy     | March 28     | Not Started  |
| Test and Debug PL/SQL Blocks | Riyasdeen            | March 30     | Not Started  |
| Add Placeholder Logo Image   | Jaya Surya Reddy     | March 26     | Not Started  |

### Gantt Chart (Simplified)
```
Task                     | 24 Mar | 25 Mar | 26 Mar | 27 Mar | 28 Mar | 29 Mar | 30 Mar |
-------------------------|--------|--------|--------|--------|--------|--------|--------|
Appointment Management UI|        |        |        |  Hari  |  Hari  |        |        |
Invoice/Revenue Report UI|        |        |        |        |  Sri   |  Sri   |        |
Integrate FrontEnd/Backend|        |        |        |        |        |  Riyas |  Riyas |
Password Hashing         |        |  Jaya  |  Jaya  |        |        |        |        |
Test PL/SQL Blocks       |        |        |        |        |        |        |  Riyas |
Add Placeholder Logo     |  Jaya  |  Jaya  |        |        |        |        |        |
```

### Bonus Features Planned
- **Password Hashing**: Implement secure password storage using BCrypt.
- **Notification System**: Add a notification feature to alert users of upcoming appointments.
- **Dynamic Reporting**: Generate PDF reports for invoices and revenue using iText.
- **Role-Based Access Control**: Implement roles (e.g., Admin, Mechanic) with different permissions.

---

## How to Contribute
1. **Fork the Repository**:
   - Fork the repository to your GitHub account.

2. **Create a Branch**:
   - Create a branch for your feature or bug fix:
     ```bash
     git checkout -b feature/your-feature-name
     ```

3. **Make Changes**:
   - Implement your changes in the codebase.
   - Follow the coding standards (e.g., use Java naming conventions, comment PL/SQL blocks).

4. **Commit and Push**:
   - Commit your changes with a descriptive message:
     ```bash
     git commit -m "Add appointment management UI"
     ```
   - Push to your fork:
     ```bash
     git push origin feature/your-feature-name
     ```

5. **Create a Pull Request**:
   - Go to the original repository on GitHub and create a pull request from your branch.
   - Provide a detailed description of your changes and link to any relevant Jira issues.

---

## Project Structure
```
VehicleMaintenanceSystem/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── com/
│   │   │   │   ├── oscars/
│   │   │   │   │   ├── vehiclemaintenancesystem/
│   │   │   │   │   │   ├── Main.java
│   │   │   │   │   │   ├── entity/              # Entity classes
│   │   │   │   │   │   ├── dao/                 # DAO interfaces and implementations
│   │   │   │   │   │   ├── util/
│   │   │   │   │   │   │   └── HibernateUtil.java
│   │   │   │   │   │   └── ui/                  # JavaFX UI classes
│   │   │   │   │   │       ├── LoginController.java
│   │   │   │   │   │       ├── AdminDashboardController.java
│   │   │   │   │   │       ├── LoginApp.java
│   │   │   │   │   │       └── AdminDashboardApp.java
│   │   └── resources/
│   │       ├── hibernate.cfg.xml
│   │       ├── login.fxml
│   │       ├── admin_dashboard.fxml
│   │       └── styles.css
```

---

## Future Enhancements
- **Appointment Management UI**: Complete the UI for managing appointments, including a table to list appointments and forms to create/edit them.
- **Invoice and Revenue Reports**: Implement a UI for generating and displaying invoices and revenue reports, integrating with the `CalculateAppointmentCost` PL/SQL procedure.
- **FrontEnd/Backend Integration**: Fully integrate the frontend UI with backend logic using Hibernate and PL/SQL.
- **Security**: Add password hashing and role-based access control to enhance security.
- **Notifications**: Implement a notification system to alert users of upcoming appointments.

---

## Contact
For any questions or contributions, please contact the team:
- **Riyasdeen**: [email@example.com]
- **Jaya Surya Reddy**: [email@example.com]
- **Hari Krishna**: [email@example.com]
- **Sri Bindu**: [email@example.com]
```

---

### Instructions to Add to GitHub Wiki
1. **Create a GitHub Repository** (if not already done):
   - Go to GitHub and create a repository named `vehicle-maintenance-system`.
   - Initialize it with a `README.md`.

2. **Enable the Wiki**:
   - In your repository, go to the **Wiki** tab.
   - Click **Create the first page** if the wiki is not yet enabled.

3. **Add the Content**:
   - Click **New Page** or edit the existing "Home" page.
   - Copy the Markdown content above and paste it into the wiki editor.
   - Click **Save Page**.

4. **Add Additional Pages (Optional)**:
   - Create additional wiki pages for specific topics (e.g., "Database Setup," "PL/SQL Development") by clicking **New Page** and linking them from the main page using Markdown links:
     ```markdown
     - [Database Setup](Database-Setup)
     - [PL/SQL Development](PLSQL-Development)
     ```

5. **Link to Wiki from README**:
   - In your repository’s `README.md`, add a link to the wiki:
     ```markdown
     ## Documentation
     For detailed project documentation, visit the [Wiki](https://github.com/your-repo/vehicle-maintenance-system/wiki).
     ```

---

### Next Steps
1. **Publish the Wiki**: Ensure the wiki content is published and accessible to your team.
2. **Add Images**: If you have a `logo.png`, place it in `src/main/resources/images/` and update the FXML files to include the `ImageView` elements.
3. **Enhance Application**:
   - Implement navigation for sidebar buttons (e.g., "User Management" opens a user management view).
   - Add more dynamic data to the dashboard (e.g., system status based on actual checks).
4. **Expand**:
   - Add more views (e.g., a user management page with a table of users).

Please let me know if you’d like to add more sections to the wiki or proceed with implementing any of the remaining tasks! If you have specific requirements for the wiki (e.g., additional pages, diagrams), I can assist further.