# Фрагменты настроек (не полные конфигурации)

## R15 — локальная политика предпочтения Ламаса

```cisco
route-map LAMAS_PREF permit 10
 set local-preference 200
!
router bgp 1001
 address-family ipv4
  neighbor 172.20.20.6 route-map LAMAS_PREF in
```

`route-map`: принимает все входящие префиксы от R21 и устанавливает LOCAL_PREF 200.

## R18 — Multipath

```cisco
router bgp 2042
 address-family ipv4
  maximum-paths 2
```

`maximum-paths 2`: допускает два подходящих eBGP-пути в RIB.

## Триада — подтверждённые принципы RR

- R23 и R26 — RR, общий `bgp cluster-id 10.50.255.100`.
- Клиенты R24 и R25 настроены на обоих RR командой `neighbor <IP> route-reflector-client` в IPv4 AF.
- R23 ↔ R26 сохраняют обычную iBGP-сессию.
- Прямое R24↔R25 удалено.

Это **не восстановленные полные команды**, а сведения о применённых настройках. Перед публикацией полного конфига экспортировать его из устройств.
