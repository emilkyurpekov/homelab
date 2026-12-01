## Steps and commands used

### 1. Accessing the server from my main PC
Command:
```bash
ssh emo_homelab@IP_ADDRESS
```
Verified: the login succeeded and I saw the server's welcome banner.

### 2. Applying all 43 updates
Commands:
```bash
sudo apt update
sudo apt upgrade -y
```
Verified: no pending updates remained afterwards.
