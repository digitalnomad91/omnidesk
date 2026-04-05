# Protocol

## 1. Goals

The protocol must support:

- peer discovery
- pairing and trust
- session establishment
- topology synchronization
- input ownership transfer
- remote window export/import
- frame streaming metadata
- telemetry and health

The protocol should be versioned from day one.

## 2. Transport channels

Use separate logical channels:

- **control**: reliable, ordered
- **input**: low-latency, ordered per stream
- **frames**: high-throughput, lossy-tolerant in future
- **telemetry**: best effort

Initial implementation can use a single reliable connection with logical message routing.
Later iterations may split frame transport from control/input.

## 3. Envelope

```json
{
  "version": 1,
  "message_id": "uuid",
  "session_id": "uuid",
  "channel": "control",
  "message_type": "hello",
  "timestamp_utc": "2026-04-05T12:00:00Z",
  "payload": {}
}
```

## 4. Discovery messages

### 4.1 Peer advertisement

```json
{
  "machine_id": "uuid",
  "machine_name": "ANDRE-LAPTOP",
  "agent_version": "0.1.0",
  "listen_endpoints": ["192.168.1.20:44888"],
  "capabilities": {
    "input_capture": true,
    "input_injection": true,
    "window_capture": true,
    "surrogate_host": true
  }
}
```

### 4.2 Peer response
Used when discovery is request/response instead of passive announce.

```json
{
  "machine_id": "uuid",
  "machine_name": "WORKSTATION",
  "display_count": 2,
  "requires_pairing": true
}
```

## 5. Pairing handshake

### 5.1 Pair request
```json
{
  "machine_id": "uuid",
  "machine_name": "WORKSTATION",
  "public_key": "base64",
  "nonce": "base64"
}
```

### 5.2 Pair approval
```json
{
  "approved": true,
  "paired_machine_id": "uuid",
  "session_nonce": "base64"
}
```

### 5.3 Pair rejection
```json
{
  "approved": false,
  "reason": "user_denied"
}
```

## 6. Session establishment

### 6.1 Hello
```json
{
  "machine_id": "uuid",
  "agent_version": "0.1.0",
  "protocol_version": 1,
  "capabilities": {
    "window_capture": true,
    "desktop_capture": true,
    "window_export": true
  }
}
```

### 6.2 Welcome
```json
{
  "session_id": "uuid",
  "peer_machine_id": "uuid",
  "agreed_protocol_version": 1
}
```

## 7. Topology synchronization

### 7.1 Display inventory
```json
{
  "machine_id": "uuid",
  "displays": [
    {
      "display_id": "DISPLAY1",
      "name": "Generic PnP Monitor",
      "bounds": { "x": 0, "y": 0, "width": 2560, "height": 1440 },
      "scale_factor": 1.0,
      "primary": true
    }
  ]
}
```

### 7.2 Shared topology update
```json
{
  "workspace_id": "uuid",
  "placements": [
    {
      "machine_id": "uuid-a",
      "display_id": "DISPLAY1",
      "bounds": { "x": 0, "y": 0, "width": 2560, "height": 1440 }
    },
    {
      "machine_id": "uuid-b",
      "display_id": "DISPLAY1",
      "bounds": { "x": -1920, "y": 120, "width": 1920, "height": 1080 }
    }
  ]
}
```

## 8. Input ownership

### 8.1 Ownership request
```json
{
  "from_machine_id": "uuid-a",
  "to_machine_id": "uuid-b",
  "reason": "cursor_crossed_boundary",
  "cursor_position": { "x": -1, "y": 450 }
}
```

### 8.2 Ownership grant
```json
{
  "granted": true,
  "target_cursor_position": { "x": 1918, "y": 450 }
}
```

### 8.3 Ownership reclaim
```json
{
  "reason": "emergency_hotkey"
}
```

## 9. Input event messages

### 9.1 Mouse move
```json
{
  "stream_id": "input-main",
  "kind": "mouse_move",
  "x": 1210,
  "y": 642,
  "buttons": 0,
  "modifiers": []
}
```

### 9.2 Mouse button
```json
{
  "stream_id": "input-main",
  "kind": "mouse_button",
  "button": "left",
  "state": "down"
}
```

### 9.3 Mouse wheel
```json
{
  "stream_id": "input-main",
  "kind": "mouse_wheel",
  "delta_x": 0,
  "delta_y": -120
}
```

### 9.4 Key event
```json
{
  "stream_id": "input-main",
  "kind": "key",
  "scan_code": 30,
  "virtual_key": 65,
  "state": "down",
  "modifiers": ["shift"]
}
```

## 10. Window catalog

### 10.1 Window list
```json
{
  "machine_id": "uuid",
  "windows": [
    {
      "window_id": "native:HWND:0x00123456",
      "title": "Untitled - Notepad",
      "process_name": "notepad.exe",
      "bounds": { "x": 200, "y": 100, "width": 1200, "height": 800 },
      "exportable": true,
      "export_state": "local_only"
    }
  ]
}
```

### 10.2 Window event
```json
{
  "window_id": "native:HWND:0x00123456",
  "event": "moved",
  "bounds": { "x": 300, "y": 100, "width": 1200, "height": 800 }
}
```

## 11. Export workflow

### 11.1 Export request
```json
{
  "window_id": "native:HWND:0x00123456",
  "source_machine_id": "uuid-a",
  "destination_machine_id": "uuid-b"
}
```

### 11.2 Export accepted
```json
{
  "window_id": "native:HWND:0x00123456",
  "remote_window_id": "uuid-remote-window",
  "surrogate_style": {
    "show_remote_badge": true
  }
}
```

### 11.3 Export state
```json
{
  "window_id": "native:HWND:0x00123456",
  "remote_window_id": "uuid-remote-window",
  "state": "remote_visible"
}
```

## 12. Frame metadata

Actual frame payload transport may be binary, but metadata should be explicit.

```json
{
  "remote_window_id": "uuid-remote-window",
  "sequence": 1042,
  "width": 1200,
  "height": 800,
  "pixel_format": "bgra8",
  "dirty_rects": [
    { "x": 0, "y": 0, "width": 300, "height": 80 }
  ],
  "capture_timestamp_ns": 1234567890000
}
```

## 13. Surrogate lifecycle

### 13.1 Surrogate created
```json
{
  "remote_window_id": "uuid-remote-window",
  "local_surrogate_id": "local:window:9",
  "bounds": { "x": 50, "y": 60, "width": 1200, "height": 800 }
}
```

### 13.2 Surrogate moved/resized
```json
{
  "remote_window_id": "uuid-remote-window",
  "bounds": { "x": 100, "y": 80, "width": 1280, "height": 840 }
}
```

### 13.3 Surrogate closed
```json
{
  "remote_window_id": "uuid-remote-window",
  "reason": "user_closed"
}
```

## 14. Telemetry messages

```json
{
  "session_id": "uuid",
  "rtt_ms": 6,
  "capture_latency_ms": 8,
  "decode_latency_ms": 3,
  "dropped_frames": 1
}
```

## 15. Versioning rules

- every message carries protocol version
- unknown fields must be ignored when safe
- incompatible changes require protocol version bump
- capabilities must be negotiated, never assumed

## 16. Failure behavior

Examples:
- discovery succeeds but pairing absent -> show unpaired state
- ownership handoff rejected -> cursor snaps back locally
- export capture fails -> local error badge and rollback export state
- source disconnects -> surrogate freezes with reconnect overlay
- topology mismatch -> disable seamless crossing until resolved

## 17. Initial simplifications

For MVP:
- JSON or MessagePack for control messages is acceptable
- one window export at a time is acceptable
- one active session between two machines is enough
- encryption hooks can be scaffolded first, then hardened later
