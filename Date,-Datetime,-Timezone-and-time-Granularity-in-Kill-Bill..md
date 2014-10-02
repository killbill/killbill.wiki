## Overall Concepts of Date, Time and Timezone for Kill Bill

A few general concepts around time in Kill Bill:
* Kill Bill 's granularity is the day, and as a result the system will not invoice for portions of a day.
* Each account in Kill Bill has a default timezone and that timezone is used throughout the system to be able to convert a DateTime into a Date into the account Timezone.
* Kill Bill will internally use UTC for all its Datetime manipulation, but any Date information is interpreted as a Date in the account timezone.


## Mysql Date, DateTime, Timestamp

* Datetime: Storing a date value into a mysql Datetime field is independent of the mysql time_zone. It is stored as a UTC value, and the selected value is always the same, regardless of the mysql timezone.
* Timestamp: Storing a date value into a mysql Timestamp field is dependent of the mysql time_zone. For instance storing the timestamp associated with '2014-10-01T22:43:56.000Z' (1412203436000) into a store configured in PDT (-7), will result in a date of '2014-10-02T05:43:56.000Z'. When selecting the value in the PDT timezone, one will see '2014-10-01 22:43:56', and is switching the time_zone to 'UTC', one will see '2014-10-02T05:43:56.000Z'.


## System Configuration

From an operation point of view, there are different places where timezone may be set:  
1. Server on which Kill Bill runs  
2. JVM setting  
3. Database server  

It is required to have at least the Kill Bill server and/or the JVM timezone setting set to 'UTC'. In addition, it is also mandatory to have the Database timezone set to 'UTC'. Failure to set those properly could lead to strange bugs.

In order to set the Database server to 'UTC', one can use:
``SET GLOBAL time_zone = timezone;``

In order to set the JVM to 'UTC' one can add the following System property:
`-Duser.timezone=UTC`


## [REST APIs](http://docs.kill-bill.org/userguide.html#_rest_api)

KB APIs that accept dates as an argument will allow for the following:
* A fully qualified Datetime (a point in time).
* A Date

If there is a need to convert from a Datetime to a Date, the conversion will occur by specifying the account timezone, so the resulting Date is as seen by the customer. This would for instance be the case when triggering a future invoice by specifying a target Datetime.

If there is a need to convert from a Date to Datetime, this is obviously more subtle as we can't infer the additional precision to compute the time. The Date is always interpreted to be a Date as seen by the customer:
The system will often use an arbitrary reference time in such a way that converting back from that fully qualified Datetime using the account timezone would give us back the original Date provided.

## Behavior:

So what happens if a user is making several subscription changes within the same day? 
In the default mode, Kill Bill will react to changes immediately and trigger a new invoice for each change, which in turn might result in a charge. Let's consider the following case, where there exists 3 monthly plans (Bronze, Silver and Gold), ordered by ascending price:
* Initially, the customer is invoiced for the Bronze, from january 1st to feb 1st. By default a payment would also be made.
* On January 1st again, the customer changes its mind and moves to Silver. A new invoice is generated that will credit the full month --including the day of january 1st-- and the new plan is now invoiced from january 1st to february 1st and the credit generated is immediately used, so in the end the customer is really only invoiced for the difference of the price between the 2 plans; Additionally, a new payment is made for that amount.
* If now the customer changes its plan on Jan 2nd, the portion from January 1st to January 2nd will be invoiced for the Silver plan and the portion from January 2nd to February 1st will be invoiced for the Gold plan.

From an entitlement point of view, the system will reflect the current plan and therefore two different calls to retrieve the plan information on January 1st may lead to different results since there was a change of plan during that day.

## Data Abstraction Layer:

The Kill Bill database schema relies on the Datetime SQL abstraction. Unlike the timestamp, those Datetime represent a date with time but do not specify a timezone information, and so the interpretation will depend upon the time zone of the database server. Since Kill Bill will store those Datetime in UTC, it is mandatory to have the database configured in UTC.



