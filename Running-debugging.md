# Possible Problem
A problem I faced trying to run this solution, that might present itself on any solution cloned, is that one or more projects throw an `System.IO.IOException` trying to bind to some TCP-port.
This can be solved quite simply, at least in Windows, by following the steps below.
* Start _**Windows PowerShell**_ as an **Administrator**
* Execute `netsh interface ipv4 show excludedportrange protocol=tcp`
* Examine the solution's `launchSettings.json` and make sure none of the ports used are in any excluded range.
* Change the port numbers that is in any excluded range.
* Rebuild the solution.
* Done.
