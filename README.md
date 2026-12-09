## Implementation and attribution

This project implements reliable file transfer over UDP using a sliding window, cumulative acknowledgements, retransmission, RTT estimation, and congestion control.

The course-provided `sender.java` starter supplied file preparation, packet construction, UDP socket operations, ACK parsing, event-format helpers, and the sender’s thread lifecycle. My contribution is the transport state machine in these methods:

- `sendStep`
- `fillWindow`
- `handleAck`
- `handleAdvancingAck`
- `handleDuplicateAck`
- `handleTimeout`
- `applyAckCredits`
- `updateRtt`

The course also provided `receiver.java`, `proxy.java`, and `test-transfer.sh` as supporting tools. They are not my implementation. The assignment deliverable is the completed `sender.java`; any provided support files included here are attributed for reproducibility.
