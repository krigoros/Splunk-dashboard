# Splunk-dashboard

(index="computers" OR index="servers")
sourcetype="XmlWinEventLog"
source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
| stats count AS Total
    count(inv_host) AS Machine
    count(inv_code) AS Code
    count(inv_process_guid) AS GUID
    count(inv_parent_guid) AS ParentGUID
    count(inv_pid) AS PID
    count(inv_image) AS Image
    count(inv_user) AS Utilisateur
    count(eval(inv_origin="observe")) AS Origine_OK
    count(eval(inv_epoch=floor(_time))) AS Repere_OK
    BY index
