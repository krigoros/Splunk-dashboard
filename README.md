# Splunk-dashboard



(index="computers" OR index="servers")
sourcetype="XmlWinEventLog"
source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
| eval machine_xml=coalesce(Computer,ComputerName)
| stats count AS Total
    count(host) AS host
    count(Computer) AS Computer
    count(ComputerName) AS ComputerName
    count(ProcessGuid) AS ProcessGuid
    count(ParentProcessGuid) AS ParentProcessGuid
    count(ProcessId) AS ProcessId
    count(ParentProcessId) AS ParentProcessId
    count(Image) AS Image
    count(ParentImage) AS ParentImage
    count(CommandLine) AS CommandLine
    count(ParentCommandLine) AS ParentCommandLine
    count(User) AS User
    count(user) AS user
    count(IntegrityLevel) AS IntegrityLevel
    count(Hashes) AS Hashes
    count(eval(mvcount(ProcessGuid)>1 OR mvcount(ParentProcessGuid)>1)) AS GUID_multiples
    count(eval(lower(host)!=lower(machine_xml))) AS Difference_host_XML
    BY index
| transpose 0 column_name=Champ header_field=index
