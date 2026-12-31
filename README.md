# Splunk-dashboard

(index="computers" OR index="servers")
sourcetype="XmlWinEventLog"
source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode IN (1,3,5,11,22)
| stats count AS Total
    count(eval(inv_host=Computer)) AS Machine
    count(eval(inv_code=EventCode)) AS Code
    count(eval(inv_process_guid=ProcessGuid)) AS GUID
    count(eval(inv_parent_guid=ParentProcessGuid)) AS ParentGUID
    count(eval(inv_pid=ProcessId)) AS PID
    count(eval(inv_image=Image)) AS ImageOK
    count(eval(inv_parent_image=ParentImage)) AS ParentImageOK
    count(eval(inv_user=User)) AS Utilisateur
    count(eval(inv_src_ip=SourceIp)) AS IPSource
    count(eval(inv_dest_ip=DestinationIp)) AS IPDestination
    count(eval(inv_dest_port=DestinationPort)) AS Port
    count(eval(inv_dns=QueryName)) AS DNS
    count(eval(inv_fichier=TargetFilename)) AS Fichier
    BY index EventCode
| sort 0 index EventCode
