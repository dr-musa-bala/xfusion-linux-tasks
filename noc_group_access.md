Goal: 
- Create group: nautilus_noc
- Ensure user exists: rajesh
- Add rajesh to nautilus_noc
Commands (run on each App Server):
```bash
sudo -i

getent group nautilus_noc >/dev/null || groupadd nautilus_noc
id rajesh >/dev/null 2>&1 || useradd rajesh
usermod -aG nautilus_noc rajesh

id rajesh
getent group nautilus_noc

Notes:
>/dev/null silences stdout.
2>&1 redirects stderr to stdout (so both get silenced).
