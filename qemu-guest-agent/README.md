# QEMU Guest Agent Bundle

The QEMU Guest Agent bundle installs the [QEMU Guest Agent](https://wiki.qemu.org/Features/GuestAgent) (`qemu-ga`) on the Kairos node so the VM host can query and control the guest (freeze/thaw filesystems, exec commands, get network info, graceful shutdown, etc.).

The bundle:

- Copies the `qemu-ga` binary into `/usr/local/bin/`.
- Drops a `qemu-guest-agent.service` unit into `/etc/systemd/system/` and enables it via a `multi-user.target.wants` symlink.
- Starts the service immediately when systemd is running; otherwise it will start on next boot.

Systemd is required. On non-systemd systems the bundle logs a warning and exits without failing.

> **Note:** The agent binary is statically compiled, so this bundle works on all Kairos flavors regardless of the underlying libc. It requires a virtio-serial port named `org.qemu.guest_agent.0` to be configured in the VM.

## Configuration

No configuration is required.

```yaml
#cloud-config

# Specify the bundle to use
bundles:
  - targets:
      - run://quay.io/kairos/community-bundles:qemu-guest-agent_latest
```

## Usage

Once installed, the agent runs as a systemd service and starts automatically on boot:

```bash
systemctl status qemu-guest-agent
```

On the QEMU/libvirt host side, ensure the VM is configured with a virtio-serial channel:

```xml
<channel type="unix">
  <target type="virtio" name="org.qemu.guest_agent.0"/>
</channel>
```

## Installed files

| File                                             | Description                        |
|--------------------------------------------------|------------------------------------|
| `/usr/local/bin/qemu-ga`                         | QEMU Guest Agent binary            |
| `/etc/systemd/system/qemu-guest-agent.service`   | systemd service unit               |
