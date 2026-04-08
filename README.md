# 🔑 Microsoft Activation Scripts (MAS)

Microsoft Activation Scripts (MAS) is an open-source tool used to activate Windows and Microsoft Office using multiple methods:

- HWID (Digital License)
- Ohook Activation
- TSforge
- Online KMS
- Advanced troubleshooting tools included

---

## 🚀 Activation Guide

### ⭐ Method 1: PowerShell (Recommended)

1. Open **Start Menu**
2. Search for **PowerShell**
3. Open it (Run as Administrator recommended)

4. Run the following command:

```powershell
irm https://get.activated.win | iex
```

#### 🔁 If blocked (ISP/DNS issue):

```powershell
iex (curl.exe -s --doh-url https://1.1.1.1/dns-query https://get.activated.win | Out-String)
```

> Requires updated Windows 10 or Windows 11

5. When the menu appears:
   - Type the number for a **green option**

---

### 🧰 Method 2: Traditional Method

1. Download:
   - `MAS_AIO.cmd`
   - or `MAS_AIO.zip` (if blocked)

2. Run:

```bash
MAS_AIO.cmd
```

3. Select a **green option** from the menu

---

## 💡 Tips

- Some ISPs or DNS providers may block access  
- Enable **DNS-over-HTTPS (DoH)** to bypass restrictions  

---

## ⚠️ Important Notes

- `irm` → downloads script from URL  
- `iex` → executes the script  

### Always:
- Verify the URL before running  
- Use trusted sources only  
- Avoid modified scripts from unknown sources  

> ⚠️ Malware may be disguised as MAS using altered URLs

---

## 🛠️ Troubleshooting

If the script doesn't run:

- Try Method 2  
- Check antivirus or firewall settings  
- Visit the official GitHub issues page  

---

## 📌 Disclaimer

This project is for educational purposes only. Use at your own risk.
