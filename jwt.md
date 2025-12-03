# JWT Security Model

My doubts:
- Why signature cannot be modified and resigned by attacker.
- What exactly is inside header, payload, signature.

My explanation:
JWT has three parts separated by dots. Header tells algorithm. Payload holds claims. Signature proves no tampering. If attacker changes payload signature breaks and backend rejects it.
