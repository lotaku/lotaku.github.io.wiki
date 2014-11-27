###jinja2 时间显示过滤

```python
@contextfilter
def humanize_datetime(context, value):
    """
    Finds the difference between the datetime value given and now()
    and returns appropriate humanize form
    """
 
    request = context['request']
    
    user = None
    if request.user.username:
        try: 
            user = request.user.get_profile()
        except:
            pass
        
    # timezone
    default_timezone = settings.HARDTREE_SERVER_DEFAULT_TIMEZONE
    try:
        conf = ModuleSetting.get('default_timezone')[0]
        default_timezone = conf.value
    except:
        pass
     
    try:
        conf = ModuleSetting.get('default_timezone', user=user)[0]
        default_timezone = conf.value
    except Exception:
        default_timezone = getattr(settings, 'HARDTREE_SERVER_TIMEZONE')[default_timezone][0]
        
    all_timezones = getattr(settings, 'HARDTREE_SERVER_TIMEZONE', [(1, '(GMT-11:00) International Date Line West')])
    title = all_timezones[int(default_timezone)][1]
    GMT = title[4:10] # with sign e.g. +06:00
    sign = GMT[0:1] # + or -
    hours = int(GMT[1:3]) # e.g. 06
    mins = int(GMT[4:6])

    #由于我们保存进数据库的时间是北京时间，先减去8小时，再安装设置的时区加减GMT时差
    value = value - timedelta(hours=8)

    now = datetime.utcnow()

    if value:
        if sign == "-":
            value = value - timedelta(hours=hours, minutes=mins)
            now = now - timedelta(hours=hours, minutes=mins)
        else:
            value = value + timedelta(hours=hours, minutes=mins)
            now = now + timedelta(hours=hours, minutes=mins)
    
    if isinstance(value, timedelta):
        delta = value
    elif isinstance(value, datetime):
        delta = now - value
    else:
        delta = None

    date = datetime.utcnow()

    current_week_start = date - timedelta(days=date.weekday(), hours=date.hour, minutes=date.minute, seconds=date.second)
    current_week_end = current_week_start + timedelta(7)

    last_week_start = current_week_start - timedelta(7)
    last_week_end = current_week_start

    yesterday_end = datetime.today().replace(hour=0, minute=0, second=0, microsecond=0)
    yesterday_start = yesterday_end - timedelta(days=1)

    today_start = yesterday_end
    
    total_seconds = delta.total_seconds()
    if delta:
        if total_seconds < 60:
            return _("a moment ago")                            # a moment ago
        elif 60<= total_seconds < 3600:
            return str(delta.seconds/60) + _(" minutes ago")    # 29 minutes ago
        elif 3600 <= total_seconds < 7200 :
            return _("1 hour ago")                              # 1 hour ago
        elif 7200 <= total_seconds and today_start < value:
            return str(delta.seconds / 3600 ) + _(" hours ago") # 3 hours ago

        if value < last_week_start:                                      # May 15, 17:55               
            month = None
            if value.strftime("%b") == 'Jan':
                month = _("Jan")
            elif value.strftime("%b") == 'Feb':
                month = _("Feb")
            elif value.strftime("%b") == 'Mar':
                month = _("Mar")
            elif value.strftime("%b") == 'Apr':
                month = _("Apr")
            elif value.strftime("%b") == 'May':
                month = _("May")
            elif value.strftime("%b") == 'Jun':
                month = _("Jun")
            elif value.strftime("%b") == 'Jul':
                month = _("Jul")
            elif value.strftime("%b") == 'Aug':
                month = _("Aug")
            elif value.strftime("%b") == 'Sep':
                month = _("Sep")
            elif value.strftime("%b") == 'Oct':
                month = _("Oct")
            elif value.strftime("%b") == 'Nov':
                month = _("Nov")
            elif value.strftime("%b") == 'Dec':
                month = _("Dec")
            return month + value.strftime(" %d, %H:%M")

        elif yesterday_start < value < yesterday_end:
            return _("yesterday")                                     # yesterday
        elif current_week_start < value < current_week_end:           # Wednesday
            if value.strftime("%A") == 'Monday':
                return _("Monday")
            elif value.strftime("%A") == 'Tuesday':
                return _("Tuesday")
            elif value.strftime("%A") == 'Wednesday':
                return _("Wednesday")
            elif value.strftime("%A") == 'Thursday':
                return _("Thursday")
            elif value.strftime("%A") == 'Friday':
                return _("Friday")
            elif value.strftime("%A") == 'Saturday':
                return _("Saturday")
            elif value.strftime("%A") == 'Sunday':
                return _("Sunday")
        elif last_week_start < value < last_week_end:        # Last Wednesday
            if value.strftime("%A") == 'Monday':
                return _("Last Monday")
            elif value.strftime("%A") == 'Tuesday':
                return _("Last Tuesday")
            elif value.strftime("%A") == 'Wednesday':
                return _("Last Wednesday")
            elif value.strftime("%A") == 'Thursday':
                return _("Last Thursday")
            elif value.strftime("%A") == 'Friday':
                return _("Last Friday")
            elif value.strftime("%A") == 'Saturday':
                return _("Last Saturday")
            elif value.strftime("%A") == 'Sunday':
                return _("Last Sunday")
        # elif delta.seconds > MOMENT:
        #     return str(delta.seconds/60) + _(" minutes ago")    # 29 minutes ago
        # elif delta.seconds >= 7200:
        #     return str(delta.seconds / 3600 ) + _(" hours ago") # 3 hours ago
        # elif delta.seconds >= 3600:
        #     return _("1 hour ago")                              # 1 hour ago
        # else:
        #     return _("a moment ago")                            # a moment ago
        return djangodate(value)
    else:
        return str(value)

register.filter('humanize_datetime', humanize_datetime)
```


