``bash
echo "XDG_SESSION_ID=$XDG_SESSION_ID"
loginctl show-session "$XDG_SESSION_ID" \
  -p Type -p Class -p State -p Remote -p TTY -p Leader -p Scope
``
XDG_SESSION_ID=3
TTY=tty2
Remote=no
Scope=session-3.scope
Leader=1804
Type=wayland
Class=user
State=active

``bash
HYPR_PID=$(pgrep -xo Hyprland)
echo "Hyprland PID=$HYPR_PID"
pstree -asp "$HYPR_PID"
``
Hyprland PID=2089
systemd,1
  └─gdm,650
      └─gdm-session-wor,1804
          └─gdm-wayland-ses,2025 --handle-registration ...
              └─start-hyprland,2037
                  └─Hyprland,2089 --watchdog-fd 4
                      ├─Xwayland,2203 :0 -rootless -core -listenfd 60 ...
                      │   ├─{Xwayland},2205
                      │   ├─{Xwayland},2206
                      │   ├─{Xwayland},2207
                      │   └─{Xwayland},2208
                      ├─firefox,2902
                      │   ├─(bwrap,2980)
                      │   ├─bwrap,589427 --unshare-all

``bash
systemctl status display-manager --no-pager
``
● gdm.service - GNOME Display Manager
     Loaded: loaded (/usr/lib/systemd/system/gdm.service; enabled; preset: disabled)
     Active: active (running) since Thu 2026-11-19 17:51:13 CET; 1 week 6 days ago
 Invocation: 69e8b774187f4bb9b405c1af588ed3b0
   Main PID: 650 (gdm)
      Tasks: 5 (limit: 9005)
     Memory: 1.5M (peak: 22.8M, swap: 2.1M, swap peak: 2.3M, zswap: 91.3K)
        CPU: 25.352s
     CGroup: /system.slice/gdm.service
             └─650 /usr/bin/gdm

Nov 20 22:34:36 theeternalengineer gdm[650]: GLib: Source ID 85 was not foun… it
Nov 22 10:43:57 theeternalengineer gdm[650]: GLib: Source ID 88 was not foun… it
Nov 23 14:54:27 theeternalengineer gdm[650]: GLib: Source ID 91 was not foun… it
Nov 25 13:01:31 theeternalengineer gdm[650]: GLib: Source ID 94 was not foun… it
Nov 26 14:16:23 theeternalengineer gdm[650]: GLib: Source ID 97 was not foun… it
Nov 27 15:16:17 theeternalengineer gdm[650]: GLib: Source ID 100 was not fou… it
Nov 27 19:52:30 theeternalengineer gdm[650]: GLib: Source ID 103 was not fou… it
Nov 30 16:10:07 theeternalengineer gdm[650]: GLib: Source ID 106 was not fou… it
Dec 01 14:53:47 theeternalengineer gdm[650]: GLib: Source ID 109 was not fou… it
Dec 02 19:05:11 theeternalengineer gdm[650]: GLib: Source ID 112 was not fou… it
Hint: Some lines were ellipsized, use -l to show in full.

``bash
readlink -f /usr/bin/start-hyprland
``
/usr/bin/start-hyprland

``bash
file /usr/bin/start-hyprland
``
/usr/bin/start-hyprland: ELF 64-bit LSB pie executable, x86-64, version 1 (GNU/Linux), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=ebbbfc09d3ad03620ccd69eb33565e71aa6f46fc, for GNU/Linux 4.4.0, stripped

``bash
HYPR_PID=$(pgrep -xo Hyprland)
ps -o pid,ppid,pgid,sid,tpgid,tty,stat,cmd -p "$HYPR_PID"
``
    PID    PPID    PGID     SID   TPGID TT       STAT CMD
   2089    2037    2025    2025    2025 tty2     Sl+  Hyprland --watchdog-fd 