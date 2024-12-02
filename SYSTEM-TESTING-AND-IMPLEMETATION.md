System testing is a crucial phase in the development of the QR Code and Website Bus
Route Tracking Information System. It involves validating the integrated system to verify that
it meets the specified requirements. This comprehensive testing phase encompasses various
types of tests to ensure the system's functionality, reliability, performance, and security across
all its components and user interfaces. Here, we will explore the different types of system
testing executed for this project, highlighting their significance and outcomes.

4.1 UNIT TESTING


The first step in our testing process was unit testing, where individual units or
components of the web application were tested in isolation. This was crucial for identifying
any issues at the earliest stage of development. Developers wrote and executed test cases for
discrete functions within each module, such as user registration, login functionality, and QR
code generation. This ensured that each function performed as expected before integrating the
units into the larger system.


4.2 INTEGRATION TESTING


After unit testing, integration testing was conducted to evaluate the combined parts of
the application to determine if they worked together as intended. This step was essential for
uncovering interface defects between integrated components. For example, testing the
interaction between the 'Bus Route' module and 'Stop Details' module ensured that users could
seamlessly retrieve bus stop information after selecting a specific route. Integration testing
helped in identifying discrepancies in data flow and function calls between modules.


4.3 FUNCTIONAL TESTING


Functional testing focused on assessing each feature of the application against the
functional requirements. Test cases were designed to cover all possible inputs and usage
scenarios to ensure that the system behaved as expected. This included verifying the correctness
of bus routes and stops displayed, accuracy of fare calculations, the functionality of the query
system, and the integrity of the user registration and login processes. Special attention was 
given to the QR code generation and scanning feature to ensure it accurately represented bus
route details.


4.4 SYSTEM TESTING


With all components integrated, system testing was conducted to evaluate the
complete and fully integrated application against the specified requirements. This end-to-end
testing phase assessed the system's compliance, overall behavior, and user experience. Test
scenarios included a mix of typical user interactions and edge cases, such as registering a new
user, finding bus routes, scanning QR codes for route details, submitting queries, and admin
functionalities like updating bus details and responding to user queries.


4.5 PERFORMANCE TESTING


Performance testing aimed to evaluate the system's stability, responsiveness, and
scalability under various load conditions. Simulated users interacted with the application to
measure response times, throughput rates, and the system's ability to handle concurrent access.
This was particularly important for the 'Bus Route' and 'Stop Details' modules, where real-time
information retrieval was critical. The system was tested for peak load performance to ensure
that it could manage high user volumes without significant degradation in performance.


4.6 SECURITY TESTING


Given the nature of user data handled by the system, security testing was paramount.
This involved assessing the application for vulnerabilities such as SQL injection, cross-site
scripting (XSS), and ensuring that user data, especially passwords and personal information,
were adequately protected. Authentication and authorization mechanisms were rigorously
tested to prevent unauthorized access to sensitive admin functionalities and user information.


4.7 USABILITY TESTING


Usability testing involved real users interacting with the system to assess its ease of
use, navigation, and overall user experience. Feedback was collected on the intuitiveness of the
user interface, clarity of instructions, and visual design of the application. This feedback was
instrumental in refining the UI/UX design, ensuring that users could easily register, log in, find
bus routes, and utilize the QR code feature without confusion.


4.8 ACCEPTANCE TESTING


The final phase of testing was acceptance testing, where the completed application
was presented to Users to ensure it met their expectations and requirements. This involved
testing the application in a production-like environment to validate its readiness for
deployment. User feedback was used to make final adjustments before the official launch

