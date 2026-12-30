# Assignment-2-User-Stories
## Digital Visitor Management System – User Stories
US-01: Visitor Registration
-Given: The visitor is on the registration page.

-When: The visitor enters their name, mobile number, and email address and submits the registration form.
-Then: The system validates the entered details, successfully registers the visitor, and generates a unique visitor ID.

US-02: Visitor Pre-Registration
-Given: The employee is logged into the visitor management system.
-When: The employee enters visitor details and selects the visit date and time.
-Then: The system saves the visitor details and sends a confirmation notification to the visitor.

US-03: QR Code Generation
-Given: The visitor has successfully registered or been pre-registered.
-When: The system generates a QR code for the visitor.
-Then: The system generates a unique QR code, allows scanning, and rejects invalid or expired QR codes.

US-04: Visitor Check-In
-Given: The visitor has arrived at the organization with valid registration details.
-When: The security guard verifies the visitor details and confirms check-in.
-Then: The system records the check-in time and updates the visitor status to "Checked In".

US-05: Host Notification
-Given: The visitor has successfully checked in and an employee is assigned as the host.
-When: The visitor completes the check-in process.
-Then: The system identifies the assigned host, sends an arrival notification, and maintains the notification history.

US-06: Visitor Check-Out
-Given: The visitor is currently inside the organization with an active check-in status.
-When: The security guard records the visitor's check-out.
-Then: The system records the check-out time, updates the visitor status to "Checked Out", and calculates the total visit duration.

US-07: Admin Dashboard
-Given: The administrator is logged into the visitor management system.
-When: The administrator opens the dashboard and views visitor statistics.
-Then: The system displays the total number of visitors, currently active visitors, and daily and monthly visitor statistics.

US-08: Visitor Reports
-Given: The administrator is logged into the system and visitor records are available.
-When: The administrator filters visitor records by date and selects the export option.
-Then: The system displays the visitor history and allows the administrator to download reports in PDF or Excel format.

US-09: Identity Verification
-Given: A visitor has submitted their identity document for verification.
-When: The security guard verifies the identity document and updates the verification status.
-Then: The system updates the verification status and restricts entry to visitors whose identities are invalid or unauthorized.

US-10: Emergency Visitor Tracking
-Given: An emergency situation has been declared and visitors are currently inside the organization.
-When: The safety officer opens the emergency visitor tracking dashboard.
-Then: The system displays all active visitors along with their details and assigned host information and allows the safety officer to generate an emergency visitor report.
