*** Inserting a meeting
Parameters: object with one meeting information
Return value: 0/1 success/error
InsertOneRecord(onemeeting)-> onemeeting.day, onemeeting.city etc

*** Selection of meeting
Parameter: URL, mid, (day, time and address), crowdapproved=0/<3, same for the disapproved

***updating a meeting
Parameter: (id, time, day, address)-> increase the crowdapproved by 1 (same for disapproved, only the mid )

***deleting a meeting
Parameter will be id or url
