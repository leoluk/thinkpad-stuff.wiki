this page should track the (un)affected models of the issue that booting linux may brick UEFI thinkpads.

all of the required information can be gathered with the following two tools (if you booted linux successfully ;)

<code>
uname -r
</code>

<code>
dmidecode --type 0,1
</code>

please add your model information to the table.

bricked | model              |             CPU        | BIOS version     | BIOS date | FW version | UEFI booted | secure booted | linux version
--------|--------------------|------------------------|------------------|------------|-----------|-------------|---------------|--------------
   NO   | T440s (20AQS00600) | Intel(R) Core(TM) i5-4200U CPU @ 1.60GHz | GJET64WW (2.14 ) | 2013-11-12 |    1.9    |     YES     |      NO       |   3.12.8
