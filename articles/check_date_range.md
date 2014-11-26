```python
from datetime import timedelta, datetime
# 判断时间是在本周还是上周
def daterange(start_date, end_date):
    l = []
    for n in range(int ((end_date - start_date).days)):
        #yield start_date + timedelta(n)
        l.append(start_date + timedelta(n))
    return l

date = datetime.today()

current_week_start = date - timedelta(days=date.weekday(), hours=date.hour, minutes=date.minute, seconds=date.second)
current_week_end = current_week_start + timedelta(7)
last_week_start = current_week_start - timedelta(7)
last_week_end = current_week_start

this_week = daterange(current_week_start, current_week_end)
last_week = daterange(last_week_start, last_week_end)
for t in this_week:
    print t
print "-"*100
for t in last_week:
    print t

if this_week[0] < date < this_week[-1]:
    print 'in this week'
date2 = datetime(2014,11,18)
if last_week[0] < date2 < last_week[-1]:
    print 'in last week'
```
