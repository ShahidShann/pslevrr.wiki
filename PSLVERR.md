# Error response
PSLVERR is used to indicate an error condition on an APB transfer. Error conditions can occur in both write and read transactions. PSLVERR will be considered valid during the last cycle of an APB transfer, that is in the **access phase** when **PSEL**, **PENABLE**, and **PREADY** signals will be **HIGH**. PSLVERR can be used in order to determine any of the invalid data being written or being read during the transfers. It is recommended, but not mandatory, that you drive PSLVERR low when it is not being sampled. That is, when any of **PSEL**, **PENABLE**, or **PREADY** are **LOW**.

So now let us consider a master and slave. We will select slave using **PSEL** and check **PENABLE** and then **PREADY=1** and then slave is ready. Let's say we are doing write operation, so master will send the data to slave and that data will come to slave when **PREADY=1**,**PENABLE=1** and **PSEL=1**, and at that time we can see in the graph that slave takes some time for **PSLEVRR** which occurs at the same time when **PREADY=1**. When **PSEL=1** and **PENABLE=1** that's the time when slave captures the data. So what will the possible things that cause an error?

1. When we are trying to write into a location which is only readable(Read only).

2. The location is protectable and everybody doesn't have permissions to write into the particular location.

3. The slave which is trying to read from an address doesn't belong to that slave.
