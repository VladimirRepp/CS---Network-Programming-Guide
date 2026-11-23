# Шпаргалка: Введение в сети (C# / .NET)

## 1. DNS — получение IP-адресов по имени хоста

**Что это:** DNS (Domain Name System) переводит человекочитаемые имена (например, `google.com`) в IP-адреса. Класс `System.Net.Dns` позволяет делать это из кода.

**Ключевые методы:**
- `Dns.GetHostAddresses(hostName)` — возвращает массив `IPAddress[]` (все адреса узла).
- `Dns.GetHostEntry(hostName)` — возвращает `IPHostEntry` (имя + все адреса + алиасы).

**Пример:**
```csharp
using System.Net;

IPAddress[] addresses = Dns.GetHostAddresses("google.com");
foreach (var ip in addresses)
    Console.WriteLine(ip);           // 142.250.x.x, 2a00:1450:...
```

> Если имя не резолвится — бросается `SocketException`. Оборачивайте в `try/catch`.

---

## 2. Ping — проверка доступности узла

**Что это:** ICMP-эхо-запрос. Класс `System.Net.NetworkInformation.Ping` позволяет проверить, отвечает ли узел, и замерить время отклика (RTT).

**Пример:**
```csharp
using System.Net.NetworkInformation;

using var ping = new Ping();
PingReply reply = ping.Send("8.8.8.8", timeout: 2000);

Console.WriteLine($"Status: {reply.Status}");   // Success
Console.WriteLine($"RTT: {reply.RoundtripTime} ms");
```

**Что важно:** `reply.Status` может быть `Success`, `TimedOut`, `DestinationHostUnreachable` и т.д. Ответ `Success` — узел доступен. ICMP часто блокируется фаерволами, поэтому «нет ответа» ≠ «узел выключен».

---

## 3. Сетевая конечная точка (Endpoint)

**Что это:** Пара **IP-адрес + порт**, однозначно определяющая процесс на узле.

**Классы:**
- `System.Net.IPEndPoint` — IP + порт (например, `192.168.1.10:8080`).
- `System.Net.DnsEndPoint` — хост-имя + порт (например, `example.com:443`), DNS-резолв произойдёт при подключении.

**Пример:**
```csharp
using System.Net;

var ep = new IPEndPoint(IPAddress.Parse("127.0.0.1"), 8080);
Console.WriteLine(ep.Address);   // 127.0.0.1
Console.WriteLine(ep.Port);      // 8080

var dnsEp = new DnsEndPoint("example.com", 443);
Console.WriteLine(dnsEp.Host);   // example.com
```

---

## 4. Семейство адресов (AddressFamily)

**Что это:** `System.Net.Sockets.AddressFamily` — тип адреса: `InterNetwork` (IPv4), `InterNetworkV6` (IPv6), `Unix` и др.

**Пример:**
```csharp
using System.Net;
using System.Net.Sockets;

IPAddress v4 = IPAddress.Parse("192.168.0.1");
IPAddress v6 = IPAddress.Parse("::1");

Console.WriteLine(v4.AddressFamily);   // InterNetwork
Console.WriteLine(v6.AddressFamily);   // InterNetworkV6
```

**Как получить только IPv4:**
```csharp
var ipv4 = Dns.GetHostAddresses("google.com")
              .Where(a => a.AddressFamily == AddressFamily.InterNetwork)
              .ToArray();
```

---

## 5. TcpClient — установка TCP-соединения

**Что это:** Класс `System.Net.Sockets.TcpClient` устанавливает TCP-соединение с сервером. В этом модуле — **только подключение, без обмена данными**.

**Пример (подключение без данных):**
```csharp
using System.Net.Sockets;

using var client = new TcpClient();
try
{
    client.Connect("example.com", 80);
    Console.WriteLine($"Connected: {client.Connected}");
    Console.WriteLine($"Local endpoint:  {client.Client.LocalEndPoint}");
    Console.WriteLine($"Remote endpoint: {client.Client.RemoteEndPoint}");
}
catch (SocketException ex)
{
    Console.WriteLine($"Connection failed: {ex.SocketErrorCode}");
}
```

**Ключевое:**
- `Connect(host, port)` — синхронное подключение.
- `client.Connected` — флаг состояния (не абсолютно надёжен, но для учебной демонстрации годится).
- `client.Client.LocalEndPoint` / `RemoteEndPoint` — фактические конечные точки соединения.

---

## Сводная таблица

| Задача | Класс/метод |
|---|---|
| Имя → IP | `Dns.GetHostAddresses` / `Dns.GetHostEntry` |
| Проверка связи | `Ping.Send` → `PingReply.Status` |
| Конечная точка | `IPEndPoint`, `DnsEndPoint` |
| Семейство адресов | `AddressFamily.InterNetwork` / `InterNetworkV6` |
| TCP-соединение | `TcpClient.Connect` |

---
