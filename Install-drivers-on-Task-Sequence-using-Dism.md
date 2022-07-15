## Run Command Line
cmd /c xcopy.exe ".\*.*" %_SMSTSMDataPath%\Drivers\ /E /C /I /Q /Y /S && cmd /q /c md "%_SMSTSMDataPath%\Drivers\Mount" && cmd /c DISM.exe /Mount-Wim /WimFile:%_SMSTSMDataPath%\Drivers\Drivers.wim /index:1 /mountdir:%_SMSTSMDataPath%\Drivers\Mount\ && cmd /c DISM.exe /Image:%OSDTargetSystemDrive%\ /Add-Driver /Driver:%_SMSTSMDataPath%\Drivers\Mount\ /Recurse /ForceUnsigned /logpath:%_SMSTSLogPath%\dism.log

## WMI Query
If any conditions are true
SELECT * FROM Win32_ComputerSystemProduct WHERE Version = 'ThinkPad L14 Gen 1'

SELECT * FROM Win32_ComputerSystem WHERE Model LIKE "%20U5%" OR Model LIKE "%20U6%" OR Model LIKE "%20U7%" OR Model LIKE "%20U8%"


