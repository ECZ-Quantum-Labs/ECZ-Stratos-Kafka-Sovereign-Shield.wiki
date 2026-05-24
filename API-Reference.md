API Reference

This page documents all public API endpoints of the ECZ Stratos Kafka Sovereign Shield, including request/response schemas, security behaviors, error codes, and real‑world abuse‑scenario examples.

The API is designed around zero‑trust identity, hardware‑bound tokens, liveness verification, and Kafka‑based revocation propagation.



🔐 Authentication Model

All endpoints require:

• Hardware‑bound session token
• Liveness challenge token
• Device signature
• Server‑side TTL validation


If any signal fails → request is rejected or quarantined.



1) `/api/v1/liveness/challenge`

Method: `POST`

Purpose:

Generates a liveness challenge that the client must solve to prove biometric presence.

Request Body (JSON)

{
  "device_id": "HW-98AF-22C1",
  "session_id": "a1b2c3d4e5"
}


Successful Response (200)

{
  "challenge_id": "CH-5521",
  "challenge_type": "blink",
  "expires_in": 8
}


Security Notes

• Challenge expires in 8 seconds
• Challenge is single‑use
• Challenge is cryptographically tied to the hardware fingerprint




2) `/api/v1/liveness/verify`

Method: `POST`

Purpose:

Verifies the user’s biometric response to the challenge.

Request Body

{
  "challenge_id": "CH-5521",
  "response_data": "encoded_biometric_blob",
  "device_id": "HW-98AF-22C1",
  "session_id": "a1b2c3d4e5"
}


Successful Response (200)

{
  "liveness": "verified",
  "confidence": 0.992
}


Failure Response (403)

{
  "liveness": "failed",
  "reason": "biometric_mismatch"
}


Triggers Quarantine If:

• Response is replayed
• Response is from another device
• Response latency indicates proxy/VPN tunneling




3) `/api/v1/quarantine/trigger`

Method: `POST`

Purpose:

Manually or automatically isolate a suspicious session.

Request Body

{
  "session_id": "a1b2c3d4e5",
  "reason": "hardware_mismatch"
}


Successful Response (200)

{
  "status": "quarantined",
  "session_id": "a1b2c3d4e5",
  "propagated_via_kafka": true
}


Security Notes

• Kafka propagation ensures all nodes isolate the session
• Quarantine is instant
• Session cannot be reused even if token is valid




4) `/api/v1/quarantine/status/{session_id}`

Method: `GET`

Purpose:

Check whether a session is quarantined, active, or revoked.

Example Response

{
  "session_id": "a1b2c3d4e5",
  "state": "quarantined",
  "reason": "proxy_detection"
}




5) `/health`

Method: `GET`

Purpose:

Basic health check for load balancers and monitoring systems.

Response

{
  "status": "ok",
  "uptime": 128882,
  "kafka_connected": true
}




🧠 Security Behaviors (Advanced)

1) Hardware Mismatch → Immediate Quarantine

If a token is used from a different device than the one it was issued to.

2) Proxy/VPN Detection → Challenge Hardening

Liveness challenge becomes more strict.

3) Replay Attempt → Kafka Revocation

All nodes instantly invalidate the session.

4) High‑Volume Token Burn → Rate‑Limit + Isolation

Triggered when a client attempts > 20 tokens/min.



🚨 Abuse‑Scenario Examples

Scenario 1 — Token Replay Attack

Attacker: Replays a previously valid liveness response
System:

• Detects replay
• Revokes session
• Propagates revocation via Kafka
• Marks device fingerprint as suspicious


Scenario 2 — Proxy Station Identity Spoofing

Attacker: Uses a proxy farm to rotate IPs
System:

• Detects latency fingerprint mismatch
• Flags session
• Forces enhanced liveness
• Quarantines if mismatch persists


Scenario 3 — Hardware Swap

Attacker: Copies token to another device
System:

• Hardware fingerprint mismatch
• Immediate quarantine
• Kafka propagation




📌 Status Codes

Code	Meaning	
200	Success	
400	Invalid request	
401	Missing authentication	
403	Liveness or hardware failure	
409	Replay detected	
423	Session quarantined	
500	Internal error	




📎 Next Steps

Continue to the next Wiki page:

• Simulation Tests
• Security Model


