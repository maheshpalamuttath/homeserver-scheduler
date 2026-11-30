You can schedule your Lenovo ThinkCentre M70c (Debian 12 + CasaOS) to shut down automatically every day at **11:50 PM** using a systemd timer.

I recommend this method because it is reliable and does not require installing additional software.

### **1. Create a shutdown script**

```
sudo nano /usr/local/sbin/daily-shutdown.sh
```

Add:

```
#!/bin/bash

/usr/bin/systemctl poweroff
```

Save and exit.

Make it executable:

```
sudo chmod +x /usr/local/sbin/daily-shutdown.sh
```

### **2. Create a systemd service**

```
sudo nano /etc/systemd/system/daily-shutdown.service
```

Add:

```
[Unit]
Description=Daily Homelab Shutdown

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/daily-shutdown.sh
```

### **3. Create a systemd timer**

```
sudo nano /etc/systemd/system/daily-shutdown.timer
```

Add:

```
[Unit]
Description=Daily shutdown at 11:50 PM

[Timer]
OnCalendar=*-*-* 23:50:00
Persistent=true

[Install]
WantedBy=timers.target
```

### **4. Enable the timer**

```
sudo systemctl daemon-reload
sudo systemctl enable --now daily-shutdown.timer
```

### **5. Verify the schedule**

```
systemctl list-timers daily-shutdown.timer
```

Expected schedule

**11:50 PM**

Debian shutdown

**12:00 AM**\
Tapo P116M OFF

**6:00 AM**\
Tapo P116M ON

**6:00 AM onwards**

Server boots automatically

**Important:** Before relying on this schedule, configure BIOS power restoration to `Power On` and verify that the server boots automatically when electricity returns.
