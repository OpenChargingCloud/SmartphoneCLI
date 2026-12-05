# Running the smartphone under systemd

On a Linux machine with systemd the smartphone runs as a service: started at
boot, restarted after a crash, its log in the journal, and its command line
served over SSH instead of at a console nobody looks at. Nothing of this is
the smartphone's own: every node of the family can do it, through
[WWCP_Node](https://github.com/OpenChargingCloud/WWCP_Node#running-under-systemd),
whose README says in full what a node does differently when systemd starts
it.


## What it needs

- Linux with systemd, x64 or arm64.
- The .NET 11 runtime (`Microsoft.NETCore.App` 11.0) on that machine - or
  none at all, with a self-contained build (below).
- To build it: the .NET 11 SDK and Node 22 or newer, as for
  [building it anywhere](../README.md#building-and-running-it). The build
  can run on another machine, Windows as well.


## 1. Build it for Linux

In the clone, with its submodules:

```
dotnet publish SmartphoneCLI --configuration Release --runtime linux-x64 --output publish/linux-x64
```

`linux-arm64` for a Raspberry Pi or another ARM machine. The web interface
is embedded in the build, so `publish/linux-x64` is all there is to copy -
about 50 files and 36 MB. Without .NET on the target machine, add
`--self-contained true`: the runtime comes along, and the folder grows to
about 245 files and 116 MB. The program in it is called
`cloud.charging.open.Smartphone`, after its assembly.


## 2. Copy it to the machine

```
sudo mkdir -p /opt/smartphonecli
sudo cp -r publish/linux-x64/. /opt/smartphonecli/
sudo chmod +x /opt/smartphonecli/cloud.charging.open.Smartphone
```

From Windows, `scp -r publish\linux-x64 you@host:/tmp/smartphonecli` first,
then `sudo cp -r /tmp/smartphonecli/. /opt/smartphonecli/` there.


## 3. Bring your SSH key

The command line of a service is reachable over SSH alone. Give `root` - the
driver, the person whose phone this is - your public key at the first start,
and no key is made up for it:

```
sudo mkdir -p /etc/smartphonecli
sudo cp ~/.ssh/id_ed25519.pub /etc/smartphonecli/you.pub
```

`/etc/smartphonecli` is the unit's `ConfigurationDirectory=`: the service
may read it, not write it.


## 4. Write the unit

The smartphone writes its own unit, with everything after `--systemd-unit`
as the command line it is started with:

```
/opt/smartphonecli/cloud.charging.open.Smartphone --systemd-unit --any --authorize-ssh-key root=/etc/smartphonecli/you.pub | sudo tee /etc/systemd/system/smartphonecli.service
```

`--any` makes it listen on every address of the machine, not on
127.0.0.1 alone - leave it out where a reverse proxy on the same machine is
in front. Every switch of `--help` may go there: `--port`, `--https-cert`,
`--trusted-proxy`, and the rest. Paths in it are read when the service
starts, not when the unit is written.

The unit runs the smartphone as `Type=notify`, as a user made for it
(`DynamicUser=yes`), behind `ProtectSystem=strict`, `ProtectHome=yes`,
`PrivateTmp=yes` and the rest, without any capability - its ports, 2346 and
22346, are above 1024. A crash is restarted after five seconds; exit codes 1
and 2 are not, as they mean a configuration, a command line or a port that a
new start would not change. Its comments say why where it is not obvious.


## 5. Start it

```
sudo systemctl daemon-reload
sudo systemctl enable --now smartphonecli
systemctl status smartphonecli
```

`systemctl status` shows where it listens, once it is up (`STATUS=`). The
start is over when the smartphone says so (`READY=1`), not when the process
is there: `systemctl start` waits for its web interface and SSH server.


## 6. The first start

At the first start the smartphone makes the account `root` with a password
for the web interface. That password is not written to the journal, which
others may read for months, but to a file only root can read:

```
sudo cat /var/lib/smartphonecli/first-start.txt
sudo rm /var/lib/smartphonecli/first-start.txt
```

Read it once, then delete it. Without `--authorize-ssh-key` the private key
of the SSH key made up for `root` is in there as well.


## 7. Use it

| | |
|---|---|
| web interface | `http://host:2346/` |
| command line  | `ssh -p 22346 root@host` |
| log           | `journalctl -u smartphonecli -f`, warnings and worse `journalctl -u smartphonecli -p warning` |
| log files     | `/var/log/smartphonecli/` |
| what it keeps | `/var/lib/smartphonecli/` - `configuration.json` (once something was changed on the Configuration page), `accounts/`, `certificates/`, `ssh/`, `charging-sessions.json`, `provider/` |

With `DynamicUser=yes` these are links systemd keeps to
`/var/lib/private/smartphonecli` and `/var/log/private/smartphonecli`.
What the smartphone keeps there outlives restarts and updates. Over SSH,
`quit` ends the session and leaves the smartphone running;
`systemctl stop` stops it.

Plain HTTP on any address but 127.0.0.1 is said loudly in the log and on the
Configuration page. For HTTPS see [the README](../README.md#https); the key
file must be readable by the service's user, so a reverse proxy in front,
named with `--trusted-proxy`, is often the simpler way.


## Watchdog

The unit has `WatchdogSec=30s` commented out. Uncommented, systemd restarts
the smartphone when it stops saying it is alive; it says so every half of
that interval.


## Reloading it

```
sudo systemctl reload smartphonecli
```

reads again, without a restart, what the smartphone keeps in files and may
change while it runs: its log file, opened anew by its name - for
logrotate -, its certificates, so that a renewed TLS certificate is served
at once, and its connections. The journal says what was reloaded.
`configuration.json` is not read again: its ports and addresses are those
the smartphone listens on, and take `systemctl restart`.


## Socket activation

Optionally, systemd holds the ports itself and hands them to the
smartphone when it starts it. They are then open before the smartphone is
and stay open while it restarts or is updated: a browser or an SSH client
connecting meanwhile waits rather than being refused. The smartphone writes
this unit as well, with the same switches as its service:

```
/opt/smartphonecli/cloud.charging.open.Smartphone --systemd-socket --any | sudo tee /etc/systemd/system/smartphonecli.socket
sudo systemctl daemon-reload
sudo systemctl enable --now smartphonecli.socket smartphonecli.service
```

It holds the web interface's port and SSH's, 2346 and 22346, on every
address with `--any` and on 127.0.0.1 without. The journal says of each
that the smartphone accepts on the socket systemd handed over. A port of
the smartphone below 1024 needs no capability this way.


## Updating it

The new build beside the old one, the two swapped, and a restart:

```
sudo rm -rf /opt/smartphonecli.new /opt/smartphonecli.old
sudo cp -r publish/linux-x64 /opt/smartphonecli.new
sudo chmod +x /opt/smartphonecli.new/cloud.charging.open.Smartphone
sudo mv /opt/smartphonecli /opt/smartphonecli.old
sudo mv /opt/smartphonecli.new /opt/smartphonecli
sudo systemctl restart smartphonecli
```

The running smartphone is not disturbed by the copy, and with socket
activation no connection in between can start a half-copied one.
`/opt/smartphonecli.old` is the way back. What it keeps stays where it is.
A new command line is a new unit: write it again as in step 4 - and the
`.socket` as well, where the ports changed - then
`sudo systemctl daemon-reload` and `sudo systemctl restart smartphonecli`.


## Removing it

With socket activation the socket goes first - else it starts the service
again at the next connection:

```
sudo systemctl disable --now smartphonecli.socket
sudo rm /etc/systemd/system/smartphonecli.socket
```

Then the service:

```
sudo systemctl disable --now smartphonecli.service
```

That leaves what it keeps, its accounts and certificates as well. Only when
they are to go too, and cannot be had back - and while the unit is still
there, as systemd finds the directories by it:

```
sudo systemctl clean --what=all smartphonecli.service
sudo rm -rf /opt/smartphonecli /opt/smartphonecli.old
```

Last, the unit:

```
sudo rm /etc/systemd/system/smartphonecli.service
sudo systemctl daemon-reload
```

`systemctl clean` removes what the unit names as its directories:
`/var/lib/smartphonecli`, `/var/log/smartphonecli`, `/var/cache/smartphonecli`
and `/etc/smartphonecli`, the links as well as what is under
`/var/lib/private` and the rest. Deleting `/var/lib/private/smartphonecli`
and `/var/log/private/smartphonecli` by hand leaves the cache and the links
behind.
