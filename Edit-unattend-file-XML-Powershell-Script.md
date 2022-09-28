#--- Create an object to access the task sequence environment
$tsenv = New-Object -ComObject Microsoft.SMS.TSEnvironment

#--- Convert all of the variables currently in the environment to PowerShell variables
$tsenv.GetVariables() | % { Set-Variable -Name "$_" -Value "$($tsenv.Value($_))" }

$attendfile = "C:\Windows\Panther\Unattend\unattend.xml"
#(Get-Content $attendfile).Replace('_System_Locale_',$UserLocale) | Set-Content $attendfile
#(Get-Content $attendfile).Replace('_User_Locale_',$UserLocale) | Set-Content $attendfile
(Get-Content $attendfile).Replace('_System_Locale_',$UserLocale) | Set-Content $attendfile
(Get-Content $attendfile).Replace('_User_Locale_',$UserLocale) | Set-Content $attendfile
(Get-Content $attendfile).Replace('_UI_Language_',$UILanguage) | Set-Content $attendfile
(Get-Content $attendfile).Replace('_Input_Locale_',$KeyboardLocale ) | Set-Content $attendfile
(Get-Content $attendfile).Replace('_Time_Zone_',$OSDTimeZone ) | Set-Content $attendfile