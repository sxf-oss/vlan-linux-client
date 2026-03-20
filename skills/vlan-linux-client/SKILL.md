# VLAN Linux Client Management Skill

Used to manage the installation, configuration, and daily operations of the VLAN.CN virtual network Linux client.

## Trigger Conditions

Trigger when users ask about:
- VLAN.CN Linux client installation
- vlancli command usage
- Network connection/disconnection
- Login/account management
- Service control (start/stop/restart)
- Network diagnostics and debugging

## System Requirements

### Supported Distributions
- Ubuntu: 18.04 and above
- Debian: 10 and above
- CentOS: 7 and above
- Fedora: 30 and above
- Arch Linux

## Core Command Reference

### Installation Command
```bash
curl -kfsSL http://dl.vlan.cn/vlan2.0/linux/install.sh | sh
```

### Basic Usage
```bash
vlancli [options] command
```

**Common Options:**
| Option | Description |
|--------|-------------|
| `-b, --batch` | Non-interactive mode (silent execution) |
| `-c, --config=DIR` | Specify configuration file directory |
| `-d, --loglevel=num` | Log level (1:Info, 2:Debug, 3:Trace) |
| `--help` | Display help information |

### Account Login

**Method 1: Login Code Login (Recommended)**
```bash
vlancli login login_code_dRGulkXga4ia1zf38kekc6hi
```
Advantage: No need to enter password each time, login code auto-refreshes every 30 minutes

**Method 2: Username Password Login**
```bash
vlancli login <username> <password> [server address]
# Example
vlancli login myuser mypassword
```

### Network Connection Flow
```bash
# 1. Start service
vlancli start

# 2. Get VLAN list
vlancli getvlanlist

# 3. Connect to specified VLAN
vlancli connect <VlanID>
```

### Service Control
| Action | Command | Description |
|--------|---------|-------------|
| Start | `vlancli start` | Start background service |
| Stop | `vlancli stop` | Stop background service |
| Restart | `vlancli restart` | Restart background service |
| Status | `vlancli status` | Check background service running status |

### Network Management
| Function | Command | Description |
|----------|---------|-------------|
| View VLAN list | `vlancli getvlanlist` | Display joined virtual network groups |
| Connect to VLAN | `vlancli connect <VlanID>` | Connect to specified VLAN |
| Disconnect | `vlancli disconnect <VlanID>` | Disconnect from specified VLAN |
| View nodes | `vlancli getnodelist <VlanID>` | View online node list within VLAN |
| Join VLAN | `vlancli joinvlan <VlanID>` | Join a new virtual network group |
| Quit VLAN | `vlancli quitvlan <VlanID>` | Leave a joined virtual network group |

### Debugging and Diagnostics
| Function | Command | Description |
|----------|---------|-------------|
| Local info | `vlancli info` | View client running status and local machine info |
| Debug log | `vlancli debug <Level>` | Set log level (1-3) |
| KCP acceleration | `vlancli usekcp <NodeID> <1\|0>` | Enable (1) or disable (0) KCP acceleration for specified node |
| Export nodes | `vlancli dump edges` | View all known edge node information |
| Export paths | `vlancli dump paths` | View network paths and latency information |

## Usage Examples

### Example 1: First-time Installation and Setup
User: How do I install the VLAN client on Linux?

Reply:
```bash
# Use official one-click installation script
curl -kfsSL http://dl.vlan.cn/vlan2.0/linux/install.sh | sh

# After installation, login with login code (recommended)
vlancli login <your login code>

# Start service
vlancli start

# View available VLANs
vlancli getvlanlist

# Connect to VLAN
vlancli connect <VLAN ID>
```

### Example 2: Daily Connection
User: Help me connect to the VLAN network

Reply:
```bash
# Check service status
vlancli status

# If not started, start service first
vlancli start

# View available VLANs
vlancli getvlanlist

# Connect to specified VLAN (replace <ID> with actual VLAN ID)
vlancli connect <ID>

# Verify connection
vlancli info
```

### Example 3: Troubleshooting
User: VLAN connection fails, how to troubleshoot?

Reply:
```bash
# 1. Check service status
vlancli status

# 2. View local machine info and connection status
vlancli info

# 3. Increase log level for debugging
vlancli debug 3

# 4. View network paths and latency
vlancli dump paths

# 5. View edge node information
vlancli dump edges

# 6. Try restarting service
vlancli restart
```

## Notes

1. **Login Security**: Login code method is recommended to avoid leaving passwords in command history
2. **Login Code Validity**: Login codes are valid for 30 minutes only, regenerate after expiration
3. **Permission Requirements**: Some commands may require sudo privileges
4. **Firewall**: Ensure system firewall allows VLAN client network traffic
5. **Network Dependency**: Client needs access to api.vlan.cn server

## FAQ

### Q: Authentication failed after login?
A: Check if login code has expired (30-minute validity), or if username/password is correct

### Q: Cannot access resources after connecting to VLAN?
A:
1. Check `vlancli status` to confirm service is running normally
2. Use `vlancli info` to view IP address assigned to local machine
3. Check firewall rules
4. Try `vlancli dump paths` to view network paths

### Q: How to completely uninstall?
A: Run installation script with uninstall parameter, or manually delete:
```bash
# Stop service
vlancli stop

# Delete client files (refer to installation docs for specific paths)
sudo rm -rf /usr/local/vlan
```

---

**Skill Version**: 1.0  
**Last Updated**: 2026-03-18  
**Applicable Client**: VLAN.CN Linux Client v2.0
