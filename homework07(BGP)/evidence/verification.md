# Проверочные выводы Cisco IOS (выдержки из лаборатории)

## R25 — Route Reflection

```text
BGP routing table entry for 10.20.255.24/32
Paths: (2 available, best #2, table default)
2042
  10.50.255.24 (metric 20) from 10.50.255.23
  Originator: 24.24.24.24, Cluster list: 10.50.255.100
2042
  10.50.255.26 (metric 10) from 10.50.255.26
  valid, internal, best
```

## R25 — при отключении сессии к R26

```text
10.50.255.23  AS520  State/PfxRcd 7
10.50.255.26  AS520  Idle (Admin)
BGP routing table entry for 10.20.255.24/32
Paths: (1 available, best #1)
2042
  10.50.255.24 (metric 20) from 10.50.255.23
  Originator: 24.24.24.24, Cluster list: 10.50.255.100
Routing entry for 10.20.255.24/32
  Known via "bgp 520", distance 200
  * 10.50.255.24, from 10.50.255.23
```

## R25 — IP-проверки

```text
ping 10.10.255.14 source Loopback0 -> !!!!!, 5/5
ping 10.20.255.24 source Loopback0 -> !!!!!, 5/5
ping 10.70.255.22 source Loopback0 -> !!!!!, 5/5
ping 10.60.255.21 source Loopback0 -> !!!!!, 5/5
Source: 10.50.255.25
```

## R14 — Local Preference (нормальное состояние)

```text
10.50.255.0/24: 2 available, best #1
301 520 via 10.10.255.15 from 10.10.255.15 localpref 200 internal best
101 520 via 172.20.20.2 from 172.20.20.2 localpref 100 external
```

## R15 — потеря Ламаса

```text
172.20.20.6 AS301 Idle (Admin)
10.50.255.0/24: 1 available best #1
101 520 via 10.10.255.14 from 10.10.255.14 localpref 100 internal best
Routing entry for 10.50.255.0/24: via 10.10.255.14; BGP distance 200
```

## R18 — Multipath, GRT, CEF

```text
show ip bgp
*m 10.10.0.0/16  172.20.20.10   520 301 1001 i
*>                 172.20.20.14   520 301 1001 i

show ip route 10.10.0.0
Routing entry for 10.10.0.0/16
Known via "bgp 2042", distance 20
172.20.20.14, traffic share count is 1
172.20.20.10, traffic share count is 1

show ip cef 10.10.0.0/16 detail
10.10.0.0/16, epoch 0, flags [rib only nolabel, rib defined all labels], per-destination sharing
  recursive via 172.20.20.10
    attached to Ethernet0/2
  recursive via 172.20.20.14
    attached to Ethernet0/3
```

## R18 — отключение R24 и восстановление

```text
neighbor 172.20.20.10 shutdown
%BGP-5-ADJCHANGE: neighbor 172.20.20.10 Down Admin. shutdown
10.10.0.0/16 via 172.20.20.14 best
10.50.255.0/24 via 172.20.20.14 best
10.60.255.21/32 via 172.20.20.14 best
10.70.255.22/32 via 172.20.20.14 best
192.168.127.0/24 via 172.20.20.14 best
ping 10.10.255.14 source Loopback0: 5/5, 100%
no neighbor 172.20.20.10 shutdown
%BGP-5-ADJCHANGE: neighbor 172.20.20.10 Up
```

Сокращены заголовки, промежуточные диагностические строки и время. Значения маршрутов, атрибутов и результатов соответствуют выводам пользователя; не являются полным сырым дампом CLI.
