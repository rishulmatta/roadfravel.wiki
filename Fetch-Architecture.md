## Server Side 
At the node.js end there is an elastic search helper which helps to fomr the request from the linear array of applied filters.
Here a logic for recurring pools is applied. It takes into account two things:
1. Validity Date is the name of the filter which searches for recurring pools , stored in the index under an attribute named **validitydate**
1. Recur type is the kind of recurring , right now only two are supported , stored under **recurtype**
  1. On week ends
  1. On week days


The way logic is implemented:

## Pre-filtering : 
For each fetch that is done a range filter is applied which checks for recurring pools which are valid upto a date greater then the present date along with the geo filter. To this we have one hack : for one time pools **validitydate** used to be null but now we store it same as the value of **planneddate** earlier it was null because of which we were getting old one time records too. 

Now this gets tricky when a user applies a date filter. Date filter applies on **planneddate **attribute and in case of recurring pools this field is null. So a logic is written : 
To check that is **planneddate **filter is there then apply recurring filter i.e. **validitydate **filter as OR with this filter.

planneddate is null for recurring pools so we put in two filters one is the one time pool which has plannedddate and recurring type which has null for planneddate.  Below lines can be found in elastic-search-filter-handler.js

    newObj.bool.should.push({"range":filter.bool.must[index]["range"]});
    newObj.bool.should.push({"constant_score":{"filter": {"missing" : { "field" : "planneddate" }  } }}});
            



## Post-filtering
Now once recurring and normal one time pools are recovered the challenge is to see if the selected date is a weekday or a weekend. During fetch an extra array is sent only when planneddate filter is applied its name is postQueryFilter.
The filters passed in this array will be applied post the results have been fetched from elastic search.
Hence here we check if the selected date by the user is a wd or we i.e. a weekday or a weekend.