# Splunk-dashboard

(index="computers" OR index="servers")
sourcetype="XmlWinEventLog"
source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode IN (1,3,5,11,22)
| stats count AS Total
    count(Computer) AS Computer
    count(ProcessGuid) AS ProcessGuid
    count(Image) AS Image
    count(User) AS User
    count(SourceIp) AS SourceIp
    count(DestinationIp) AS DestinationIp
    count(DestinationPort) AS DestinationPort
    count(TargetFilename) AS TargetFilename
    count(QueryName) AS QueryName
    BY index EventCode
| sort 0 index EventCode
