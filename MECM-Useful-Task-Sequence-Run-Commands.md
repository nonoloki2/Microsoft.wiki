## Primeiro faça download do conteúdo do Driver
Adicione o Passo--> Software--> Download Package Content --> Clique em custom Path, valor: %_SMSTSMDataPath%\Drivers

## Install Drivers Packages

cmd /c xcopy.exe ".*.*" %_SMSTSMDataPath%\Drivers\ /E /C /I /Q /Y /S && cmd /q /c md "%_SMSTSMDataPath%\Drivers\Mount" && cmd /c DISM.exe /Mount-Wim /WimFile:%_SMSTSMDataPath%\Drivers\WPS00008\kvm_drivers.wim /index:1 /mountdir:%_SMSTSMDataPath%\Drivers\Mount\ && cmd /c DISM.exe /Image:%OSDTargetSystemDrive%\ /Add-Driver /Driver:%_SMSTSMDataPath%\Drivers\Mount\ /Recurse /ForceUnsigned /logpath:%_SMSTSLogPath%\dism.log

Obs: A maneira acima foi o que funcionou para mim, o abaixo seria mais simplificado, mas preciso entender como pode funcionar apenas ele sem o download do pacote.

## Install Drivers Packages
cmd /c xcopy.exe ".\*.*" %_SMSTSMDataPath%\Drivers\ /E /C /I /Q /Y /S && cmd /q /c md "%_SMSTSMDataPath%\Drivers\Mount" && cmd /c DISM.exe /Mount-Wim /WimFile:%_SMSTSMDataPath%\Drivers\Drivers.wim /index:1 /mountdir:%_SMSTSMDataPath%\Drivers\Mount\ && cmd /c DISM.exe /Image:%OSDTargetSystemDrive%\ /Add-Driver /Driver:%_SMSTSMDataPath%\Drivers\Mount\ /Recurse /ForceUnsigned /logpath:%_SMSTSLogPath%\dism.log


