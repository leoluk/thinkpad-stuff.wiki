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
   NO   | T440s (20AQS00600) | Intel(R) Core(TM) i5-4200U CPU @ 1.60GHz  | GJET64WW (2.14) | 2013-11-12 |    1.9    |     YES     |      NO       |   3.12.8
   NO   | T440p (20ANCTO1WW) | Intel(R) Core(TM) i7-4800MQ CPU @ 2.70GHz | GLET65WW (2.19) | 2014-01-14 |    1.8    |     YES     |      NO       |   3.13.2
   NO   | T440p (20AWS02A00) | Intel(R) Core(TM) i7-4800MQ CPU @ 2.70GHz | GLET43WW (1.18) | 2013-04-12 |    1.8    |     YES     |      NO       |   3.12.9
  NO   | T440p (20AN009DGE) | Intel(R) Core(TM) i7-4700MQ CPU @ 2.40GHz  | GLET68WW (2.22) | 2014-24-03 | 1.8    |     NO      |  YES         |   3.13.0-36-generic

To be able to install Linux you might have to add the boot/kernel flag `-nomodetest`.
Some documentation on this issue:

german:
* http://www.heise.de/open/artikel/UEFI-Linux-kann-aktuelle-Thinkpads-beschaedigen-2105920.html

english:
* https://plus.google.com/+MarcMERLIN/posts/4RDPCGYCDWq
* https://docs.google.com/document/d/1hFTArhNbmpmEBRkwRg0DMbEzLBCl43F1HXoXtJ8cm0k/
* https://plus.google.com/+TheodoreTso/posts/RE597P95mBn
* http://www.ubuntu.com/certification/desktop/make/Lenovo/?query=&category=Laptop&level=Any&release=
* https://forums.lenovo.com/t5/Linux-Discussion/T540p-BIOS-reliably-bricks-when-installing-Linux/td-p/1390853
