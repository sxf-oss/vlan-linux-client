# VLAN Linux Client Skill

VLAN.CN Virtual Network Linux Client Management Skill

## Features

- ✅ Installation Guide: Supports mainstream Linux distributions
- ✅ Account Management: Login code / username-password login
- ✅ Network Connection: Connect, disconnect, manage virtual networks
- ✅ Service Control: Start, stop, restart, status query
- ✅ Troubleshooting: Log debugging, network path analysis

## Quick Start

### Install VLAN Client
```bash
curl -kfsSL http://dl.vlan.cn/vlan2.0/linux/install.sh | sh
```

### Login
```bash
# Recommended - Login code login
vlancli login <login_code>

# Or username-password login
vlancli login <username> <password>
```

### Connect to Network
```bash
vlancli start
vlancli getvlanlist
vlancli connect <VlanID>
```

## Supported Linux Distributions

| Distribution | Minimum Version |
|--------------|-----------------|
| Ubuntu | 18.04+ |
| Debian | 10+ |
| CentOS | 7+ |
| Fedora | 30+ |
| Arch Linux | Latest |

## File Structure

```
vlan-linux-client/
├── SKILL.md      # Skill main document (command reference and usage guide)
└── README.md     # This file (quick start)
```

## Related Resources

- Official Documentation: https://www.vlan.cn/guide/linux-client
- Management Console: https://www.vlan.cn
