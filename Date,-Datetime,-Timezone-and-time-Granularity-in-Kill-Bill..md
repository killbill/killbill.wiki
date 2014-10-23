## Overall Concepts of Date, Time and Timezone for Kill Bill

A few general concepts around time in Kill Bill:
* Kill Bill 's granularity is the day, and as a result the system will not invoice for portions of a day.
* Each account in Kill Bill has a default timezone and that timezone is used throughout the system to be able to convert a DateTime into a Date into the account Timezone.
* Kill Bill will internally use UTC for all its Datetime manipulation, but any Date information is interpreted as a Date in the account timezone.


## Mysql Date, DateTime, Timestamp

We are only relying on date and datetime which are not sensitive to the mysql timezone setting:
* Datetime: Storing a Datetime value into a mysql relies on `datetime` which is independent of the mysql time_zone. It is stored as a UTC value, and the selected value is always the same, regardless of the mysql timezone.
* LocalDate: Storing a LocalDate value into a mysql relies on `date` which is also dependent of the mysql time_zone.

## System Configuration

From an operation point of view, there are different places where timezone may be set:  
1. Server on which Kill Bill runs  
2. JVM setting  
3. Database server  

It is required to have Kill Bill runs in UTC for correct serialization of DateTime/LocalDate. Actually in java there is not UTC timezone setting but instead 'GMT'. In a first approximation we will consider those identical, even though they are not and could lead to some rare issues.

When Kill Bill starts, it will override the default timeone if this one was specified as a system property with something different than GMT. The code will log a WARN message and proceed to do so, to avoid issues later down the road.

## [REST APIs](http://docs.kill-bill.org/userguide.html#_rest_api)

KB APIs that accept dates as an argument will allow for the following:
* A fully qualified Datetime (a point in time).
* A Date

If there is a need to convert from a Datetime to a Date, the conversion will occur by specifying the account timezone, so the resulting Date is as seen by the customer. This would for instance be the case when triggering a future invoice by specifying a target Datetime.

If there is a need to convert from a Date to Datetime, this is obviously more subtle as we can't infer the additional precision to compute the time. The Date is always interpreted to be a Date as seen by the customer, that is in the account timezone.

The system will often use an arbitrary reference time in such a way that converting back from that fully qualified Datetime using the account timezone would give us back the original Date provided.

## Behavior:

So what happens if a user is making several subscription changes within the same day? 
In the default mode, Kill Bill will react to changes immediately and trigger a new invoice for each change, which in turn might result in a charge. Let's consider the following case, where there exists 3 monthly plans (Bronze, Silver and Gold), ordered by ascending price:
* Initially, the customer is invoiced for the Bronze, from january 1st to feb 1st. By default a payment would also be made.
* On January 1st again, the customer changes its mind and moves to Silver. A new invoice is generated that will credit the full month --including the day of january 1st-- and the new plan is now invoiced from january 1st to february 1st and the credit generated is immediately used, so in the end the customer is really only invoiced for the difference of the price between the 2 plans; Additionally, a new payment is made for that amount.
* If now the customer changes its plan on Jan 2nd, the portion from January 1st to January 2nd will be invoiced for the Silver plan and the portion from January 2nd to February 1st will be invoiced for the Gold plan.

From an entitlement point of view, the system will reflect the current plan and therefore two different calls to retrieve the plan information on January 1st may lead to different results since there was a change of plan during that day.


