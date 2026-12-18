# Architecture — CaptureMoments

## 1. High-level architecture

```text
Browser (Client / Photographer / Admin)
                 |
              Flask
     (Blueprints, auth, validation)
                 |
       Application / Domain Services
          /                 \
 DynamoDB Repository     Notification Service
       |                       |
 DynamoDB Local / AWS       Console / Amazon SNS

Python structured logging → local stdout/file → future CloudWatch Logs
```

## 2. Application layers
- **Presentation:** Jinja templates, static CSS/JS, Flask Blueprints.
- **Application services:** authentication, photographer discovery, availability, booking lifecycle, administration.
- **Persistence:** repository interfaces and a boto3 DynamoDB implementation. Local development points to DynamoDB Local.
- **Notifications:** interface with console and SNS implementations selected by configuration.
- **Observability:** structured logs with request IDs and domain event context; future CloudWatch Agent/Logs integration.

Routes should orchestrate services and responses only. AWS SDK calls belong in infrastructure adapters.

## 3. Suggested DynamoDB data model
Use separate tables initially for clarity and fast delivery. Table names are environment-prefixed (for example, `capture_moments_dev_users`).

### Users
- Partition key: `user_id` (string)
- GSI: `email-index` with `email` as partition key (normalized unique email lookup)
- Attributes: `name`, `email`, `password_hash`, `role`, `status`, timestamps.

### Photographers
- Partition key: `photographer_id` (string)
- GSI: `owner-index` with `owner_user_id` as partition key
- GSI: `browse-index` with `status` as partition key and `location_sort` as sort key (support active listing browse/filter patterns)
- Attributes: biography, location, specialties, experience, price, portfolio, status.

### Availability
- Partition key: `photographer_id` (string)
- Sort key: `slot_start` (UTC ISO-8601 string)
- Attributes: `slot_end`, `status`, optional `booking_id`.

### Bookings
- Partition key: `booking_id` (string)
- GSI: `client-index` with `client_id` as partition key and `created_at` as sort key
- GSI: `photographer-index` with `photographer_id` as partition key and `slot_start` as sort key
- Attributes: client/photographer IDs, slot, event details, price snapshot, status, timestamps, history.

### Booking concurrency rule
A slot is claimed with a conditional update from `AVAILABLE` to `HELD`/`BOOKED`; create the booking record in a DynamoDB transaction. The condition must fail if another request has already claimed the slot. Release a hold on failed booking creation where applicable. Do not rely on a prior availability read as a concurrency guarantee. If the UI permits arbitrary time ranges rather than predefined slots, enforce overlap checks with a clearly documented slot/locking strategy.

## 4. Booking data flow
1. Client requests available slots for a photographer.
2. Flask queries the Availability repository for future `AVAILABLE` slots.
3. Client submits a booking request.
4. Booking service validates ownership, slot, date, event data, and price snapshot.
5. Persistence layer conditionally claims the slot and writes the booking atomically.
6. Booking service emits `booking.requested`.
7. Notification adapter logs locally or publishes to configured SNS topic.
8. Photographer accepts/rejects; service validates transition, updates booking/slot, and emits corresponding event.

## 5. AWS security and monitoring (documented, not provisioned now)
- Future EC2 runtime uses an instance profile/role, not access keys in `.env`.
- Runtime IAM policy grants only required DynamoDB actions on the named tables and indexes, plus `sns:Publish` on the single notification topic.
- CloudWatch Logs receives structured application logs; monitor EC2 CPU, status checks, request/error counts, and booking failures.
- SNS email endpoints must confirm their subscription before receiving notifications.

## 6. Local mode
Docker Compose runs DynamoDB Local. The same boto3 repository uses an endpoint override for local mode. Notification mode defaults to console. Tests use isolated fixtures and moto or a local DynamoDB service. Local mode must not require AWS account credentials or create AWS resources.
