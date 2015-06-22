```
-- Notifications
select
  n.record_id q_r_id
, SUBSTRING_INDEX(n.queue_name, ':', -1) queue_name
, n.creating_owner
, n.created_date
, n.effective_date
, n.processing_available_date
/*, n.processing_state */
, n.processing_owner
, n.user_token
from notifications_history n
where 1 = 1
and n.processing_state = 'PROCESSED'
and date_format(n.effective_date, '%Y-%m-%d') = '2013-11-01'
and n.search_key1 = 7497
order by n.effective_date
;


-- Bus events
select
  b.record_id b_r_id
, SUBSTRING_INDEX(b.class_name, '.', -1) class_name
, b.creating_owner
, b.created_date
, b.processing_available_date
/*, b.processing_state */
, b.processing_owner
, b.user_token
from bus_events_history b
where 1 = 1
and b.processing_state = 'PROCESSED'
and date_format(b.created_date, '%Y-%m-%d') = '2013-11-01'
and b.search_key1 = 7497
order by b.created_date
;


-- Bus events triggered by notifications
select
  n.record_id q_r_id
, b.record_id b_r_id
, SUBSTRING_INDEX(n.queue_name, ':', -1) queue_name
, SUBSTRING_INDEX(b.class_name, '.', -1) class_name
, n.creating_owner
, n.effective_date
, b.processing_owner
, b.processing_available_date
/*, n.processing_state
, n.created_date
, n.processing_owner
, n.processing_available_date
, n.user_token
, b.creating_owner
, b.created_date
, b.processing_state
, b.user_token
, b.event_json */
from notifications_history n
join bus_events_history b on n.future_user_token = b.user_token
where 1 = 1
and n.processing_state = 'PROCESSED'
and b.processing_state = 'PROCESSED'
and date_format(n.effective_date, '%Y-%m-%d') = '2013-11-01'
and date_format(b.created_date, '%Y-%m-%d') = '2013-11-01'
and n.search_key1 = 7497
and b.search_key1 = 7497
order by n.effective_date, q_r_id, b.processing_available_date, b_r_id
;


-- Subscription events
select
  se.record_id
, se.subscription_id
, se.event_type
, se.user_type
, se.requested_date
, se.effective_date
, se.plan_name
, se.phase_name
from subscription_events se
where 1 = 1
and se.is_active = 1
and se.account_record_id = 7497
order by se.subscription_id, se.effective_date
;


-- AST (Analytics)
select
  subscription_id
, date(requested_timestamp) ts
, event
, next_slug
, next_service
, next_state
, next_start_date
, next_end_date
/*, created_by*/
from analytics_subscription_transitions
where 1 = 1
and account_record_id = 7497
order by subscription_id, record_id
;
```