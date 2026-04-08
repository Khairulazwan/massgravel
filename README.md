🔑 Microsoft Activation Scripts (MAS)

Microsoft Activation Scripts (MAS) is an open-source tool used to activate Windows and Microsoft Office using multiple methods:

✅ HWID (Digital License)
✅ Ohook Activation
✅ TSforge
✅ Online KMS
🛠️ Advanced troubleshooting options included
🚀 How to Activate Windows / Office / ESU
⭐ Method 1: PowerShell (Recommended)
Click Start Menu
Type PowerShell
Open it (Run as Administrator recommended)
Copy and paste the command below, then press Enter:
irm https://get.activated.win | iex
🔁 If the above command is blocked (ISP/DNS issue):
iex (curl.exe -s --doh-url https://1.1.1.1/dns-query https://get.activated.win | Out-String)

⚠️ Requires updated Windows 10 or Windows 11

When the menu appears:
Type the number corresponding to one of the green options
🧰 Method 2: Traditional Method
Download the script:
MAS_AIO.cmd (Direct script)
MAS_AIO.zip (If browser blocks direct download)

Run the file:

MAS_AIO.cmd
When the menu appears:
Select a green option by typing its number
💡 Tips
Some ISPs/DNS providers may block access to MAS domains
You can bypass this by enabling DNS-over-HTTPS (DoH) in your browser
⚠️ Important Notes
The irm command downloads a script from a URL
The iex command executes the downloaded script

👉 Always:

Double-check the URL before running commands
Verify the source is trusted
Avoid modified scripts from unknown third parties

🚨 Be cautious: Malware can be disguised as MAS by altering URLs

🛠️ Troubleshooting

If the script does not launch:

Try Method 2
Check your antivirus or firewall settings
Visit the official GitHub issues page for help
