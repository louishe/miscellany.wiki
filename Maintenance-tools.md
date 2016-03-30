# 1.How to report a bug in SF.
    
    We have verified this issue as a code defect and we are working on this fix.

# 2.Adhoc Report
1) Use between to instead of isn't less than and lsn't large than.
   Isn't large than the timestamp is end with 00:00:00, this means isn't large than date field lost one day, and lead to the queried out date is lost.

2) Logic filter
   This is a known issue that the logic filter will be set to default value.
