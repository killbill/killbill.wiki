## Renaming a database

Generate and run the following script (update `@d1` and `@d2` as needed):

```
cat<<eos | mysql -N -uroot -p
set @d1='killbill_old', @d2='killbill_new';

select concat('rename table ', @d1, '.', table_name, ' to ', @d2, '.', table_name, ';') as ''
from information_schema.tables 
where table_schema=@d1
eos
```
