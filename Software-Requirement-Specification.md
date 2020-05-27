The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL
      NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED",
      "MAY", and "OPTIONAL" in this document are to be interpreted as
      described in BCP 14 [RFC2119] [RFC8174] when, and only when, they
      appear in all capitals, as shown here.

# Too Sick to Work
A system which users can request for a day off with.

### Operating Environment
Linux, MongoDB

### Software Features
1. Users MUST be recognized by software as supervisor or not when login.
11. The Software MUST have a superuser.
2. Users MUST be able to request personal, sick, annual, official, marriage, funeral, maternity, paternity, menstruation and compensatory leave.
3. Users MUST be able to specify date and time for their leave request. Each leave MUST be at least one hour.
12. Users MUST request leaves prior to the intended leave. How long in advance the request must be made depends on the type of leaves.
4. Users MUST be able to check their own leave request history.
5. Supervisor users MUST be able to approve or reject others' leave requests with approval list.
6. Supervisor users MUST be able to check every users' leave request history.
7. Users MUST NOT request leave on holidays.
8. Users MUST NOT request leave beyond quota.
9. Users MUST edit or delete leave requests if there's a mistake and need to be approved.
10. Users MUST NOT edit or delete leave request during leave.

---

### Design Constraints
- Data volume is based on database storage.

### Assumptions
- Linux, MongoDB, node.js is free.

### Performance
- Single http method SHOULD be done in subsecond.

### Data Safety
- Data MUST NOT be lost after server shut down.

### Security
1. Users MUST be authenticated and API MUST be authorized according to user permissions.
2. Password MUST NOT be in plain text while in transfer.
