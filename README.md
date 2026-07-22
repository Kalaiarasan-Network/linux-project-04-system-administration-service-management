# linux-project-04-system-administration-service-management
Managed Linux system services and processes using systemctl, ps, top, and kill commands. Performed package management with dnf, yum, and rpm. Configured and managed Apache HTTP service, verified firewall access, monitored logs, and validated service availability on Red Hat Enterprise Linux 9.

# Linux Service, Process & Package Management

## Project Overview
This project demonstrates Linux system administration tasks related to managing services, monitoring processes, and handling software packages on Red Hat Enterprise Linux 9.

---

## Technologies Used

- Red Hat Enterprise Linux 9
- systemctl
- ps
- top
- kill
- rpm
- dnf
- yum

---

## Tasks Performed

### Service Management

- Checked Apache installation
- Verified Apache version
- Enabled Apache service
- Started Apache service
- Verified service status

Commands used:

```bash
rpm -q httpd
httpd -v
systemctl enable httpd
systemctl start httpd
systemctl status httpd
```

---

### Process Monitoring

Monitored running processes using

```bash
ps -ef
top
```

Verified Apache processes

```bash
ps -ef | grep httpd
```

---

### Package Management

Verified installed packages

```bash
rpm -q httpd
```

---

## Skills Demonstrated

- Linux Service Management
- Process Monitoring
- Apache Service Administration
- Package Verification
- Linux Troubleshooting
- System Administration

---

## Output

- Apache service successfully started
- Verified running processes
- Verified installed package
- Monitored real-time resource usage

---

## Screenshots

- Apache Status
- Process List
- Top Command
- RPM Verification