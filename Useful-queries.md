```
select
  record_id
, queue_name
, creating_owner
, created_date
, effective_date
, processing_available_date
, processing_state
, processing_owner
from notifications_history
where 1 = 1
and date_format(effective_date, '%Y-%m-%d') = '2013-11-01'
and search_key1 = 1234
order by effective_date
;
```