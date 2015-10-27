```
# ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.0   4328   748 ?        Ss   05:23   0:00 /bin/sh -c /bin/bash /root/init
root         6  0.0  0.1  20040  2972 ?        S    05:23   0:00 /bin/bash /root/init
root        43  0.0  0.0   4328  1624 ?        S    05:23   0:00 /bin/sh /usr/bin/mysqld_safe
mysql      393  0.2  3.9 894336 81304 ?        Sl   05:23   0:07 /usr/sbin/mysqld --basedir=/usr --datadir=/var/lib/mysq
root       564  0.0  0.2  85200  5640 ?        Ss   05:23   0:00 /usr/sbin/apache2 -k start
root       566  0.0  0.4 430976  8956 ?        Ssl  05:23   0:00 Passenger watchdog
root       570  0.1  0.5 1271464 12120 ?       Sl   05:23   0:05 Passenger core
nobody     579  0.0  0.4 439552  9648 ?        Sl   05:23   0:00 Passenger ust-router
www-data   599  0.0  0.3 1814380 6368 ?        Sl   05:23   0:02 /usr/sbin/apache2 -k start
www-data   600  0.0  0.3 2011004 7228 ?        Sl   05:23   0:03 /usr/sbin/apache2 -k start
root       732  0.0  0.1  20244  3160 ?        S+   05:23   0:00 bash --login
www-data   755  0.0 10.0 494080 206880 ?       Sl   05:24   0:03 Passenger RubyApp: /var/lib/redmine
root      2176  2.2  0.1  20236  3308 ?        Ss   06:22   0:00 /bin/bash
root      2184  0.0  0.1  17492  2092 ?        R+   06:22   0:00 ps aux
```