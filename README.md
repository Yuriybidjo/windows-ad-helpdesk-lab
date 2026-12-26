# windows-ad-helpdesk-lab
Enterprise Active Directory Lab &amp; Help Desk Ticket Documentation (Windows Server 2022 + Windows 10)
Corporate Active Directory & Help Desk Lab

Практичний лабораторний стенд для відпрацювання навичок інженера Help Desk / Service Desk та Junior System Administrator у середовищі Windows Server 2022 та Windows 10 Pro.

1. Архітектура та мережева топологія

Стенд розгорнуто на базі гіпервізора Oracle VirtualBox в ізольованій підмережі NatNetwork (10.0.2.0/24, шлюз за замовчуванням 10.0.2.1).

Роль / Назва ВМ	Операційна система	Ім'я хоста	IPv4-адреса	Основні служби та ролі
Контролер домену
	Windows Server 2022	DC-01	10.0.2.10	Active Directory (AD DS), DNS Server (corp.local)
Клієнтська станція
	Windows 10 Pro	WIN10-CLIENT01	10.0.2.20	Доменний клієнт, тестування GPO та прав користувачів


2. Структура Active Directory (corp.local)

Для імітації реальної корпоративної інфраструктури та дотримання принципу найменших привілеїв (Principle of Least Privilege) створено ієрархію підрозділів (OU):
• Corp-HQ
	• Employees (IT тощо) — облікові записи звичайних співробітників (наприклад, amercer).
	• Admins — окремі привілейовані облікові записи для адміністративних задач (наприклад, adm-amercer).
	• Workstations — робочі станції співробітників (WIN10-CLIENT01), на які націлюються групові політики.

3. Структура репозиторію

• /tickets — документовані кейси технічної підтримки за стандартом: Опис інциденту → Діагностика → Кроки вирішення → Перевірка.
• /scripts — PowerShell-скрипти для автоматизації рутинних завдань AD та мережевої діагностики.

4. Журнал виконаних кейсів (Help Desk Tickets)

• Ticket #001: Приєднання робочої станції WIN10-CLIENT01 до домену corp.local та усунення конфлікту IP-адрес (Duplicate IP у підмережі NatNetwork). (У процесі документування)
