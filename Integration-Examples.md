 Integration Examples

This page provides practical examples showing how to integrate with the **ECZ Stratos Kafka Sovereign Shield** API.  
These examples demonstrate real‑world usage patterns for authentication, liveness verification, session validation, and quarantine handling.

All examples use simple, language‑agnostic JSON structures to ensure compatibility with any client environment.

# 🧩 1) Requesting a Liveness Challenge

### Purpose  
Start the authentication flow by requesting a biometric liveness challenge.

### Example Request
POST /api/v1/liveness/challenge
{
  "device_id": "HW-98AF-22C1",
  "session_id": "a1b2c3d4e5"
}

### Example Response
{
  "challenge_id": "CH-5521",
  "challenge_type": "blink",
  "expires_in": 8
}

### Client Behavior  
- Display challenge to user  
- Capture biometric response  
- Send response to verification endpoint  

# 🧩 2) Verifying Liveness

### Purpose  
Submit the user’s biometric response to complete liveness verification.

### Example Request
POST /api/v1/liveness/verify
{
  "challenge_id": "CH-5521",
  "response_data": "encoded_biometric_blob",
  "device_id": "HW-98AF-22C1",
  "session_id": "a1b2c3d4e5"
}

### Example Success Response
{
  "liveness": "verified",
  "confidence": 0.992
}

### Example Failure Response
{
  "liveness": "failed",
  "reason": "biometric_mismatch"
}
# 🧩 3) Validating a Session Before API Access

### Purpose  
Ensure the session is valid before allowing access to protected resources.

### Example Request
GET /api/v1/quarantine/status/a1b2c3d4e5

### Example Response (Active)
{
  "session_id": "a1b2c3d4e5",
  "state": "active"
}

### Example Response (Quarantined)
{
  "session_id": "a1b2c3d4e5",
  "state": "quarantined",
  "reason": "proxy_detection"
}

### Client Behavior  
- If active → allow access  
- If quarantined → block access and notify user  


# 🧩 4) Handling Quarantine Events

### Purpose  
React to quarantine triggers in real time.

### Example Quarantine Event (Kafka)
{
  "event": "quarantine",
  "session_id": "a1b2c3d4e5",
  "reason": "hardware_mismatch",
  "timestamp": 1710001123
}

### Client Behavior  
- Immediately invalidate local session  
- Log out user  
- Display security warning  


# 🧩 5) Revoking a Session (Admin or Automated)

### Purpose  
Manually revoke a compromised or suspicious session.

### Example Request
POST /api/v1/quarantine/trigger
{
  "session_id": "a1b2c3d4e5",
  "reason": "manual_revocation"
}

### Example Response
{
  "status": "quarantined",
  "propagated_via_kafka": true
}
# 🧩 6) Full Authentication Flow (Step‑By‑Step)

### 1) Request liveness challenge  
→ Receive challenge ID

### 2) Capture biometric response  
→ Encode and send to verification endpoint

### 3) Verify liveness  
→ Receive "verified" or "failed"

### 4) Validate session state  
→ Ensure session is not quarantined

### 5) Access protected API  
→ Only allowed if all checks pass


# 📌 Summary

These examples demonstrate how to:

- Request and verify liveness  
- Validate session integrity  
- Detect quarantine states  
- Handle revocation events  
- Integrate Sovereign Shield into any client application  

This page ensures developers can adopt the system quickly and securely.


# 📎 Next Steps

You can now add:

- Changelog  
- Deployment Hardening  
