# LabSphere --- Sprint 0 Epic and Backlog Reference

**Project:** LabSphere\
**Project title:** Shared Resource Reservation and Laboratory Inventory
Management Platform\
**Status:** Draft for team discussion and Review 0


## 2. Product goal

Provide a centralized, searchable and reliable platform through which
students, faculty and institutional staff can discover shared laboratory
resources, reserve rooms and reusable equipment, request consumables,
and manage institutional resource usage.

The platform must enforce booking policies, maintain accurate inventory,
publish calendar feeds, provide notifications and utilization reports,
and expose recorded facility accessibility information.

**SDG alignment:** SDG 4, Target 4.a. The platform records and displays
facility accessibility information; it does not physically upgrade
facilities.

## 3. Stakeholders and personas

  -----------------------------------------------------------------------
  Persona                             Main goals
  ----------------------------------- -----------------------------------
  Student                             Discover resources, check
                                      availability, reserve equipment or
                                      rooms, request consumables

  Faculty member                      Find and reserve resources for
                                      academic or research activities

  Lab technician                      Record equipment checkout and
                                      return, update maintenance status

  Resource manager                    Manage facilities, resources,
                                      booking policies, approvals and
                                      inventory

  Administrator                       Oversee platform operations and
                                      utilization

  User with accessibility needs       Find facilities using recorded
                                      accessibility attributes
  -----------------------------------------------------------------------

## 4. Finalized epics

  --------------------------------------------------------------------------
  Epic              Name              Outcome              Scope
  ----------------- ----------------- -------------------- -----------------
  E1                Resource          Centralized resource Mandatory MVP
                    Catalogue &       records and          
                    Discovery         cross-lab discovery  

  E2                Reservation &     Conflict-free room   Mandatory MVP
                    Calendar          and                  
                    Management        reusable-equipment   
                                      reservations         

  E3                Booking Policy &  Configurable         Mandatory MVP
                    Approval          institutional rules  
                    Management        and approval         
                                      workflows            

  E4                Inventory &       Accurate checkout,   Mandatory MVP
                    Equipment         return, consumable   
                    Lifecycle         and maintenance      
                    Management        records              

  E5                Accessibility &   Facility             Mandatory MVP
                    Resource          accessibility        
                    Analytics         information,         
                                      evaluation and       
                                      utilization reports  

  E6                AI-Powered        Conversational       Additional
                    Resource          discovery and        enhancement
                    Assistant         booking guidance     
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 5. Epic E1 --- Resource Catalogue & Discovery

**Goal:** Maintain a centralized, searchable catalogue of rooms,
laboratories, equipment, reusable components and consumables across
multiple facilities.

### Features

-   Register laboratories and facilities.
-   Register rooms, equipment, reusable components and consumables.
-   Categorize and distinguish reusable resources from consumables.
-   Store specifications, descriptions and photographs.
-   Store total and available quantities.
-   Associate resources with laboratory locations.
-   Search across multiple laboratories.
-   Filter by category, location, resource type and availability.
-   View resource details.
-   Update or deactivate resource records.

### User stories, tasks and acceptance criteria

#### US1.1 --- Register laboratories and facilities

**User story:** As a resource manager, I want to register laboratories
and facilities so that their resources can be maintained centrally.

**Tasks** - Design the facility registration form. - Define facility
fields such as name, description and location. - Implement facility
registration API and persistence. - Validate mandatory fields and handle
duplicate records. - Display registered facilities in the catalogue.

**Acceptance criteria** - Only authorized resource managers can register
facilities. - Mandatory facility information is validated. - Each
facility receives a unique identifier. - Duplicate records are detected
or flagged. - Successfully registered facilities appear in the
catalogue.

#### US1.2 --- Register resources

**User story:** As a resource manager, I want to register equipment,
reusable components and consumables so that users can discover
institutional resources.

**Tasks** - Design the resource registration form. - Define resource
categories and types. - Capture specifications, descriptions and
photographs. - Capture total and available quantities. - Associate each
resource with a facility or laboratory. - Implement resource
registration API and validation.

**Acceptance criteria** - Managers can register rooms, equipment,
reusable components and consumables. - Every resource is associated with
a facility or laboratory. - Specifications, photographs and quantities
are supported. - Reusable and consumable resources are
distinguishable. - Negative or invalid quantities are rejected.

#### US1.3 --- Search resources

**User story:** As a student, I want to search resources across multiple
laboratories so that I can find the equipment I require.

**Tasks** - Design the search interface. - Implement keyword-based
search. - Retrieve matching resources across facilities. - Display
search results and relevant resource summaries. - Handle empty search
results.

**Acceptance criteria** - Users can search by resource name and relevant
keywords. - Search covers multiple registered laboratories. - Matching
results are displayed. - An appropriate message appears when no
resources match.

#### US1.4 --- Filter resources

**User story:** As a student, I want to filter resources by category,
location, type and availability so that I can narrow down my search.

**Tasks** - Implement category filters. - Implement laboratory and
location filters. - Implement reusable/consumable type filters. -
Implement availability filters. - Support combining and clearing
filters.

**Acceptance criteria** - Users can filter by category, location,
resource type and availability. - Multiple filters work together. -
Results match the selected filters. - Clearing filters restores the
unfiltered results. - Availability is based on authoritative platform
records.

#### US1.5 --- View resource details

**User story:** As a student, I want to view detailed resource
information so that I can determine whether a resource meets my
requirements.

**Tasks** - Create the resource details page. - Display specifications,
descriptions and photographs. - Display total and available
quantities. - Display resource type and laboratory location. - Retrieve
current availability information.

**Acceptance criteria** - Details show recorded specifications,
photographs, quantities and location. - Reusable and consumable
resources are clearly identified. - Availability reflects current
platform records. - Missing optional information does not break the
details page.

#### US1.6 --- Update or deactivate resources

**User story:** As a resource manager, I want to update or deactivate
resource records so that catalogue information remains accurate.

**Tasks** - Implement resource editing. - Implement resource
deactivation. - Validate updated information and quantities. - Preserve
relevant reservation and inventory history.

**Acceptance criteria** - Authorized managers can update resource
information. - Changes appear in catalogue and detail views. - Invalid
information is rejected. - Deactivated resources are not offered for new
reservations. - Historical records remain intact.

------------------------------------------------------------------------

# 6. Epic E2 --- Reservation & Calendar Management

**Goal:** Enable time-based reservations of rooms and reusable equipment
while preventing conflicts and reservations beyond available quantities.

### Features

-   Resource availability calendar.
-   Time-based room reservations.
-   Time-based reusable-equipment reservations.
-   Quantity-based equipment booking.
-   Server-side availability validation.
-   Conflict and concurrent-request prevention.
-   Reservation status and history.
-   Reservation cancellation.
-   Personal iCalendar-compatible subscription feeds.
-   Resource-specific iCalendar-compatible subscription feeds.
-   Booking confirmations and reminders.

### User stories, tasks and acceptance criteria

#### US2.1 --- View resource availability

**User story:** As a student, I want to view resource availability so
that I can select an appropriate reservation period.

**Tasks** - Design the reservation calendar. - Implement date and time
selection. - Retrieve availability from the backend. - Display available
and unavailable slots. - Include existing reservations and maintenance
restrictions.

**Acceptance criteria** - Users can view availability for a selected
resource and date. - Available and unavailable slots are
distinguishable. - Existing reservations and maintenance periods are
reflected. - Availability comes from the authoritative reservation
platform.

#### US2.2 --- Reserve reusable equipment

**User story:** As a student, I want to reserve reusable equipment so
that I can use it during my required time period.

**Tasks** - Design the equipment reservation form. - Capture resource,
date, start time, end time and quantity. - Validate availability and
user access. - Integrate applicable booking-policy validation. -
Implement reservation API and save booking details.

**Acceptance criteria** - Users can request eligible reusable
equipment. - Dates and times must be valid. - Requested quantity cannot
exceed available capacity. - Overlapping reservations cannot exceed
available quantities. - Successful reservations are stored with the
correct user and resource. - The user receives a booking reference and
status.

#### US2.3 --- Reserve laboratory rooms

**User story:** As a student or faculty member, I want to reserve a
laboratory room so that I can conduct academic or research activities.

**Tasks** - Design the room reservation form. - Retrieve available
rooms. - Capture date and time. - Validate availability and booking
restrictions. - Save reservation details and display status.

**Acceptance criteria** - Users can reserve available rooms. - Start and
end times must be valid. - Conflicting room reservations are
prevented. - Opening hours and access restrictions are enforced. -
Approval requirements are applied when configured.

#### US2.4 --- Prevent booking conflicts

**User story:** As a resource manager, I want the system to prevent
conflicting and over-capacity concurrent reservations so that resources
are not overbooked.

**Tasks** - Implement server-side availability validation. - Implement
transaction-safe reservation creation. - Implement database concurrency
controls. - Validate overlapping room bookings. - Validate aggregate
equipment quantities for overlapping periods. - Handle simultaneous
requests and return meaningful errors.

**Acceptance criteria** - Overlapping confirmed bookings for the same
room cannot both succeed. - Concurrent equipment reservations cannot
exceed available quantity. - Availability is revalidated when a booking
is committed. - Failed requests do not incorrectly reduce
availability. - Database records remain consistent after concurrent
requests.

#### US2.5 --- Cancel reservations

**User story:** As a user, I want to cancel eligible reservations so
that resources can be made available to others.

**Tasks** - Display personal reservation history. - Implement
cancellation. - Validate ownership and cancellation restrictions. -
Update reservation status and availability. - Update relevant calendar
feeds and trigger notifications.

**Acceptance criteria** - Users can cancel eligible reservations. -
Unauthorized users cannot cancel another user's reservation. - Cancelled
reservations no longer block availability. - Cancellation status is
reflected in relevant calendars. - Cancellation is recorded.

#### US2.6 --- View reservation history

**User story:** As a user, I want to view my reservation history so that
I can track my bookings.

**Tasks** - Create the reservation history page. - Retrieve records for
the authenticated user. - Display resource, location, date, time and
status. - Implement date and status filters.

**Acceptance criteria** - Users can view their own reservation
history. - Each record shows resource, date, time and status. - Pending,
approved, rejected and cancelled statuses are distinguishable. - Private
records are protected from unauthorized access.

#### US2.7 --- Subscribe to reservation calendars

**User story:** As a user, I want personal and resource-specific
calendar feeds so that I can view reservations in external calendar
applications.

**Tasks** - Generate iCalendar-compatible feeds. - Generate personal
reservation feeds. - Generate resource-specific feeds. - Implement
secure feed access. - Reflect reservation changes in feeds.

**Acceptance criteria** - Personal and resource-specific feeds are
supported. - Feeds use an iCalendar-compatible format. - Reservation
changes are reflected. - Private booking information is not exposed to
unauthorized subscribers.

#### US2.8 --- Receive booking notifications

**User story:** As a user, I want booking confirmations and reminders so
that I remain informed about my reservations.

**Tasks** - Implement booking confirmation notifications. - Implement
reminder scheduling. - Implement cancellation notifications. - Integrate
email or in-app delivery. - Record delivery status and handle failures.

**Acceptance criteria** - Successful reservations trigger
confirmations. - Upcoming reservations trigger reminders. - Cancellation
updates are communicated. - Notifications contain relevant booking
information. - Notification failure does not silently alter reservation
status.

------------------------------------------------------------------------

# 7. Epic E3 --- Booking Policy & Approval Management

**Goal:** Allow resource managers to configure institutional booking
rules and manage reservations requiring approval.

### Features

-   Resource-manager dashboard.
-   Opening-hours configuration.
-   Booking quotas and duration limits.
-   User and group access restrictions.
-   Maintenance-period configuration.
-   Approval requirement configuration.
-   Pending request management.
-   Reservation approval and rejection.
-   Backend policy enforcement.
-   Approval status notifications.

### User stories, tasks and acceptance criteria

#### US3.1 --- Configure opening hours

**User story:** As a resource manager, I want to configure laboratory
opening hours so that bookings are restricted to operating periods.

**Tasks** - Design opening-hours configuration. - Define operating days
and times. - Store opening-hour policies. - Integrate validation with
reservation processing.

**Acceptance criteria** - Authorized managers can configure operating
days and hours. - Bookings outside permitted hours are rejected. -
Invalid time configurations are rejected. - Updated policies apply to
subsequent requests. - Validation is performed on the backend.

#### US3.2 --- Configure booking quotas and duration limits

**User story:** As a resource manager, I want to configure booking
quotas and duration limits so that resource usage is controlled fairly.

**Tasks** - Create quota configuration. - Configure maximum reservation
duration. - Configure limits per user or applicable group. - Store and
validate quota rules.

**Acceptance criteria** - Managers can configure quotas and maximum
durations. - Users cannot exceed applicable quotas. - Reservations
exceeding duration limits are rejected. - Validation occurs before
reservation confirmation.

#### US3.3 --- Configure access restrictions

**User story:** As a resource manager, I want to configure user access
restrictions so that only authorized users can reserve restricted
resources.

**Tasks** - Define supported roles and groups. - Associate access rules
with resources. - Implement backend permission checks. - Display
appropriate restriction messages.

**Acceptance criteria** - Managers can restrict selected resources. -
Unauthorized users cannot reserve restricted resources. - Authorized
users can proceed subject to other policies. - Access checks are
enforced on the backend.

#### US3.4 --- Configure maintenance periods

**User story:** As a resource manager, I want to configure maintenance
periods so that resources cannot be reserved when unavailable for
maintenance.

**Tasks** - Create maintenance scheduling interface. - Select affected
resources or facilities. - Configure maintenance start and end times. -
Integrate maintenance checks with availability. - Identify existing
reservations affected by new maintenance periods.

**Acceptance criteria** - Managers can define maintenance periods. - New
reservations overlapping maintenance are rejected. - Affected resources
appear unavailable. - Existing bookings affected by new maintenance are
identified for appropriate handling.

#### US3.5 --- Configure approval requirements

**User story:** As a resource manager, I want to configure approval
requirements so that selected reservations require authorization.

**Tasks** - Create approval-rule configuration. - Associate rules with
resources or booking conditions. - Apply rules during reservation
creation. - Implement pending approval status. - Display approval status
to users.

**Acceptance criteria** - Managers can configure which requests require
approval. - Matching requests enter pending status. - Pending requests
are not represented as confirmed bookings. - Users are informed when
approval is required.

#### US3.6 --- Approve or reject reservation requests

**User story:** As a resource manager, I want to approve or reject
reservation requests so that booking decisions follow institutional
rules.

**Tasks** - Create pending-request dashboard. - Display user, resource,
date, time and quantity. - Implement approve and reject actions. -
Record manager decisions and timestamps. - Trigger approval update
notifications.

**Acceptance criteria** - Authorized managers can view pending
requests. - Managers can approve or reject requests. - Only authorized
managers can make decisions. - Reservation status is updated
correctly. - Users receive approval or rejection updates. - Availability
and applicable policies are revalidated before approval.

#### US3.7 --- Enforce booking policies

**User story:** As a resource manager, I want the system to enforce
configured booking policies so that users cannot bypass institutional
restrictions.

**Tasks** - Implement centralized policy validation. - Validate opening
hours. - Validate quotas and durations. - Validate access
restrictions. - Validate maintenance periods. - Validate approval
requirements. - Integrate checks with reservation creation and approval.

**Acceptance criteria** - Every applicable request undergoes policy
validation. - Violating requests are rejected or sent for approval
according to configuration. - Policy enforcement occurs on the
backend. - Users receive understandable explanations. - Policy changes
apply to subsequent requests.

------------------------------------------------------------------------

# 8. Epic E4 --- Inventory & Equipment Lifecycle Management

**Goal:** Track reusable equipment checkout and return, consumable
issuance, available quantities and maintenance status.

### Features

-   Inventory quantity tracking.
-   Reusable equipment checkout.
-   Reusable equipment return.
-   Consumable requests and issuance.
-   Stock availability validation.
-   Prevention of negative stock.
-   Equipment maintenance status.
-   Inventory transaction history.
-   Synchronization with reservation availability.

### User stories, tasks and acceptance criteria

#### US4.1 --- View inventory quantities

**User story:** As a resource manager, I want to view inventory
quantities so that I can monitor available resources.

**Tasks** - Design inventory dashboard. - Retrieve total and available
quantities. - Display checked-out and issued quantities. - Display
maintenance-related unavailability.

**Acceptance criteria** - Managers can view inventory quantities. -
Total, available and checked-out quantities are distinguishable. -
Inventory updates after successful transactions. - Negative quantities
are never displayed.

#### US4.2 --- Record equipment checkout

**User story:** As a lab technician, I want to record equipment checkout
so that issued equipment can be tracked.

**Tasks** - Create checkout interface. - Retrieve reservation details. -
Validate user, resource and quantity. - Record checkout date and time. -
Update inventory status and save transaction.

**Acceptance criteria** - Authorized staff can record checkout. -
Checkout references the correct user and resource. - Checkout cannot
exceed permitted quantity. - Equipment under maintenance cannot be
checked out. - Checkout transactions are recorded.

#### US4.3 --- Record equipment returns

**User story:** As a lab technician, I want to record equipment returns
so that returned equipment can be accounted for.

**Tasks** - Create return interface. - Retrieve outstanding checkout
records. - Record return date and time. - Validate returned quantity. -
Update status and available quantity. - Save return transaction.

**Acceptance criteria** - Authorized staff can record returns. - Only
equipment with an outstanding checkout can be returned. - Return
quantity cannot exceed outstanding checkout quantity. - Successful
returns update inventory. - Equipment requiring maintenance does not
automatically become available.

#### US4.4 --- Request and issue consumables

**User story:** As a student, I want to request consumable components so
that I can obtain materials required for laboratory activities.

**Tasks** - Create consumable request interface. - Display available
stock. - Capture requested quantity. - Validate stock. - Implement
issuance and update inventory. - Record issuance details.

**Acceptance criteria** - Users can request available consumables. -
Requested quantities must be positive. - Requests exceeding available
stock are rejected. - Successful issuance reduces stock correctly. -
Issuance records identify user, resource and quantity. - Negative stock
is prevented.

#### US4.5 --- Prevent inventory over-issuance

**User story:** As a resource manager, I want the system to prevent
stock over-issuance so that inventory quantities never become negative.

**Tasks** - Implement quantity validation. - Implement transaction-safe
stock updates. - Handle concurrent issuance requests. - Validate
checkout and return operations. - Handle insufficient-stock errors.

**Acceptance criteria** - Inventory quantities never become negative. -
Concurrent issuance cannot exceed available stock. - Invalid
transactions do not update inventory. - Successful transactions update
quantities consistently. - Failed transactions return appropriate
errors.

#### US4.6 --- Track equipment maintenance status

**User story:** As a lab technician, I want to update equipment
maintenance status so that unavailable equipment cannot be reserved or
issued.

**Tasks** - Create maintenance-status interface. - Define supported
equipment statuses. - Implement status updates. - Integrate status with
reservation and checkout validation. - Record status changes.

**Acceptance criteria** - Authorized staff can update maintenance
status. - Equipment under maintenance cannot be reserved or checked
out. - Equipment becomes available only when its status permits. -
Status changes are recorded.

#### US4.7 --- View inventory transaction history

**User story:** As a resource manager, I want to view inventory
transaction history so that equipment and consumable movements can be
tracked.

**Tasks** - Record checkout, return and consumable issuance
transactions. - Store user, resource, quantity and transaction date. -
Create transaction history interface. - Implement transaction filtering.

**Acceptance criteria** - Successful inventory transactions are
recorded. - Managers can view transaction history. - Each transaction
identifies resource, quantity, user and date. - Transaction types are
distinguishable. - Historical records remain available for auditing.

------------------------------------------------------------------------

# 9. Epic E5 --- Accessibility & Resource Analytics

**Goal:** Help users identify facilities with suitable accessibility
features and provide resource utilization reports.

### Features

-   Facility accessibility records.
-   Step-free entry information.
-   Adjustable workstation information.
-   Additional accessibility attributes.
-   Unknown or unrecorded information handling.
-   Accessibility filters.
-   Accessible search and booking workflows.
-   WCAG 2.2 Level AA evaluation.
-   Keyboard and screen reader testing.
-   Accessibility evaluation documentation.
-   Basic resource utilization reports.

### User stories, tasks and acceptance criteria

#### US5.1 --- Record facility accessibility information

**User story:** As a resource manager, I want to record accessibility
information for laboratories and rooms so that users can identify
suitable facilities.

**Tasks** - Create accessibility information fields. - Record step-free
entry. - Record adjustable workstation availability. - Support
additional accessibility details. - Associate records with facilities. -
Support unknown or unrecorded values.

**Acceptance criteria** - Managers can record facility accessibility
information. - Step-free entry and adjustable workstation attributes are
supported. - Information is associated with the correct facility. -
Unrecorded information is displayed as unknown. - Unknown is not treated
as confirmed accessible or inaccessible.

#### US5.2 --- Filter facilities by accessibility

**User story:** As a user, I want to filter facilities by accessibility
features so that I can find facilities matching my requirements.

**Tasks** - Create accessibility filters. - Implement step-free entry
filtering. - Implement adjustable workstation filtering. - Retrieve
accessibility records. - Display matching facilities. - Handle unknown
information correctly.

**Acceptance criteria** - Users can filter facilities by recorded
accessibility attributes. - Results match selected filters. - Unknown
values are distinguishable from yes and no. - Accessibility filters work
with normal catalogue filters. - Users can view facility accessibility
details.

#### US5.3 --- Evaluate search workflow accessibility

**User story:** As a tester, I want to evaluate the resource search
workflow against WCAG 2.2 Level AA so that accessibility issues can be
identified.

**Tasks** - Review search interface against WCAG 2.2 Level AA. - Test
keyboard-only navigation. - Check focus visibility and order. - Check
labels and instructions. - Test screen reader interaction. - Record
defects and findings.

**Acceptance criteria** - Search workflow is evaluated against WCAG 2.2
Level AA. - Keyboard navigation is tested. - Screen reader interaction
is tested. - Issues and known limitations are documented.

#### US5.4 --- Evaluate reservation workflow accessibility

**User story:** As a tester, I want to evaluate the reservation workflow
against WCAG 2.2 Level AA so that users can complete bookings
accessibly.

**Tasks** - Review booking form. - Test keyboard navigation. - Test date
and time selection. - Check labels and validation messages. - Test
screen reader announcements. - Record findings and limitations.

**Acceptance criteria** - Booking workflow is evaluated against WCAG 2.2
Level AA. - Keyboard navigation is tested. - Screen reader interaction
is tested. - Errors and booking statuses are communicated accessibly. -
Findings and limitations are documented.

#### US5.5 --- Document accessibility evaluation results

**User story:** As a tester, I want to document accessibility evaluation
results and testing environments so that the evaluation is reproducible.

**Tasks** - Prepare accessibility evaluation report. - Record screen
reader and version. - Record browser and version. - Record device and
operating system. - Document test procedures, results and limitations.

**Acceptance criteria** - Report identifies screen reader, browser and
device used. - Search and booking workflows are covered. - Results and
known limitations are documented.

#### US5.6 --- Generate resource utilization reports

**User story:** As a resource manager, I want to view resource
utilization reports so that I can understand how institutional resources
are being used.

**Tasks** - Retrieve reservation records. - Calculate booking frequency
and utilization. - Display resource-wise utilization. - Implement
date-range filtering. - Generate basic reports.

**Acceptance criteria** - Managers can view basic resource utilization
reports. - Reports use actual reservation records. - Users can select a
reporting period. - Utilization is distinguishable across resources.

------------------------------------------------------------------------

# 10. Epic E6 --- AI-Powered Resource Assistant

**Classification:** Additional enhancement, not mandatory MVP scope.

**Goal:** Simplify resource discovery and provide conversational
assistance for availability, locations and booking procedures.

### Features

-   Natural-language resource search.
-   Resource recommendations.
-   Availability enquiries.
-   Laboratory location assistance.
-   Resource specification explanations.
-   Booking policy explanations.
-   Alternative resource suggestions.
-   Guided reservation assistance.
-   Integration with catalogue and reservation APIs.

### User stories, tasks and acceptance criteria

#### US6.1 --- Ask the AI assistant about resources

**User story:** As a student, I want to ask the AI assistant questions
about resources so that I can find laboratory equipment using natural
language.

**Tasks** - Create chat interface. - Accept natural-language queries. -
Identify user intent. - Integrate with catalogue API. - Retrieve
matching resource information. - Generate responses from retrieved data.

**Acceptance criteria** - Users can ask resource-related questions. -
Responses use registered catalogue information. - The assistant does not
invent resources. - No-match queries receive a clear response.

#### US6.2 --- Recommend suitable resources

**User story:** As a student, I want the AI assistant to recommend
suitable resources so that I can identify equipment matching my
requirements.

**Tasks** - Collect user requirements. - Retrieve matching catalogue
records. - Compare specifications. - Rank and display recommendations. -
Link to resource details.

**Acceptance criteria** - Recommendations are based on registered
resources. - Recommendations match relevant requirements. - Resource
details and locations are displayed. - Unverified availability is not
claimed.

#### US6.3 --- Ask about resource availability

**User story:** As a student, I want to ask about resource availability
so that I can identify suitable reservation periods.

**Tasks** - Integrate reservation availability API. - Accept resource
and date/time queries. - Retrieve backend availability. - Display
available and unavailable periods. - Handle incomplete queries.

**Acceptance criteria** - Availability comes from the authoritative
reservation platform. - The assistant does not invent availability. -
Missing query information is requested. - Actual reservations use the
normal booking workflow.

#### US6.4 --- Explain booking policies

**User story:** As a student, I want the AI assistant to explain booking
policies so that I can understand institutional reservation rules.

**Tasks** - Retrieve configured policies. - Process policy questions. -
Explain hours, quotas, access and maintenance restrictions. - Explain
approval requirements.

**Acceptance criteria** - Explanations use configured platform
information. - Responses do not contradict actual rules. - Approval
requirements are communicated clearly. - Prohibited bookings are not
described as permitted.

#### US6.5 --- Suggest alternative resources

**User story:** As a student, I want the AI assistant to suggest
alternative resources so that I can find other suitable options when my
preferred resource is unavailable.

**Tasks** - Identify unavailable requested resources. - Search similar
catalogue entries. - Compare specifications. - Retrieve alternative
availability. - Display alternatives and locations.

**Acceptance criteria** - Alternatives come from registered catalogue
records. - Alternatives match relevant requirements. - Availability is
checked through the reservation platform. - Available and unavailable
alternatives are distinguished.

#### US6.6 --- Guide users through reservations

**User story:** As a student, I want the AI assistant to guide me
through reservation details so that I can complete the normal booking
workflow more easily.

**Tasks** - Collect resource selection. - Collect date and time. -
Collect quantity where applicable. - Check required details. - Direct
users to the existing reservation form. - Display booking instructions.

**Acceptance criteria** - The assistant guides users through required
booking details. - It does not bypass authentication or access
restrictions. - Actual booking uses the existing reservation workflow. -
Backend performs final availability and policy checks. - The assistant
reports success only after platform confirmation.

------------------------------------------------------------------------

# 11. Complete Problem Statement Coverage

  -----------------------------------------------------------------------
  Official requirement    Epic                    Stories
  ----------------------- ----------------------- -----------------------
  Centralized catalogue   E1                      US1.1--US1.6

  Multiple facilities and E1                      US1.1--US1.5
  laboratories                                    

  Rooms, equipment,       E1                      US1.2
  reusable components and                         
  consumables                                     

  Specifications and      E1                      US1.2, US1.5
  photographs                                     

  Quantities and          E1, E2, E4              US1.2, US1.5,
  availability                                    US2.1--US2.4,
                                                  US4.1--US4.5

  Laboratory locations    E1                      US1.1--US1.5

  Search and filtering    E1                      US1.3, US1.4

  Time-based room         E2                      US2.3
  reservations                                    

  Time-based equipment    E2                      US2.2
  reservations                                    

  Conflict and concurrent E2                      US2.4
  booking prevention                              

  Quantity-based booking  E2                      US2.2, US2.4
  protection                                      

  Booking cancellation    E2                      US2.5

  Opening hours           E3                      US3.1

  Booking quotas and      E3                      US3.2
  duration                                        

  Access restrictions     E3                      US3.3

  Maintenance periods     E3                      US3.4

  Approval requirements   E3                      US3.5, US3.6
  and workflows                                   

  Policy enforcement      E3                      US3.7

  Equipment checkout and  E4                      US4.2, US4.3
  return                                          

  Consumable issuance     E4                      US4.4

  Available quantities    E4                      US4.1, US4.5
  and no negative stock                           

  Maintenance status      E4                      US4.6

  Inventory history       E4                      US4.7

  Personal iCalendar      E2                      US2.7
  feeds                                           

  Resource-specific       E2                      US2.7
  iCalendar feeds                                 

  Booking confirmations   E2                      US2.8
  and reminders                                   

  Approval updates        E3                      US3.6

  Utilization reports     E5                      US5.6

  Accessibility records   E5                      US5.1, US5.2
  and filters                                     

  Step-free entry and     E5                      US5.1, US5.2
  adjustable workstations                         

  Unknown accessibility   E5                      US5.1, US5.2
  information                                     

  WCAG 2.2 Level AA       E5                      US5.3, US5.4
  evaluation                                      

  Keyboard and screen     E5                      US5.3, US5.4
  reader testing                                  

  Testing environment and E5                      US5.5
  limitations                                     
  documentation                                   
  -----------------------------------------------------------------------

**Coverage:** All mandatory problem statement and MVP requirements are
allocated to E1--E5.

------------------------------------------------------------------------

# 12. Cross-Cutting Quality Requirements

These requirements apply across epics and are not separate functional
epics.

  -----------------------------------------------------------------------
  Area                                Requirement
  ----------------------------------- -----------------------------------
  Security                            Restrict protected operations to
                                      authorized users.

  Role-based access                   Enforce permissions according to
                                      user roles.

  Data integrity                      Maintain consistent resource,
                                      booking and inventory records.

  Concurrency                         Prevent overbooking and negative
                                      inventory during simultaneous
                                      requests.

  Auditability                        Record important actions with user,
                                      date, time and action details.

  Reliability                         Do not silently lose successful
                                      transactions.

  Performance                         Agree on measurable targets for
                                      search and common workflows.

  Interoperability                    Support iCalendar-compatible feeds.

  Accessibility                       Evaluate search and booking against
                                      WCAG 2.2 Level AA.

  Usability                           Provide understandable errors,
                                      instructions and booking statuses.

  Maintainability                     Keep code modular, documented and
                                      testable.
  -----------------------------------------------------------------------

## System-wide constraints

-   The reservation platform is the authoritative source of resource
    availability.
-   Booking and inventory validation must be enforced on the backend.
-   Concurrent requests must be handled safely.
-   Reusable equipment and consumables use different inventory
    workflows.
-   Pending reservations are not confirmed bookings.
-   Unknown accessibility information must not be treated as
    unavailable.
-   AI must use existing catalogue, reservation and policy services.
-   Procurement, payment processing and automated hardware monitoring
    are out of scope.

------------------------------------------------------------------------

# 13. Epic Dependencies

  -----------------------------------------------------------------------
  Dependency                          Reason
  ----------------------------------- -----------------------------------
  E1 → E2                             Resources must exist before they
                                      can be reserved.

  E1 → E3                             Policies must be associated with
                                      registered resources.

  E1 → E4                             Inventory transactions require
                                      registered resources.

  E3 → E2                             Reservation requests must follow
                                      configured policies.

  E4 → E2                             Inventory and maintenance status
                                      affect availability.

  E2 → E5                             Utilization reports use reservation
                                      records.

  E1 → E5                             Accessibility records are
                                      associated with facilities.

  E1, E2, E3 → E6                     AI uses catalogue, availability and
                                      policy information.
  -----------------------------------------------------------------------

Authentication, authorization, data integrity and auditability apply
across all epics.

------------------------------------------------------------------------

# 14. Exceptions and Scenarios to Test

  -----------------------------------------------------------------------
  Area                    Scenario                Expected behaviour
  ----------------------- ----------------------- -----------------------
  Catalogue               Duplicate resource      Detect or flag
                          registration            duplicate records.

  Catalogue               Facility deactivation   Prevent inappropriate
                                                  new reservations.

  Reservation             Simultaneous room       Prevent overlapping
                          booking                 confirmed bookings.

  Reservation             Concurrent equipment    Do not exceed available
                          requests                capacity.

  Reservation             Resource enters         Prevent conflicting new
                          maintenance             bookings.

  Reservation             Database failure        Do not report booking
                                                  success.

  Approval                Resource unavailable    Revalidate before
                          before approval         approval.

  Approval                Two managers process    Prevent conflicting
                          one request             decisions.

  Inventory               Concurrent consumable   Prevent negative stock.
                          issuance                

  Inventory               Damaged equipment       Keep unavailable until
                          return                  cleared.

  Calendar                Reservation             Update relevant
                          cancellation            calendar feeds.

  Notifications           Delivery failure        Preserve booking state
                                                  and handle failure.

  Accessibility           Information not         Display unknown.
                          recorded                

  AI                      No matching resource    Clearly communicate no
                                                  match.

  AI                      Availability service    Do not guess
                          unavailable             availability.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 15. Out-of-Scope Items

The following are not required by the supplied problem statement:

-   Procurement management.
-   Payment processing.
-   Automated hardware monitoring.
-   Physical laboratory infrastructure upgrades.
-   Automated purchasing of consumables.
-   Autonomous AI approval or policy decisions.

------------------------------------------------------------------------

# 16. Suggested Definition of Done

A user story is complete when:

1.  All acceptance criteria are satisfied.
2.  Required frontend and backend functionality is implemented.
3.  Input validation and error handling are implemented.
4.  Relevant unit tests pass.
5.  Relevant integration tests pass.
6.  Security and authorization checks are verified.
7.  No unresolved critical defects remain.
8.  Code is reviewed and committed.
9.  Documentation is updated.
10. The feature works in the integrated application.
11. OpenProject story and task statuses are updated.

------------------------------------------------------------------------

# 17. Sprint 0 Decisions and Discussion Points

Sprint 0 is intended to establish and refine the backlog. The following
decisions should be discussed before implementation.

## Functional decisions

-   Final resource categories and mandatory fields.
-   User roles and permissions.
-   Booking quota period and scope.
-   Reservation cancellation restrictions.
-   Approval conditions and approver roles.
-   Whether pending requests hold resource capacity.
-   Whether consumable issuance requires approval.
-   Equipment maintenance statuses.
-   Calendar feed privacy.
-   Accessibility attributes to be recorded.

## Technical decisions

-   Final frontend and backend architecture.
-   Database schema and relationships.
-   API naming and response conventions.
-   Authentication and authorization approach.
-   Concurrency strategy for reservations.
-   Transaction strategy for inventory.
-   Notification delivery mechanism.
-   Calendar feed security.
-   AI integration approach.

## Testing decisions

-   Unit and integration test coverage.
-   Concurrent booking test scenarios.
-   Concurrent inventory test scenarios.
-   Accessibility testing environment.
-   Performance acceptance targets.
-   Defect severity classification.
-   Definition of Done approval.

## Scope decisions

-   Confirm E1--E5 as mandatory MVP.
-   Keep E6 as an additional enhancement.
-   Defer optional enhancements until mandatory requirements are
    satisfied.
-   Finalize sprint scope after estimation and dependency review.

------------------------------------------------------------------------

# 18. Potential Future Enhancements

These are optional and should not displace MVP requirements.

  -----------------------------------------------------------------------
  Epic                                Potential enhancement
  ----------------------------------- -----------------------------------
  E1                                  Resource favourites and resource
                                      comparison

  E2                                  Waiting list, group booking and QR
                                      booking pass

  E3                                  Reusable policy templates, policy
                                      simulator and policy version
                                      history

  E4                                  QR equipment identification,
                                      low-stock alerts, overdue alerts
                                      and damage reporting

  E5                                  Utilization heatmaps and saved
                                      accessibility preferences

  E6                                  Personalized recommendations and
                                      advanced conversational
                                      interactions
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 19. Sprint 0 Summary

  Item                           Final count
  ---------------------------- -------------
  Total epics                              6
  Mandatory MVP epics                      5
  Additional AI epic                       1
  Mandatory MVP user stories              34
  Additional AI user stories               6
  Total user stories                      40

**Finalized epics:**

1.  Resource Catalogue & Discovery.
2.  Reservation & Calendar Management.
3.  Booking Policy & Approval Management.
4.  Inventory & Equipment Lifecycle Management.
5.  Accessibility & Resource Analytics.
6.  AI-Powered Resource Assistant.

The first five epics collectively cover the mandatory requirements of
the Shared Resource Reservation and Laboratory Inventory Platform. The
sixth epic is an optional enhancement that uses the existing platform
services and does not replace their authority.

**Sprint 0 deliverable:** An agreed product backlog with epics, user
stories, tasks, acceptance criteria, dependencies, scope boundaries and
open questions ready for prioritization and estimation in OpenProject.

------------------------------------------------------------------------

**Document status:** Draft for team discussion and mentor review.\
**Repository:** `labsphere`\
**Project:** LabSphere
