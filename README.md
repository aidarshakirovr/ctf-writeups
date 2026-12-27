# CTF Writeups

Разборы практических машин [Hack The Box](https://www.hackthebox.com/) с позиции защитника (blue team). По каждой машине показана цепочка атаки на реальном выводе команд, а основной акцент сделан на том, **как такую атаку обнаружить и как от неё защититься**.

**Автор:** Айдар Шакиров — системный администратор и DevOps-инженер, развиваюсь в направлении информационной безопасности. Опыт эксплуатации инфраструктуры использую, чтобы разбирать атаки со стороны защиты: какие следы они оставляют в логах и какие меры их предотвращают.

## Разборы

| Машина | Сложность | ОС | Тема | Разбор |
|--------|-----------|----|------|--------|
| Appointment | Very Easy | Linux | Обход аутентификации через SQL-инъекцию | [htb/appointment.md](htb/appointment.md) |
| Sequel | Very Easy | Linux | MariaDB с root без пароля, доступной из сети | [htb/sequel.md](htb/sequel.md) |
| Responder | Very Easy | Windows | RFI → перехват NTLMv2 → подбор пароля → WinRM | [htb/responder.md](htb/responder.md) |

## TryHackMe

| Трек | Прогресс | Статус | Трекинг |
|------|----------|--------|---------|
| Вводные комнаты | 3 комнаты: Offensive Security Intro, Security Analyst Intro, Introduction to SIEM | пройдено | [tryhackme/advent-of-cyber-2026.md](tryhackme/advent-of-cyber-2026.md) |
| Advent of Cyber 2026 | Warmup + 24/24 дней | завершён | [tryhackme/advent-of-cyber-2026.md](tryhackme/advent-of-cyber-2026.md) |
| Sidequests 2026 | 3 комнаты: SQ1: The Unwinnable Game, SQ2: Box Office, SQ3: Doctors Orders | пройдено | [tryhackme/advent-of-cyber-2026.md](tryhackme/advent-of-cyber-2026.md) |

Трекинг без флагов и решений: публичные названия комнат и практический фокус с позиции защиты.

## Структура разбора

1. Краткое описание машины
2. Разведка (nmap)
3. Вектор атаки
4. Флаг
5. **Как обнаружить (Detection)**
6. **Как закрыть (Remediation)**

> Все действия выполнялись в рамках учебной лаборатории Hack The Box на выделенных машинах. IP-адреса в разборах заменены на `<IP>` (цель) и `<ATTACKER_IP>` (машина атакующего), так как они меняются при каждом запуске.
