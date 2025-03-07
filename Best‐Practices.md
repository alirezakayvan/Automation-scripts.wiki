# 🛠️ Best Practices for Scripts

---

## 📄 Naming Conventions
- Use descriptive names for scripts and variables.
- Prefer lowercase with hyphens for script names (e.g., `backup-script.sh`).

---

## ⚠️ Error Handling
- Use `set -e` at the start to exit on errors.
- Capture command outputs to check for failures:
   ```bash
   if ! mkdir /some/dir; then
       echo "Failed to create directory"
   fi
   ```

---

## 🚀 Performance Tips
- Use `printf` instead of `echo` for better performance.
- Minimize calls to external commands (e.g., `grep`, `awk`).