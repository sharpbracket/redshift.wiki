paste this script into `~/.config/redshift.conf` otherwise into `~/.config/redshift/redshift.conf`

```
[redshift]
temp-day=5800 
temp-night=3500
brightness-day=1
brightness-night=0.72
dawn-time=5:00-6:00
dusk-time=19:30-20:00
gamma=0.750:0.750:0.750
transition=1
adjustment-method=randr
location-provider=manual
[manual]
lat=%yourLocation%
lon=%yourLocation%
```

[Find the coordinates of your city](https://www.latlong.net/countries.html)