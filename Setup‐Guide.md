# Setup Guide
This guide helps you install the required packages and set up the environment for the Automation Scripts.

## Install Required Packages
### 1. Install mailutils
```bash
sudo apt-get install mailutils
```

### 2. Install ShellCheck
```bash
sudo apt-get install shellcheck
```

## Configure Email Notifications
1. Replace `youremail@example.com` in the script with your actual email address.  
2. Test email sending:
```bash
echo "Test Email" | mail -s "Test Subject" youremail@example.com
```

## Make Scripts Executable
```bash
chmod +x backup.sh monitor.sh update_system.sh
```

## Test the Setup
1. Run the monitoring script:
```bash
./monitor.sh
```

2. Run the backup script:
```bash
./backup.sh
```

For more details, refer to the [Home](https://github.com/alirezakayvan/Automation-scripts/wiki/Home) page.