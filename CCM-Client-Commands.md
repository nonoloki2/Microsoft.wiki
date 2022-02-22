### Reseting CCM Client Policies

""""""cd\"""""
cd C:\Windows\System32\GroupPolicy\Machine
del /f /q Registry.pol

cd "C:\Program Files\Microsoft Policy Platform"
mofcomp ExtendedStatus.mof

cd c:\windows\system32\wbem
for %1 in (*.mof,*.mfl) do %1

WMIC /Namespace:\\root\ccm path SMS_Client CALL ResetPolicy 1 /NOINTERACTIVE
WMIC /namespace:\\root\ccm path sms_client CALL TriggerSchedule "{00000000-0000-0000-0000-000000000021}" /NOINTERACTIVE
WMIC /namespace:\\root\ccm path sms_client CALL TriggerSchedule "{00000000-0000-0000-0000-000000000021}" /NOINTERACTIVE
WMIC /namespace:\\root\ccm path sms_client CALL TriggerSchedule "{00000000-0000-0000-0000-000000000022}" /NOINTERACTIVE
WMIC /namespace:\\root\ccm path sms_client CALL TriggerSchedule "{00000000-0000-0000-0000-000000000001}" /NOINTERACTIVE