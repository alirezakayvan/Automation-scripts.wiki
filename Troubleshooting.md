# 🛠️ Troubleshooting

---

## ❌ Error: Command not found
**Solution:**
1. Make the script executable:
   ```bash
   chmod +x script_name.sh
   ```
2. Install the required package:
   ```bash
   sudo apt-get install package-name
   ```

---

## ❌ Error: tar: cannot stat
**Problem:**  
`tar` دستور اجرا نمی‌شه به خاطر **مسیرهایی که فاصله دارن**.  
**Solution:**  
از **دابل کوتیشن** استفاده کن:
```bash
tar -czf "$BACKUP_DIR/$BACKUP_FILE" "$SOURCE_DIR"
```

---

## ❌ Email Notifications Not Working
**Solution:**
1. Install mailutils:
   ```bash
   sudo apt-get install mailutils
   ```
2. Check mail service status:
   ```bash
   systemctl status postfix
   ```
3. Test email sending:
   ```bash
   echo "Test Email" | mail -s "Test Subject" youremail@example.com
   ```

---

## ❌ Permission Denied Errors
**Solution:**
- Run the script with sudo:
   ```bash
   sudo ./script_name.sh
   ```

---

## ❌ Error: sudo: command not found
**Problem:**  
روی بعضی **سرورهای مینیمال**، `sudo` نصب نیست.  
**Solution:**  
نصبش کن:
```bash
apt-get install sudo
```

---

## ❌ Network Errors
**Problem:**  
`ping` یا `curl` کار نمی‌کنه.  
**Solution:**  
شبکه رو ری‌استارت کن:
```bash
sudo systemctl restart networking
```

---

For more support, visit the [Home](https://github.com/alirezakayvan/Automation-scripts/wiki/Home) page.