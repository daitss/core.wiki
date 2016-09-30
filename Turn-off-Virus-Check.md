Occasionally, there is a problem with clamd that prevent packages being archived. If production staffs confirm this is false positive, one way is to  set up DAITSS to not use clamd, this is done by setting the clamd to false in the daitss config file, like the following

viruscheck.fda.org:

    clamd:                       false

Please make sure to 1) stop daitss processes, 2) change the daitss config file to not perform virus check, 3) start daitss and 4) resubmit the packages.

After the problem packages ingested, please revert the daitss config file to perform virus check and restart daitss.