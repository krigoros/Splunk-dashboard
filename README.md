# Splunk-dashboard


index="servers"
sourcetype="XmlWinEventLog"
source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
| eval h=lower(host), c=lower(Computer)
| eventstats dc(c) AS NbComputerParHost BY h
| where h!=c
| eval Diagnostic=case(
    mvindex(split(h,"."),0)!=mvindex(split(c,"."),0),
        "Noms de machines différents",
    like(h,"%.%") AND like(c,"%.%"),
        "Suffixes DNS différents",
    true(),
        "Nom court et FQDN")
| stats count AS Evenements
    dc(h) AS NbHost
    dc(c) AS NbComputer
    max(NbComputerParHost) AS MaxComputerParHost
    BY Diagnostic
