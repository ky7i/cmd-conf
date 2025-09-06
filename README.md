### Description  
- Set aliases in CMD.  

---
### My alias  
- ex : Open an explorer at current directory.  

---
### Useage  
- Run this script.  
```
reg add "HKCU\Software\Microsoft\Command Processor" /v AutoRun /t REG_EXPAND_SZ /d <<your-cmd-conf.bat>> /f
```