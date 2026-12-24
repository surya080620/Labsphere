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

**Module mapping:** Module 3 --- Reservation Management (Mandatory MVP + 2 Selected Additional Features)\
**Contributor:** Hemachandra Pinjala (`@hemu1196`) --- Test Engineer\
**Implementation status:** Planned capabilities for Sprint 0 backlog preparation (not yet implemented)

**Goal:** Enable conflict-free, time-based reservations of laboratory rooms and reusable equipment while enforcing institutional booking policies, preventing overbooking under concurrent requests, and serving as the authoritative source of resource availability.

### Features

-   Reservation calendar displaying available, booked and unavailable time slots (including resource-specific calendar views).
-   Time-based reservations for laboratory rooms.
-   Time-based reservations for reusable equipment.
-   Quantity-based equipment reservations.
-   Conflict-free room reservations.
-   Concurrent booking protection to prevent overbooking and over-capacity allocations.
-   Server-side availability validation against the authoritative reservation platform.
-   Validation against applicable institutional booking policies (configured under E3).
-   Reservation cancellation and automatic capacity restoration.
-   Personal reservation status tracking and history.
-   Personal iCalendar-compatible subscription feeds.
-   Resource-specific iCalendar-compatible subscription feeds.
-   Booking confirmations and reminders.

### User stories, tasks and acceptance criteria

#### US2.1 --- View resource availability and reservation calendar

**User story:** As a student, I want to view resource-specific reservation calendars showing available, booked and unavailable time slots, so that I can select an appropriate reservation period.

**Tasks**

-   Design the resource-specific reservation calendar interface with date and time selection.
-   Implement backend availability query endpoints returning authoritative slot data.
-   Display available, booked and unavailable time slots clearly for a selected resource.
-   Incorporate confirmed reservations, configured operating hours and maintenance periods into displayed availability.
-   Handle deactivated resources and empty or invalid date-range selections gracefully.

**Acceptance criteria**

-   Users can view a reservation calendar for a selected room or reusable equipment item across a chosen date or range.
-   Available, booked and unavailable time slots are visually and semantically distinguishable.
-   Existing confirmed reservations, operating hours and maintenance periods are accurately reflected.
-   Pending requests are not falsely presented as confirmed bookings.
-   Displayed availability is retrieved from the authoritative reservation platform backend.

#### US2.2 --- Reserve reusable equipment by quantity

**User story:** As a student, I want to reserve reusable equipment by specifying the required time window and quantity, so that I can secure the exact units needed for my laboratory activity.

**Tasks**

-   Design the equipment reservation form capturing resource, date, start time, end time and requested quantity.
-   Validate date/time ranges, positive integer quantities and reusable-resource eligibility.
-   Integrate backend booking-policy validation (opening hours, quotas, duration, access restrictions, maintenance periods and approval rules from E3).
-   Implement transaction-safe equipment reservation creation with unique booking reference generation.
-   Return clear confirmation, pending-approval or rejection responses with booking status.

**Acceptance criteria**

-   Users can request eligible reusable equipment for a valid future time window and positive quantity.
-   Requests with invalid time ranges, non-positive quantities or quantities exceeding available capacity are rejected.
-   Overlapping confirmed reservations cannot collectively exceed the resource's available quantity.
-   Applicable institutional booking policies are validated on the backend before confirmation or approval routing.
-   Successful requests are persisted with the authenticated user, resource, time window, quantity, unique booking reference and status.

#### US2.3 --- Reserve laboratory rooms

**User story:** As a student or faculty member, I want to reserve an available laboratory room for a specific time period, so that I can conduct academic or research activities without scheduling conflicts.

**Tasks**

-   Design the room reservation form showing eligible rooms and selected time slots.
-   Capture room selection, date, start time and end time.
-   Validate room eligibility, active status, slot availability and applicable booking policies from E3.
-   Implement conflict-free room reservation persistence with unique booking reference generation.
-   Route requests requiring authorization into pending-approval status instead of confirming immediately.

**Acceptance criteria**

-   Authorized users can reserve eligible, available laboratory rooms for valid time windows.
-   Start time must precede end time and fall within permitted operating hours.
-   Conflicting confirmed reservations for the same room and overlapping period are rejected.
-   Applicable access restrictions, quotas, duration limits and maintenance periods are enforced on the backend.
-   When approval is required by policy, the request is saved with pending status rather than confirmed status and the user receives a booking reference.

#### US2.4 --- Prevent booking conflicts and concurrent overbooking

**User story:** As a resource manager, I want the system to prevent conflicting room bookings and over-capacity equipment reservations under concurrent requests, so that shared resources are never overbooked.

**Tasks**

-   Implement server-side availability revalidation immediately prior to committing a reservation.
-   Wrap reservation creation inside database transactions with appropriate isolation.
-   Apply database-level concurrency control to serialize conflicting room and equipment bookings.
-   Check overlapping intervals for exclusive room reservations.
-   Aggregate committed quantities across overlapping intervals for quantity-based equipment reservations.
-   Map concurrency and conflict failures to clear, user-readable error responses without partial writes.

**Acceptance criteria**

-   Two simultaneous requests for overlapping time slots on the same room cannot both be confirmed.
-   Concurrent equipment reservation requests cannot exceed the total available quantity for any overlapping interval.
-   Availability is always revalidated on the backend inside the booking transaction.
-   Failed or rejected requests do not reduce available capacity or leave partial records.
-   Database state remains consistent after concurrent booking attempts and database errors.

#### US2.5 --- Cancel reservations and restore capacity

**User story:** As a user, I want to cancel my eligible reservations, so that reserved rooms or equipment capacity are promptly restored for other users.

**Tasks**

-   Expose cancellation actions on eligible entries in the personal reservation view.
-   Implement backend cancellation endpoint verifying authenticated user ownership and cancellation policy rules.
-   Transition reservation status to cancelled within a database transaction while recording cancellation timestamp and actor.
-   Ensure cancelled reservations no longer consume room slot availability or equipment quantity capacity.
-   Update relevant calendar feeds and trigger cancellation notifications.

**Acceptance criteria**

-   Authenticated users can cancel their own eligible reservations.
-   Unauthorized users cannot cancel another user's reservation.
-   Cancellations violating configured cancellation restrictions are rejected with a clear message.
-   Cancelled reservations immediately stop blocking room or equipment capacity in availability queries and calendars.
-   The cancellation event is persisted for tracking and auditability.

#### US2.6 --- View personal reservation status and history

**User story:** As a user, I want to view my personal reservations along with their current statuses and history, so that I can track pending, approved, rejected and cancelled bookings in one place.

**Tasks**

-   Create the personal reservation status and history view for the authenticated user.
-   Implement backend query endpoints scoped strictly to the authenticated user with pagination and filtering.
-   Display booking reference, resource, laboratory location, date, time, quantity (where applicable) and current status.
-   Implement filters by status and date range.
-   Enforce authorization so users cannot access other users' private reservation records.

**Acceptance criteria**

-   Authenticated users can view their current and past reservations.
-   Each entry displays booking reference, resource, location, date, time, quantity (if applicable) and status.
-   Pending, approved, rejected and cancelled statuses are clearly distinguishable.
-   Users can filter their reservations by date range and status.
-   Private reservation details are protected against unauthorized access by other users.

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

### Additional Feature 1: Group & Multi-Resource Booking

**Classification:** Selected additional enhancement for Module 3 (planned capability; not yet implemented).

Allow students and project teams to reserve multiple laboratory rooms and reusable equipment items across different laboratories through a single group reservation request.

**Included capabilities**

-   Multiple resource selection across one or more laboratories in a single request.
-   Required equipment quantities specified per selected reusable-equipment item.
-   Unique group reservation reference linking all individual resource allocations under one parent request.
-   Project team member association identifying the collaborating members covered by the booking.
-   Availability and institutional booking-policy validation performed for every selected resource.
-   Atomic all-or-nothing reservation confirmation across all requested resources.
-   Full transaction rollback when the complete reservation cannot be fulfilled, ensuring no partial bookings are saved.

**Benefits**

-   Reduces repetitive individual reservation requests for multi-resource sessions.
-   Supports collaborative academic and team-based project work.
-   Enables coordinated cross-laboratory resource scheduling.
-   Demonstrates transactional database engineering and scalable reservation workflows.

#### US2.9 --- Submit group and multi-resource reservation

**User story:** As a student or project team member, I want to reserve multiple rooms and reusable equipment items across different laboratories in a single group reservation request, so that our team can coordinate collaborative academic activities without submitting separate, potentially conflicting bookings.

**Tasks**

-   Design the multi-resource group booking form supporting selection of rooms and equipment with quantities and project team members.
-   Define request/response DTOs and relational persistence mapping a parent group reservation reference to individual child resource allocations.
-   Validate team member identities, active resource eligibility, valid time windows and positive equipment quantities.
-   Acquire database locks in a deterministic resource-ID order to prevent deadlocks during concurrent multi-resource booking requests.
-   Execute availability and E3 booking-policy validation for every requested resource inside a single transactional boundary.
-   Roll back the entire transaction when any single resource fails availability, conflict or policy checks, and return details identifying the failing resource(s).
-   Write JUnit/Mockito unit tests and PostgreSQL integration tests covering all-or-nothing confirmation and rollback under concurrent conflicts.

**Acceptance criteria**

-   Users can select multiple rooms and/or reusable equipment items spanning different laboratories in one submission.
-   Each equipment item requires a valid positive quantity; rooms enforce exclusive conflict-free scheduling.
-   Project team members can be associated with the group reservation record.
-   Every accepted group booking receives a unique parent group reservation reference linking all child allocations.
-   Availability and applicable institutional policies (opening hours, quotas, duration, access restrictions, maintenance periods and approval requirements) are validated for every selected resource.
-   If every selected resource passes validation, all allocations are persisted atomically (all-or-nothing) with the appropriate confirmed or pending-approval status.
-   If any selected resource is unavailable, conflicts with an existing booking or violates policy, the entire transaction is rolled back and zero partial allocations are persisted.
-   Error responses clearly identify which resource(s) prevented the group reservation from succeeding.

### Additional Feature 2: Smart Waiting List

**Classification:** Selected additional enhancement for Module 3 (planned capability; not yet implemented).

Allow students to join a persistent waiting list when their required laboratory room or reusable equipment resources are unavailable for the desired time window.

**Included capabilities**

-   Join and withdraw from waiting lists for unavailable resources and time windows.
-   Persistent first-come, first-served (FCFS) queue maintained among eligible users.
-   Duplicate waiting list entry prevention for the same user, resource and overlapping request window.
-   Capacity release detection automatically triggered after reservation cancellation (or equivalent release).
-   Time-limited reservation offers issued to the next eligible waitlisted user.
-   Temporary capacity holds reserving the released capacity during the active offer window.
-   Automatic progression to the next eligible user when an offer expires or is rejected.
-   Final availability and institutional booking-policy validation before converting an accepted offer into a reservation.

**Benefits**

-   Improves overall utilization of shared laboratory rooms and equipment.
-   Reduces repeated manual availability checks by students.
-   Provides fair, predictable and transparent resource allocation.
-   Supports automated demand management across multiple laboratories.

#### US2.10 --- Join and manage waiting list entry

**User story:** As a student, I want to join or withdraw from a waiting list when my required resource or time slot is unavailable, so that I can be fairly considered if capacity is released without repeatedly checking availability.

**Tasks**

-   Design waiting list join, status-tracking and withdrawal controls for unavailable reservation slots.
-   Define persistent waiting list entities storing user, resource, requested time window, required quantity, eligibility status, queue timestamp and entry status.
-   Enforce backend eligibility and basic policy checks when joining the queue.
-   Add database-level uniqueness/validation logic to prevent duplicate active waiting list entries by the same user for the same resource and time window.
-   Implement withdrawal endpoint updating entry status while preserving queue order for remaining eligible users.
-   Write JUnit/Mockito unit tests and integration tests for FCFS ordering, duplicate prevention and withdrawal.

**Acceptance criteria**

-   Students can join a waiting list when a required eligible resource or quantity is unavailable for the requested window.
-   Waitlisted entries are persisted in a first-come, first-served queue order that survives application restarts.
-   Duplicate active waiting list entries for the same user, resource and matching time window are prevented on the backend.
-   Users can view their active waiting list entries and current status, and withdraw prior to offer acceptance.
-   Withdrawing removes the user from active queue progression without affecting other users' queue order.

#### US2.11 --- Receive and respond to waiting list reservation offer

**User story:** As a waitlisted student, I want to receive a time-limited reservation offer when capacity becomes available and accept or decline it, so that I can confirm the booking fairly before the slot is offered to the next eligible user.

**Tasks**

-   Hook cancellation transactions to detect released room or equipment capacity and locate matching waiting list queues.
-   Create time-limited offer records and temporary capacity holds atomically inside a database transaction so held capacity cannot be double-booked.
-   Implement accept and reject endpoints verifying authenticated user ownership, offer status and expiration timestamp.
-   Revalidate final resource availability and applicable E3 booking policies before converting an accepted offer into a confirmed or pending-approval reservation.
-   Implement a scheduled expiration job to release expired temporary holds and automatically advance the queue to the next eligible user idempotently.
-   Write unit, integration and concurrent race-condition tests covering simultaneous offer acceptance, expiration and regular booking requests.

**Acceptance criteria**

-   When a reservation is cancelled and capacity becomes available, the next eligible waitlisted user in FCFS order receives a time-limited reservation offer.
-   A temporary capacity hold prevents competing bookings from claiming the offered capacity while the offer remains active.
-   Accepting an active offer triggers final backend availability and booking-policy validation before creating the reservation (or pending-approval request if required by policy).
-   Declining an offer or allowing it to expire releases the temporary hold and automatically progresses the queue to the next eligible user.
-   Expired offers cannot be accepted, and concurrent accept/expire events cannot result in duplicate or over-capacity reservations.

### Technical and Scalability Considerations (Module 3 --- Planned Architecture)

The following technical choices describe **planned capabilities** for Module 3 (Epic E2) and are not yet implemented:

-   **Backend platform:** Java and Spring Boot providing REST APIs and centralized reservation services.
-   **Database:** PostgreSQL acting as the authoritative relational store for reservations, group allocations, waiting list queues and temporary holds.
-   **Persistence layer:** Spring Data JPA and Hibernate for relational mapping, repository queries and declarative transaction boundaries.
-   **Database-level concurrency control:** Pessimistic locking (or equivalent PostgreSQL-enforced concurrency guarantees), deterministic lock ordering across multi-resource group requests to prevent deadlocks, and uniqueness constraints to prevent duplicate active waiting list entries.
-   **Transactional reservation management:** Atomic database transactions for single reservations, all-or-nothing group reservations, cancellations with capacity release, and waiting list offer conversions.
-   **Persistent waiting list queues:** Durable database-backed FCFS queues indexed by resource, time window, status and creation timestamp to remain consistent across restarts and handle multi-laboratory demand.
-   **Scheduled offer expiration:** Periodic scheduled background job that idempotently expires elapsed temporary holds and promotes the next eligible waitlisted user without blocking normal reservation traffic.
-   **Role-based authorization:** Backend RBAC checks ensuring only authorized users can create, view, cancel or respond to their own reservations and waiting list offers.
-   **Modular architecture:** Clear controller, service and repository boundaries inside a single modular Spring Boot application without unnecessary microservices.
-   **Planned testing strategy:** JUnit and Mockito for unit testing business logic and policy integration; Spring Boot integration tests against PostgreSQL; concurrent reservation tests verifying zero double-booking, all-or-nothing group rollback, and safe offer acceptance/expiration.

**Authoritative source and scope boundaries:**

-   The reservation platform remains the authoritative source of resource availability across all calendar, booking and waiting list workflows.
-   Module 3 excludes AI functionality, unnecessary microservices, payment processing, procurement management and automated hardware monitoring.

------------------------------------------------------------------------

# 7. Epic E3 --- Booking Policy & Approval Management

**Module mapping:** Module 4 --- Resource Manager Dashboard (Mandatory MVP)\
**Contributor:** Hemachandra Pinjala (`@hemu1196`) --- Test Engineer\
**Implementation status:** Planned capabilities for Sprint 0 backlog preparation (not yet implemented)

**Goal:** Provide a centralized resource manager dashboard allowing authorized managers to configure institutional booking policies, manage resource-specific approval workflows, track pending, approved and rejected requests, and enforce policies consistently during both reservation creation and approval.

### Features

-   Centralized resource manager dashboard.
-   Configurable opening and closing hours.
-   Configurable booking quotas.
-   Reservation duration restrictions.
-   Maintenance period configuration.
-   Role-based access restrictions.
-   Resource-specific approval requirements.
-   Reservation approval and rejection workflows.
-   Pending, approved and rejected request tracking.
-   Booking policy validation during reservation and approval.
-   Approval status notifications.

### User stories, tasks and acceptance criteria

#### US3.1 --- Configure opening and closing hours

**User story:** As a resource manager, I want to configure laboratory opening and closing hours, so that reservations are restricted to permitted operating periods.

**Tasks**

-   Design the opening and closing hours configuration interface inside the resource manager dashboard.
-   Define policy fields for operating days, opening time and closing time per laboratory or facility.
-   Implement backend configuration APIs and PostgreSQL persistence with Spring Data JPA.
-   Validate time ranges (opening time before closing time, valid operating days) and enforce role-based authorization.
-   Expose configured operating hours to the shared booking-policy validator used by E2.

**Acceptance criteria**

-   Only authorized resource managers can create or update opening and closing hours.
-   Invalid time configurations (such as closing time earlier than or equal to opening time) are rejected.
-   Reservations requested outside configured operating hours are rejected by backend validation.
-   Updated opening and closing hours apply to subsequent reservation and approval validations.

#### US3.2 --- Configure booking quotas and reservation duration restrictions

**User story:** As a resource manager, I want to configure booking quotas and reservation duration restrictions, so that shared laboratory resources are allocated fairly.

**Tasks**

-   Create quota and duration configuration controls in the resource manager dashboard.
-   Define policy parameters for maximum active or periodic booking quotas and minimum/maximum reservation duration limits.
-   Support scoping rules per resource, user role or applicable academic group.
-   Persist and validate positive numeric thresholds on the backend.
-   Integrate quota and duration checks with centralized reservation and approval policy validation.

**Acceptance criteria**

-   Authorized managers can configure booking quotas and reservation duration restrictions.
-   Negative, zero or invalid quota and duration thresholds are rejected.
-   Users cannot exceed configured booking quotas through new reservations.
-   Reservations shorter or longer than configured duration restrictions are rejected on the backend.
-   Updated policy limits take effect for subsequent reservation and approval checks.

#### US3.3 --- Configure role-based access restrictions

**User story:** As a resource manager, I want to configure role-based access restrictions for laboratory resources, so that only authorized user roles can reserve restricted rooms or equipment.

**Tasks**

-   Define supported institutional roles and role-based access policy entities.
-   Provide dashboard controls associating permitted roles with specific rooms or reusable equipment.
-   Enforce role-based authorization on all policy configuration and reservation endpoints.
-   Return understandable restriction messages when unauthorized users attempt to reserve restricted resources.

**Acceptance criteria**

-   Authorized managers can configure which user roles may reserve selected resources.
-   Unauthorized users are blocked on the backend from reserving restricted resources.
-   Authorized users can proceed subject to all other applicable policies and availability.
-   Non-manager roles cannot modify role-based access restrictions.

#### US3.4 --- Configure maintenance periods

**User story:** As a resource manager, I want to configure scheduled maintenance periods for laboratories and resources, so that unavailable resources cannot be reserved during maintenance windows.

**Tasks**

-   Create the maintenance period scheduling interface in the resource manager dashboard.
-   Allow selecting affected facilities, rooms or reusable equipment and configuring start and end timestamps.
-   Persist maintenance windows and expose them to E2 availability calendars and policy validation (coordinating with E4 equipment maintenance status without duplicating checkout/return workflows).
-   Flag existing confirmed or pending reservations that overlap a newly added maintenance period for manager review.

**Acceptance criteria**

-   Authorized managers can define, update and remove maintenance periods with valid start and end timestamps.
-   New reservations overlapping an active maintenance period are rejected on the backend.
-   Affected rooms and equipment appear unavailable in reservation calendars for the maintenance window.
-   Existing bookings impacted by a newly scheduled maintenance window are clearly identified for appropriate handling.

#### US3.5 --- Configure resource-specific approval requirements

**User story:** As a resource manager, I want to configure resource-specific approval requirements, so that designated rooms or equipment require manager authorization before becoming confirmed bookings.

**Tasks**

-   Create approval-rule configuration controls scoped to individual resources or laboratories.
-   Persist approval requirement flags and applicable conditions in PostgreSQL.
-   Integrate approval-rule checks into reservation creation so matching requests enter pending-approval status.
-   Expose clear indicators showing whether a resource requires approval before booking confirmation.

**Acceptance criteria**

-   Authorized managers can enable, update or disable approval requirements for specific resources.
-   Requests for resources requiring approval are saved with pending status rather than confirmed status.
-   Pending requests are clearly distinguished from confirmed bookings.
-   Users are informed when their request requires manager approval.

#### US3.6 --- Manage reservation approval and rejection workflows

**User story:** As a resource manager, I want to approve or reject pending reservation requests with full policy and availability revalidation, so that booking decisions comply with institutional rules and prevent conflicts.

**Tasks**

-   Implement approve and reject workflow actions displaying requester, resource, laboratory, date, time, quantity (where applicable) and optional decision notes.
-   Enforce role-based authorization so only authorized resource managers can decide requests.
-   Revalidate resource availability and all applicable booking policies inside a database transaction immediately before confirming an approval.
-   Apply database-level concurrency control to prevent two managers from issuing conflicting decisions on the same request.
-   Record decision actor, timestamp, resulting status and decision reason for auditability.
-   Trigger approval or rejection status notifications without failing the decision transaction if delivery fails.

**Acceptance criteria**

-   Authorized managers can approve or reject eligible pending reservation requests.
-   Unauthorized users cannot approve or reject requests.
-   Resource availability and applicable booking policies are revalidated on the backend prior to approval.
-   If a conflict or policy violation arises before approval, the approval is blocked with an informative message.
-   Concurrent approval or rejection actions on the same request cannot produce conflicting final states.
-   Decision details (actor, timestamp and status) are recorded and users are notified of the outcome.

#### US3.7 --- Enforce booking policies during reservation and approval

**User story:** As a resource manager, I want the system to enforce configured booking policies consistently during both reservation creation and approval, so that institutional restrictions cannot be bypassed.

**Tasks**

-   Implement a centralized backend policy-validation service invoked by both E2 reservation submission (single, group and waiting list offer acceptance) and E3 approval workflows.
-   Validate opening and closing hours, booking quotas, duration restrictions, role-based access restrictions, maintenance periods and resource-specific approval requirements.
-   Return structured, user-readable policy violation explanations for frontend display.
-   Add unit and integration tests covering individual and combined policy violations.

**Acceptance criteria**

-   Every applicable reservation request and approval decision executes centralized backend policy validation.
-   Policy-violating requests are rejected or routed to pending approval according to configured rules.
-   Frontend validation cannot be bypassed to submit invalid reservations or approvals directly through the API.
-   Users receive understandable explanations identifying which policy condition was not met.
-   Changes to configured policies apply consistently to subsequent reservation and approval validations.

#### US3.8 --- View centralized dashboard and track request statuses

**User story:** As a resource manager, I want to view a centralized dashboard tracking pending, approved and rejected reservation requests, so that I can monitor institutional demand and act on outstanding approvals efficiently.

**Tasks**

-   Design the centralized resource manager dashboard summarizing pending, approved and rejected request counts and lists.
-   Implement backend query endpoints with pagination, sorting and filters by status (pending, approved, rejected), resource, laboratory and date range.
-   Enforce role-based authorization restricting dashboard access to authorized resource managers and administrators.
-   Link pending requests directly to approval/rejection workflow actions and display decision metadata for processed requests.

**Acceptance criteria**

-   Only authorized resource managers and administrators can access the dashboard.
-   Pending, approved and rejected reservation requests are accurately displayed and clearly distinguishable.
-   Managers can filter tracked requests by status, resource, laboratory and date range.
-   Request counts and statuses update accurately after each approval or rejection decision.

### Pending Additional Features

Additional Module 4 features (beyond the mandatory MVP scope above) are **currently pending team discussion and finalization**. No unapproved enhancements are committed to Module 4 at this stage.

### Technical and Verification Considerations (Module 4 --- Planned Architecture)

The following technical choices describe **planned capabilities** for Module 4 (Epic E3) and are not yet implemented:

-   **Backend platform:** Java and Spring Boot providing modular policy configuration, approval workflow and dashboard APIs (no unnecessary microservices).
-   **Database and persistence:** PostgreSQL with Spring Data JPA and Hibernate storing policy rules, maintenance windows, approval states and decision audit records.
-   **Role-based authorization:** Strict backend RBAC restricting policy management, dashboard access and approval decisions to authorized resource managers.
-   **Transactional concurrency control:** Database transactions and concurrency protection preventing conflicting simultaneous approval/rejection decisions and double-booking during approval confirmation.
-   **Centralized policy engine:** Single modular validation service shared by reservation submission and manager approval workflows to keep the reservation platform authoritative.
-   **Planned testing strategy:** JUnit and Mockito unit tests for policy rules and approval transitions; Spring Boot integration tests with PostgreSQL; concurrent approval and policy-revalidation test cases.
-   **Scope boundaries:** Excludes AI functionality, unnecessary microservices, payment processing, procurement management and automated hardware monitoring. Does not duplicate E4 checkout/return or consumable issuance lifecycle operations.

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

  Centralized dashboard   E3                      US3.8
  and request status                              
  tracking                                        

  Policy enforcement      E3                      US3.7

  Group & multi-resource  E2 (additional          US2.9
  booking                 enhancement)            

  Smart waiting list      E2 (additional          US2.10, US2.11
                          enhancement)            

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

  Group booking           One resource fails in   Roll back entire
                          multi-resource request  transaction with zero
                                                  partial bookings.

  Waiting list            Duplicate active entry  Prevent duplicate
                          submitted               queued entries for the
                                                  same request window.

  Waiting list            Offer expires or is     Release temporary hold
                          rejected                and advance to the next
                                                  eligible user in FCFS
                                                  order.

  Waiting list            Concurrent offer accept Prevent overbooking and
                          and expiration          duplicate reservation
                                                  creation.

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

  E2                                  QR booking pass (waiting list and
                                      group booking promoted to selected
                                      E2 additional enhancements)

  E3                                  Reusable policy templates, policy
                                      simulator and policy version
                                      history (pending team discussion
                                      and finalization)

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
  Mandatory MVP user stories              35
  Additional E2 enhancement stories        3
  Additional AI user stories               6
  Total user stories                      44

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
