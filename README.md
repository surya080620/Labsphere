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

**Module mapping:** Module 3 --- Reservation Management (Mandatory MVP + 3 Selected Additional Features)\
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

### Selected additional features

-   Group & Multi-Resource Booking (`US2.9`) --- reserve multiple rooms and reusable equipment items across laboratories in one atomic request with a shared group reference, reducing repetitive requests and supporting collaborative academic projects.
-   Smart Waiting List (`US2.10`--`US2.11`) --- persistent queue (FIFO by default; E3 priority only in enabled pools) with duplicate prevention, time-limited offers, temporary holds and automatic progression, improving utilization and reducing repeated availability checks.
-   Recurring Reservations (`US2.12`--`US2.13`) --- finite daily, weekly and monthly series with preview, cumulative quota and policy checks, atomic series creation, unique series identifier, individual or future occurrence cancellation, and historical record preservation.

### User stories, tasks and acceptance criteria

#### E2.1 — Resource Availability Calendar
**User story US2.1 — View resource availability**

As a student, I want to view resource availability so that I can select an appropriate reservation period.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design the availability calendar**

**Acceptance criteria:**
- Users can select a registered resource and date.
- Available, booked and unavailable periods are distinguishable.
- Calendar controls are keyboard accessible.

**Task 2: Implement date and time selection**

**Acceptance criteria:**
- Start and end times are validated.
- Invalid date ranges are rejected.
- Selected period is sent to the backend.

**Task 3: Retrieve authoritative availability**

**Acceptance criteria:**
- Availability is retrieved from reservation records.
- Existing bookings and maintenance periods are included.
- Unavailable inventory capacity is accounted for.

**Task 4: Display availability and quantities**

**Acceptance criteria:**
- Room availability is shown for selected periods.
- Reusable equipment remaining quantity is displayed.
- Missing data is not presented as available.

**Task 5: Refresh and verify calendar results**

**Acceptance criteria:**
- Changing dates refreshes results.
- Failed retrieval displays an error.
- Final booking availability is revalidated on the backend.

#### E2.2 — Reusable Equipment Reservation
**User story US2.2 — Reserve reusable equipment**

As a student, I want to reserve reusable equipment so that I can use it during my required time period.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design equipment booking form**

**Acceptance criteria:**
- Resource, date, start time, end time and quantity can be entered.
- Required fields are identified.
- Only reusable equipment is selectable.

**Task 2: Validate booking inputs**

**Acceptance criteria:**
- Quantity must be a positive integer.
- Start precedes end.
- Invalid or past booking periods are rejected.

**Task 3: Validate capacity and policies**

**Acceptance criteria:**
- Requested quantity cannot exceed eligible capacity.
- Overlapping reservations are counted.
- Access, hours, quota and maintenance rules are enforced.

**Task 4: Implement reservation creation**

**Acceptance criteria:**
- Request is associated with the authenticated user and resource.
- Capacity is revalidated at commit.
- Approval-required requests remain pending.
- Failed transactions leave no partial booking.

**Task 5: Display booking outcome**

**Acceptance criteria:**
- Successful requests receive a unique reference and status.
- Confirmed and pending states are distinguishable.
- Conflicts return understandable messages.

#### E2.3 — Laboratory Room Reservation
**User story US2.3 — Reserve laboratory rooms**

As a student or faculty member, I want to reserve a laboratory room so that I can conduct academic or research activities.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design room reservation interface**

**Acceptance criteria:**
- Users can select a registered room.
- Date and start/end time can be entered.
- Required fields are labelled.

**Task 2: Retrieve eligible rooms**

**Acceptance criteria:**
- Rooms are retrieved from authoritative records.
- Inactive rooms cannot be booked.
- Availability reflects existing reservations and maintenance.

**Task 3: Validate room requests**

**Acceptance criteria:**
- Start and end times are valid.
- Opening hours and access restrictions are enforced.
- Overlapping confirmed bookings are prevented.

**Task 4: Create room reservation**

**Acceptance criteria:**
- Booking is linked to the correct user and room.
- Availability is revalidated in the transaction.
- Configured approval requirements are applied.

**Task 5: Display reservation outcome**

**Acceptance criteria:**
- Successful requests have a reference and status.
- Pending is not shown as confirmed.
- Failed requests display a meaningful error.

#### E2.4 — Booking Conflict and Concurrency Control
**User story US2.4 — Prevent booking conflicts**

As a resource manager, I want the system to prevent conflicting and over-capacity concurrent reservations so that resources are not overbooked.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Implement centralized availability validation**

**Acceptance criteria:**
- Every booking uses backend validation.
- Existing capacity holds and confirmed bookings are considered.
- Stale calendar data cannot authorize booking.

**Task 2: Validate room overlaps**

**Acceptance criteria:**
- Overlapping confirmed bookings for one room cannot both succeed.
- Adjacent non-overlapping slots are allowed when policies permit.
- Maintenance conflicts are rejected.

**Task 3: Validate equipment capacity**

**Acceptance criteria:**
- Aggregate overlapping quantities are checked.
- Requested quantity is positive.
- Capacity cannot exceed eligible stock.

**Task 4: Implement transaction and concurrency controls**

**Acceptance criteria:**
- Simultaneous room requests cannot both confirm overlapping slots.
- Concurrent equipment requests cannot overbook.
- Failed transactions roll back all capacity changes.

**Task 5: Verify conflict handling**

**Acceptance criteria:**
- Concurrent integration tests cover rooms and equipment.
- Failed requests receive meaningful errors.
- Database records remain consistent after failures.

#### E2.5 — Reservation Cancellation
**User story US2.5 — Cancel reservations**

As a user, I want to cancel eligible reservations so that resources can be made available to others.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Display cancellable bookings**

**Acceptance criteria:**
- Users see their own eligible reservations.
- Booking references and statuses are visible.
- Ineligible bookings do not offer cancellation.

**Task 2: Validate cancellation permissions**

**Acceptance criteria:**
- Ownership is checked on the backend.
- Configured cancellation restrictions are enforced.
- Unauthorized requests are rejected.

**Task 3: Implement cancellation transaction**

**Acceptance criteria:**
- Eligible booking status changes to cancelled.
- Capacity held by the booking is released once.
- Repeated cancellation cannot release capacity twice.

**Task 4: Synchronize calendars and notifications**

**Acceptance criteria:**
- Cancelled bookings no longer block availability.
- Relevant feeds reflect cancellation.
- Cancellation notifications are generated without changing booking state on delivery failure.

**Task 5: Record and verify cancellation**

**Acceptance criteria:**
- Actor, booking and timestamp are recorded.
- Historical records remain accessible.
- Failed transactions leave the original state unchanged.

#### E2.6 — Personal Reservation History
**User story US2.6 — View reservation history**

As a user, I want to view my reservation history so that I can track my bookings.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design reservation history interface**

**Acceptance criteria:**
- Users can access their own booking history.
- Each entry has a booking reference.
- Empty history is handled clearly.

**Task 2: Retrieve authenticated user records**

**Acceptance criteria:**
- Records are retrieved for the current user.
- Unauthorized access is rejected.
- Retrieval failures are communicated.

**Task 3: Display booking details and statuses**

**Acceptance criteria:**
- Resource, location, dates and times are shown.
- Quantity is displayed where applicable.
- Pending, approved, rejected and cancelled statuses are distinguishable.

**Task 4: Implement history filters**

**Acceptance criteria:**
- Date and status filters are supported.
- Combined filters return matching records.
- Clearing filters restores the full permitted history.

**Task 5: Verify history consistency**

**Acceptance criteria:**
- Persisted booking changes appear after refresh.
- Historical records remain accessible.
- Private records are not exposed.

#### E2.7 — iCalendar Subscription Feeds
**User story US2.7 — Subscribe to reservation calendars**

As a user, I want personal and resource-specific calendar feeds so that I can view reservations in external calendar applications.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Generate iCalendar-compatible data**

**Acceptance criteria:**
- Feeds use valid iCalendar format.
- Events contain stable identifiers and correct times.
- Confirmed bookings are represented accurately.

**Task 2: Implement personal calendar feeds**

**Acceptance criteria:**
- Authenticated users can obtain their own feed.
- Only permitted personal records are included.
- Feed access is protected.

**Task 3: Implement resource calendar feeds**

**Acceptance criteria:**
- Authorized users can access resource-specific feeds.
- Events correspond to the selected resource.
- Private booking information is not exposed.

**Task 4: Synchronize reservation updates**

**Acceptance criteria:**
- New confirmed bookings appear in feeds.
- Cancellation and approved changes are reflected.
- Pending requests are not misrepresented as confirmed.

**Task 5: Verify interoperability and security**

**Acceptance criteria:**
- Feeds can be imported or subscribed to in compatible calendar clients.
- Unauthorized requests are denied.
- Feed errors do not corrupt booking records.

#### E2.8 — Booking Notifications and Reminders
**User story US2.8 — Receive booking notifications**

As a user, I want booking confirmations and reminders so that I remain informed about my reservations.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Implement booking confirmation notifications**

**Acceptance criteria:**
- Confirmed bookings trigger a confirmation.
- Message includes resource, time and reference.
- Pending requests are not described as confirmed.

**Task 2: Schedule upcoming booking reminders**

**Acceptance criteria:**
- Reminders use configured timing.
- Cancelled bookings do not receive upcoming reminders.
- Duplicate scheduled execution does not send unintended duplicates.

**Task 3: Implement cancellation notifications**

**Acceptance criteria:**
- Successful cancellation triggers an update.
- Message identifies the affected booking.
- Failed cancellations do not trigger success messages.

**Task 4: Integrate notification delivery**

**Acceptance criteria:**
- Email or in-app delivery is supported.
- Messages reach the intended user.
- Delivery status is recorded.

**Task 5: Handle notification failures**

**Acceptance criteria:**
- Delivery failure is recorded.
- Booking state remains unchanged by delivery failure.
- Retries do not create duplicate reservations.

#### E2.9 — Group & Multi-Resource Booking
**User story US2.9 — Group & Multi-Resource Booking**

As a student or faculty member leading a project team, I want to reserve multiple rooms or reusable equipment items in a single group request so that my team can coordinate its laboratory activities without submitting separate bookings.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Design group booking interface**

**Acceptance criteria:**
- A registered team leader can select team members and multiple resources.
- Time periods and quantities can be entered.
- Duplicate entries are rejected or consolidated consistently.

**Task 2: Validate group membership and policies**

**Acceptance criteria:**
- Member identities are valid.
- Each resource is checked for eligibility.
- Group membership cannot bypass quotas or access restrictions.

**Task 3: Validate combined availability**

**Acceptance criteria:**
- All resource requests are checked for conflicts.
- Aggregate equipment quantity is validated.
- Cross-laboratory resources can be included.

**Task 4: Create group booking atomically**

**Acceptance criteria:**
- Linked requests share a unique group reference.
- A failed request leaves no partial records or unintended holds.
- Approval-required groups stay pending until all approvals and final validation succeed.

**Task 5: Display group status and verify integration**

**Acceptance criteria:**
- Authorized users can view group and component statuses.
- Confirmed bookings appear in calendars and notifications.
- Concurrent and rollback tests prevent partial confirmation or overbooking.

#### E2.10 — Smart Waiting List Management
**User story US2.10 — Join and manage a smart waiting list**

As a user, I want to join or leave a waiting list for an unavailable resource so that I can be considered when my required slot becomes available.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Design waiting list interface**

**Acceptance criteria:**
- Eligible users can join for unavailable rooms or equipment.
- Resource, requested period and quantity are captured.
- Users can view their own entries.

**Task 2: Validate and persist entries**

**Acceptance criteria:**
- Future time and quantity are valid.
- Authenticated user and submission timestamp are stored.
- Duplicate active identical entries are rejected.

**Task 3: Implement queue ordering**

**Acceptance criteria:**
- Eligible entries follow FIFO by default.
- Configured E3 priority applies only in enabled pools.
- Equal ranks use submission time and stable ID.

**Task 4: Implement withdrawal and eligibility checks**

**Acceptance criteria:**
- Users can withdraw their own active entries.
- Unauthorized changes are rejected.
- Withdrawn, expired and ineligible entries are excluded.

**Task 5: Integrate capacity release events**

**Acceptance criteria:**
- Cancellation or capacity release triggers queue evaluation.
- Joining does not consume capacity or confirm a booking.
- Duplicate events do not create duplicate entries.

#### E2.11 — Waiting List Offers and Expiration
**User story US2.11 — Receive and accept waiting list offers**

As a waitlisted user, I want to receive and accept a time-limited offer when a suitable resource becomes available so that I can book it without repeatedly checking the calendar.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Select next eligible request**

**Acceptance criteria:**
- Released capacity triggers evaluation.
- Requested quantity must fit available capacity.
- Ordering follows applicable queue rules.

**Task 2: Create time-limited offer and hold**

**Acceptance criteria:**
- Offer has a defined expiry.
- Hold is created atomically and counted in availability.
- Already issued offers are not revoked solely for a later higher priority.

**Task 3: Notify user and implement response**

**Acceptance criteria:**
- Only offered user can accept or decline.
- Offer details and expiry are displayed.
- Expired offers cannot be accepted.

**Task 4: Convert accepted offers safely**

**Acceptance criteria:**
- Eligibility and policies are revalidated.
- Approval-required requests remain pending and holds follow agreed policy.
- Repeated acceptance cannot create duplicate bookings.

**Task 5: Expire offers and verify concurrency**

**Acceptance criteria:**
- Declined or expired holds are released once.
- Next eligible entry is considered.
- Concurrent acceptance and expiration produce one valid outcome.
- Offer decisions and notifications are recorded.

#### E2.12 — Recurring Reservation Creation
**User story US2.12 — Create recurring reservations**

As a student or faculty member, I want to create recurring reservations for rooms and reusable equipment so that I can reserve resources for repeated academic and research activities without submitting separate booking requests.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Design recurring booking interface**

**Acceptance criteria:**
- Daily, weekly and monthly patterns are supported.
- Interval and end date or occurrence count are captured.
- Resource, time and quantity are selectable.

**Task 2: Generate and preview finite occurrences**

**Acceptance criteria:**
- Generated dates match the configured pattern.
- Invalid dates and unbounded series are rejected.
- Monthly edge cases follow a documented rule.
- All occurrences are previewed.

**Task 3: Validate series eligibility and capacity**

**Acceptance criteria:**
- Every occurrence is checked against hours, access and maintenance.
- Combined quota impact is validated.
- Conflicts are identified by date.
- Room and equipment capacity cannot be exceeded.

**Task 4: Create recurring series transactionally**

**Acceptance criteria:**
- Occurrences share a unique series identifier.
- Invalid occurrence or persistence failure leaves no partial series.
- Concurrent requests cannot overbook.
- Approval-required occurrences remain pending until approved.

**Task 5: Integrate calendars and verify creation**

**Acceptance criteria:**
- Confirmed occurrences appear in relevant feeds and notifications.
- Failed requests do not reduce capacity.
- Tests cover recurrence boundaries, conflicts and transaction rollback.

#### E2.13 — Recurring Reservation Management
**User story US2.13 — View and manage recurring reservations**

As a user, I want to view and manage individual occurrences and future reservations within a recurring reservation series so that I can adjust my academic schedule without affecting unrelated reservations.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Display recurring series history**

**Acceptance criteria:**
- Users can view their own series.
- Occurrences are grouped by series identifier.
- Dates, quantities and statuses are displayed.

**Task 2: Implement individual occurrence cancellation**

**Acceptance criteria:**
- An eligible occurrence can be cancelled.
- Other occurrences remain unchanged.
- Ownership and restrictions are enforced.

**Task 3: Implement future series cancellation**

**Acceptance criteria:**
- All eligible future occurrences can be cancelled.
- Completed and historical records remain unchanged.
- Ineligible occurrences are identified.

**Task 4: Restore released capacity safely**

**Acceptance criteria:**
- Cancelled occurrences release only their own held capacity.
- Repeated cancellation cannot release capacity twice.
- Failed transactions leave consistent state.

**Task 5: Synchronize updates and audit**

**Acceptance criteria:**
- Calendar feeds reflect changes.
- Cancellation notifications are generated.
- Actor and timestamp are recorded.
- Tests verify authorization and series consistency.

### Technical and Scalability Considerations (Module 3 --- Planned Architecture)

The following technical choices describe **planned capabilities** for Module 3 (Epic E2) and are not yet implemented:

-   **Backend platform:** Java and Spring Boot providing REST APIs and centralized reservation services.
-   **Database:** PostgreSQL acting as the authoritative relational store for reservations, group allocations, waiting list queues and temporary holds.
-   **Persistence layer:** Spring Data JPA and Hibernate for relational mapping, repository queries and declarative transaction boundaries.
-   **Database-level concurrency control:** Pessimistic locking (or equivalent PostgreSQL-enforced concurrency guarantees), deterministic lock ordering across multi-resource group requests to prevent deadlocks, and uniqueness constraints to prevent duplicate active waiting list entries.
-   **Transactional reservation management:** Atomic database transactions for single reservations, all-or-nothing group reservations, cancellations with capacity release, and waiting list offer conversions.
-   **Persistent waiting list queues:** Durable database-backed queues (FIFO by default; E3 priority only in explicitly enabled pools) indexed by resource, time window, status and creation timestamp to remain consistent across restarts and handle multi-laboratory demand.
-   **Scheduled offer expiration:** Periodic scheduled background job that idempotently expires elapsed temporary holds and promotes the next eligible waitlisted user without blocking normal reservation traffic.
-   **Role-based authorization:** Spring Security and backend RBAC checks ensuring only authorized users can create, view, cancel or respond to their own reservations and waiting list offers.
-   **Modular architecture:** Clear controller, service and repository boundaries inside a single modular Spring Boot application without unnecessary microservices.
-   **Recurring reservations:** Finite recurrence generation using the Java Date and Time API, unique series identifiers, atomic transaction-safe creation, cumulative quota checks and cancellation of eligible occurrences reusing existing reservation, calendar, notification and policy services.
-   **Planned testing strategy:** JUnit and Mockito for unit testing business logic and policy integration; Spring Boot integration tests against PostgreSQL; concurrent reservation tests verifying zero double-booking, all-or-nothing group rollback, and safe offer acceptance/expiration.

**Authoritative source and scope boundaries:**

-   The reservation platform remains the authoritative source of resource availability across all calendar, booking and waiting list workflows.
-   Module 3 excludes AI functionality, unnecessary microservices, payment processing, procurement management and automated hardware monitoring.

------------------------------------------------------------------------

# 7. Epic E3 --- Booking Policy & Approval Management

**Module mapping:** Module 4 --- Resource Manager Dashboard (Mandatory MVP + 1 Selected Additional Feature)\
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

### Selected additional features

-   Priority-Based Resource Allocation (`US3.9`--`US3.10`) --- configurable backend-evaluated allocation priorities for academic classes, research activities, project teams and general usage, processed deterministically within the existing approval workflow without bypassing mandatory policies or displacing confirmed bookings.

### User stories, tasks and acceptance criteria

#### E3.1 — Opening Hours Management
**User story US3.1 — Configure opening hours**

As a resource manager, I want to configure laboratory opening hours so that bookings are restricted to operating periods.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design opening-hours configuration**

**Acceptance criteria:**
- Authorized managers can select assigned resources.
- Operating days and times can be entered.
- Required fields are identified.

**Task 2: Validate operating periods**

**Acceptance criteria:**
- Invalid start/end values are rejected.
- Overlapping configuration is handled consistently.
- Closed days are represented.

**Task 3: Store opening-hours policies**

**Acceptance criteria:**
- Policies are linked to correct resource or facility.
- Saved values can be retrieved.
- Unauthorized changes are rejected.

**Task 4: Integrate backend reservation validation**

**Acceptance criteria:**
- Requests outside permitted hours are rejected.
- Updated rules apply to subsequent requests.
- Approval processing revalidates hours.

**Task 5: Verify operating-hour boundaries**

**Acceptance criteria:**
- Opening and closing boundary cases are tested.
- Closed-day bookings are rejected.
- Errors explain the violated rule.

#### E3.2 — Booking Quotas and Duration Limits
**User story US3.2 — Configure booking quotas and duration limits**

As a resource manager, I want to configure booking quotas and duration limits so that resource usage is controlled fairly.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design quota configuration**

**Acceptance criteria:**
- Managers can configure booking limits.
- Maximum duration and applicable user or group scope are supported.
- Only authorized managers can edit.

**Task 2: Validate quota and duration settings**

**Acceptance criteria:**
- Invalid or negative limits are rejected.
- Quota period is explicit.
- Configuration is stored consistently.

**Task 3: Calculate applicable usage**

**Acceptance criteria:**
- Existing eligible reservations are counted using agreed quota rules.
- Recurring occurrences and group requests are counted consistently.
- Cancelled bookings follow documented rules.

**Task 4: Enforce limits on backend**

**Acceptance criteria:**
- Requests exceeding quotas or maximum duration are rejected.
- Concurrent requests cannot bypass quotas.
- Approval revalidates limits.

**Task 5: Verify quota behavior**

**Acceptance criteria:**
- Boundary values are tested.
- Updated rules apply to subsequent requests.
- Violations return understandable errors.

#### E3.3 — Resource Access Restrictions
**User story US3.3 — Configure access restrictions**

As a resource manager, I want to configure user access restrictions so that only authorized users can reserve restricted resources.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Define supported roles and groups**

**Acceptance criteria:**
- Roles and groups use authenticated institutional records.
- Access rules identify eligible users.
- Invalid role references are rejected.

**Task 2: Design access configuration**

**Acceptance criteria:**
- Authorized managers can select assigned resources.
- Allowed roles or groups can be configured.
- Current restrictions are displayed.

**Task 3: Store resource access rules**

**Acceptance criteria:**
- Rules are linked to correct resources.
- Updates are persisted.
- Unauthorized managers cannot alter rules.

**Task 4: Enforce backend authorization**

**Acceptance criteria:**
- Unauthorized users cannot reserve restricted resources.
- Eligible users proceed subject to other policies.
- Direct API calls cannot bypass restrictions.

**Task 5: Verify access and error handling**

**Acceptance criteria:**
- Allowed and denied cases are tested.
- Denied users receive understandable messages.
- Private membership data is protected.

#### E3.4 — Maintenance Period Scheduling
**User story US3.4 — Configure maintenance periods**

As a resource manager, I want to configure maintenance periods so that resources cannot be reserved when unavailable for maintenance.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design maintenance scheduling interface**

**Acceptance criteria:**
- Authorized managers can select affected resources or facilities.
- Start and end times can be entered.
- Existing maintenance periods are visible.

**Task 2: Validate maintenance periods**

**Acceptance criteria:**
- Start precedes end.
- Invalid dates and resource identifiers are rejected.
- Unauthorized configuration is denied.

**Task 3: Store maintenance schedules**

**Acceptance criteria:**
- Periods are persisted against correct resources.
- Updated schedules are retrievable.
- Failed updates do not change availability.

**Task 4: Integrate maintenance with availability**

**Acceptance criteria:**
- New overlapping bookings are rejected.
- Affected periods appear unavailable.
- E4 equipment maintenance status is also respected.

**Task 5: Identify affected existing bookings**

**Acceptance criteria:**
- Overlapping existing reservations are identified.
- Managers receive information for appropriate handling.
- Confirmed bookings are not silently cancelled.

#### E3.5 — Approval Requirement Configuration
**User story US3.5 — Configure approval requirements**

As a resource manager, I want to configure approval requirements so that selected reservations require authorization.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design approval rule interface**

**Acceptance criteria:**
- Authorized managers can configure approval conditions.
- Resources or booking conditions can be selected.
- Current rules are displayed.

**Task 2: Validate and store approval rules**

**Acceptance criteria:**
- Invalid configurations are rejected.
- Rules are associated with correct resources.
- Unauthorized changes are prevented.

**Task 3: Evaluate approval requirements**

**Acceptance criteria:**
- Matching requests enter pending status.
- Requests without required approval proceed subject to other rules.
- Backend evaluates the configured conditions.

**Task 4: Display approval state**

**Acceptance criteria:**
- Users are informed when approval is required.
- Pending is distinguishable from confirmed.
- Relevant request details are displayed.

**Task 5: Verify approval configuration**

**Acceptance criteria:**
- Updated rules apply to subsequent requests.
- Direct API calls cannot bypass approval requirements.
- Tests cover matching and nonmatching requests.

#### E3.6 — Reservation Approval and Rejection
**User story US3.6 — Approve or reject reservation requests**

As a resource manager, I want to approve or reject reservation requests so that booking decisions follow institutional rules.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design pending request dashboard**

**Acceptance criteria:**
- Authorized managers see assigned pending requests.
- User, resource, period and quantity are displayed.
- Requests outside manager scope are excluded.

**Task 2: Implement approval and rejection actions**

**Acceptance criteria:**
- Only authorized managers can decide.
- Decision and timestamp are persisted.
- Already resolved requests cannot be decided again.

**Task 3: Revalidate before approval**

**Acceptance criteria:**
- Availability and applicable policies are rechecked.
- Insufficient capacity prevents confirmation.
- Group and recurring rules are respected where applicable.

**Task 4: Protect concurrent decisions**

**Acceptance criteria:**
- Two managers cannot produce conflicting final states.
- Approval and allocation are transaction-safe.
- Failed decisions leave records consistent.

**Task 5: Notify users and record outcomes**

**Acceptance criteria:**
- Approved and rejected statuses are displayed correctly.
- Users receive decision updates.
- Actor and decision history are recorded.

#### E3.7 — Central Booking Policy Enforcement
**User story US3.7 — Enforce booking policies**

As a resource manager, I want the system to enforce configured booking policies so that users cannot bypass institutional restrictions.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Implement centralized policy validation**

**Acceptance criteria:**
- All applicable reservation and approval paths invoke backend policy checks.
- Rules are retrieved from authoritative records.
- Frontend values do not override policies.

**Task 2: Validate hours and usage limits**

**Acceptance criteria:**
- Opening hours are enforced.
- Quota and duration limits are enforced.
- Combined request usage is checked.

**Task 3: Validate access and maintenance**

**Acceptance criteria:**
- Unauthorized users are rejected.
- Maintenance overlaps are rejected.
- Unavailable resources cannot be confirmed.

**Task 4: Apply approval and priority rules**

**Acceptance criteria:**
- Approval-required requests remain pending.
- Priority does not bypass mandatory restrictions.
- Policy changes apply to subsequent requests.

**Task 5: Verify policy outcomes**

**Acceptance criteria:**
- Violations return understandable reasons.
- Unit and integration tests cover each rule.
- Failed validation does not modify booking capacity.

#### E3.8 — Centralized Resource Manager Dashboard
**User story US3.8 — View centralized resource manager dashboard**

As a resource manager, I want a centralized dashboard showing booking policies and reservation requests for my assigned resources so that I can monitor and manage approvals efficiently.

**Classification:** Mandatory MVP
**Tasks and acceptance criteria**

**Task 1: Design manager dashboard**

**Acceptance criteria:**
- Authorized managers can access assigned laboratories and resources.
- Active policies and request summaries are displayed.
- Unauthorized scope is excluded.

**Task 2: Retrieve reservation and policy records**

**Acceptance criteria:**
- Records come from persisted data.
- User, resource, period, quantity and status are displayed.
- Missing data is handled without failure.

**Task 3: Implement status and resource filters**

**Acceptance criteria:**
- Pending, approved, rejected and cancelled statuses are distinguishable.
- Resource, date and status filters can be combined.
- Clearing filters restores permitted results.

**Task 4: Connect management actions**

**Acceptance criteria:**
- Policy controls use existing E3 services.
- Approval actions enforce authorization.
- Dashboard refreshes after persisted decisions.

**Task 5: Verify dashboard access and consistency**

**Acceptance criteria:**
- Managers cannot access other assigned scopes without permission.
- Pending requests never appear confirmed.
- Empty results and errors are communicated.

#### E3.9 — Priority Policy Configuration
**User story US3.9 — Configure resource allocation priorities**

As a resource manager, I want to configure priority-based resource allocation policies for academic classes, research activities and project teams so that limited laboratory resources can be distributed according to institutional requirements.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Design priority policy interface**

**Acceptance criteria:**
- Authorized managers can configure ranked priorities.
- Academic, research, project and general purposes are supported.
- Policies can target selected laboratories or resources.

**Task 2: Define and validate rule structure**

**Acceptance criteria:**
- Rules support roles, groups and verified booking purposes.
- Default priority is defined for unmatched eligible requests.
- Ambiguous or invalid rules are rejected.

**Task 3: Implement priority policy persistence**

**Acceptance criteria:**
- Policies are saved and retrievable.
- Manager scope is enforced.
- Changes record actor and timestamp.

**Task 4: Enforce trusted priority inputs**

**Acceptance criteria:**
- Priority is calculated on the backend.
- Users cannot set their own rank.
- Purpose eligibility is verified against authorized records or manager verification.

**Task 5: Integrate and verify policy evaluation**

**Acceptance criteria:**
- Updated policies apply to subsequent allocation decisions.
- Priority cannot override access, quota, maintenance or approvals.
- Tests cover default, invalid and unauthorized configurations.

#### E3.10 — Priority-Based Allocation of Competing Requests
**User story US3.10 — Process competing requests using configured priorities**

As a resource manager, I want the system to prioritize competing eligible reservation requests according to configured allocation policies so that scarce laboratory resources are assigned fairly and consistently.

**Classification:** Additional enhancement
**Tasks and acceptance criteria**

**Task 1: Identify competing eligible requests**

**Acceptance criteria:**
- Pending overlapping requests are retrieved for the same resource.
- Requests violating mandatory rules are excluded.
- Only requests in the defined allocation batch compete.

**Task 2: Calculate deterministic allocation order**

**Acceptance criteria:**
- Higher priority is considered first.
- Equal ranks follow submission time.
- Stable ID breaks identical timestamps.
- Computed priority and reason are visible to managers.

**Task 3: Integrate allocation with approvals**

**Acceptance criteria:**
- Priority-enabled requests remain pending until allocation review.
- Required approvals remain enforced.
- Existing confirmed bookings and active offers are not displaced.

**Task 4: Allocate capacity transactionally**

**Acceptance criteria:**
- Availability and policies are revalidated before confirmation.
- Concurrent decisions cannot overlap rooms or exceed equipment quantities.
- Failed transactions roll back.
- Unallocated requests remain unconfirmed with an appropriate status.

**Task 5: Record outcomes and verify fairness**

**Acceptance criteria:**
- Decision, rank, reason and timestamp are recorded.
- Users receive relevant updates.
- Tests cover ties, unauthorized rank changes, concurrent decisions and protected existing bookings.

### Technical and Verification Considerations (Module 4 --- Planned Architecture)

The following technical choices describe **planned capabilities** for Module 4 (Epic E3) and are not yet implemented:

-   **Backend platform:** Java and Spring Boot providing modular policy configuration, approval workflow and dashboard APIs (no unnecessary microservices).
-   **Database and persistence:** PostgreSQL with Spring Data JPA and Hibernate storing policy rules, maintenance windows, approval states and decision audit records.
-   **Role-based authorization:** Spring Security and strict backend RBAC restricting policy management, dashboard access and approval decisions to authorized resource managers.
-   **Transactional concurrency control:** Database transactions and concurrency protection preventing conflicting simultaneous approval/rejection decisions and double-booking during approval confirmation.
-   **Centralized policy engine:** Single modular validation service shared by reservation submission and manager approval workflows to keep the reservation platform authoritative.
-   **Planned testing strategy:** JUnit and Mockito unit tests for policy rules and approval transitions; Spring Boot integration tests with PostgreSQL; concurrent approval and policy-revalidation test cases.
-   **Scope boundaries:** Excludes AI functionality, unnecessary microservices, payment processing, procurement management and automated hardware monitoring. Does not duplicate E4 checkout/return or consumable issuance lifecycle operations.
-   **Priority allocation:** Priority calculation implemented in the centralized booking policy service using backend-evaluated rules, verified booking purposes, deterministic ordering (priority rank, submission timestamp, stable ID), transparent recorded decision reasons and transactional allocation reusing existing E2 reservation, calendar and notification services. Existing confirmed bookings and active waiting list offers are protected.

### Implementation decisions to confirm

Open E2 and E3 implementation decisions are tracked in Section 17 (*Sprint 0 Decisions and Discussion Points*). All capabilities described above are planned for Sprint 0 backlog preparation and are not yet implemented or tested.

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

  Recurring reservation   E2 (additional          US2.12, US2.13
  creation and management enhancement)

  Priority policy         E3 (additional          US3.9, US3.10
  configuration and       enhancement)
  resource allocation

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
allocated to E1--E5 (`US1.1`--`US1.6`, `US2.1`--`US2.8`,
`US3.1`--`US3.8`, `US4.1`--`US4.7`, `US5.1`--`US5.6`). Selected
additional enhancements are tracked separately from mandatory
requirements (`E2`: `US2.9`--`US2.13`; `E3`: `US3.9`--`US3.10`).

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

  Recurring booking       Invalid recurrence      Reject invalid dates,
                          pattern                 intervals or unbounded
                                                  series before creation.

  Recurring booking       Series exceeds          Reject series and
                          configured quotas       explain combined quota
                                                  violation.

  Recurring booking       One conflicting         Identify conflicting
                          occurrence in series    date and prevent
                                                  partial series creation.

  Recurring booking       Persistence failure     Roll back entire series
                          during series creation  with zero partial
                                                  records saved.

  Recurring booking       Concurrent recurring    Prevent room overlap and
                          reservation requests    equipment overbooking.

  Recurring booking       Individual occurrence   Cancel only the selected
                          cancellation            occurrence and restore
                                                  only its held capacity.

  Priority allocation     Different and equal     Order strictly by rank,
                          priority levels         then submission time,
                                                  then stable ID.

  Priority allocation     Unauthorized priority   Ignore client rank and
                          manipulation            reject unauthorized
                                                  priority edits.

  Priority allocation     High-priority request   Reject or block request;
                          violates mandatory      priority never bypasses
                          policy                  mandatory rules.

  Priority allocation     Priority request vs     Never displace existing
                          confirmed reservation   confirmed bookings or
                                                  active waiting list
                                                  offers.

  Priority allocation     Concurrent priority     Prevent conflicting
                          allocation decisions    allocations and roll
                                                  back failed writes.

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
-   Maximum recurring series size (E2).
-   Monthly recurrence date handling for edge cases such as the 29th--31st (E2).
-   Group booking quota accounting across team leaders and members (E2/E3).
-   Waiting list offer expiration duration (E2).
-   Pending approval capacity-hold behaviour (E2/E3).
-   Priority allocation review window (E3).
-   Scope of priority-enabled waiting lists (E2/E3).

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

  E2                                  Selected additional enhancements:
                                      Group & Multi-Resource Booking,
                                      Smart Waiting List and Recurring
                                      Reservations. Potential future
                                      enhancement: QR booking pass.

  E3                                  Selected additional enhancement:
                                      Priority-Based Resource Allocation.
                                      Potential future enhancements:
                                      Reusable policy templates, policy
                                      simulator and policy version
                                      history.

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
  Additional E2 enhancement stories        5
  Additional E3 enhancement stories        2
  Additional AI user stories               6
  Total user stories                      48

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
