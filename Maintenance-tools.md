# 1.How to report a bug in SF.
    
    We have verified this issue as a code defect and we are working on this fix.

# 2.Adhoc Report
1) Use between to instead of isn't less than and lsn't large than.
   Isn't large than the timestamp is end with 00:00:00, this means isn't large than date field lost one day, and lead to the queried out date is lost.

2) Logic filter
   This is a known issue that the logic filter will be set to default value.


# 3. EDMS
## A. Timeout
1. Web service timeout is 20 seconds by default. When uploading or downloading multiple large files, it most likely beyond 20 seconds. To avoid it, we suggest extending the EDMS web service timeout to 120 seconds. See detail below:
1. Stop all the services, BIZ, WEB and CFMX services. 
2. Open ServerConfig.properties of av.web and av.biz servers from {av.biz|av.web}\conf\av 
3. Find the line below and change the value to 180 
   av.edms.ws.timeout.seconds=180 
   (If there is no any finding for the EDMS web service timeout in the server configuration file, then please add it.)
4. Restart BIZ, WEB and CFMX services.
