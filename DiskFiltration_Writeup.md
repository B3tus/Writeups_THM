# What is the serial number of the USB device Liam used for exfiltration?
![[Pasted image 20261211142439.png]]
# What is the profile name of the personal hotspot Liam used to evade network-level detection?
```
SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles\{GUID}
```
![[Pasted image 20261211154019.png]]
# What is the name of the zip file Liam copied from the USB to the machine for exfiltration instructions?
![[Pasted image 20261211150427.png]]
# What is the password for this zip file?
![[Pasted image 20261211174101.png]]
![[Pasted image 20261211174138.png]]
# Time to reveal the external entity helping Liam! Who is the author of the PDF file stored in the zip file?
```
.\exiftool.exe "C:\Users\Administrator\Desktop\Files\Shadow_Plan\breach_plan.pdf"
```
![[Pasted image 20261211175433.png]]
# What is the correct extension of the file that has no extension in the zip folder?
```
.\exiftool.exe "C:\Users\Administrator\Desktop\Files\Shadow_Plan\confidential"
```
![[Pasted image 20261211175536.png]]
# It looks like Liam searched for some files inside the file explorer. What are the names of these files? (alphabetical order)
```
/img_dis.E01/vol_vol3/Users/Administrator/NTUSER.DAT
```
![[Pasted image 20261211181053.png]]
![[Pasted image 20261211181109.png]]
# What are the names of the folders that were present on the USB device? (alphabetical order)
![[Pasted image 20261211180050.png]]
# The external entity didn't fully trust Liam for the exfiltration so they asked him to execute file_uploader.exe, through the instructions in PDF. When was this file last executed and how many time![[Pasted image 20261211182318.png]]
# Liam received a hidden flag inside a file (in the zip folder) from the external entity helping him. What was that?
![[Pasted image 20261211180448.png]]
# It seems like Liam caused one last damage before leaving. When did Liam delete "Tax Records.docx"? (YYYY-MM-DD HH:MM:SS)
```
.\MFTECmd.exe -f 'C:\Users\Administrator\Desktop\Files\$UsnJrnl_$J' --csv 'C:\Users\Administrator\Desktop\Files'
```
![[Pasted image 20261211182921.png]]
# Which social media site did Liam search for using his web browser? Likely to avoid suspicion, thinking somebody was watching him. (Full URL)
![[Pasted image 20261211142206.png]]
# What is the PowerShell command Liam executed as per the plan?
![[Pasted image 20261211174850.png]]
