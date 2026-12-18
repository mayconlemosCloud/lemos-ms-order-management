<div align="center">

# 🛒 Lemos MS · Order Management

**API de pedidos e produtos em .NET 9, com validação, eventos de domínio e testes.**

![.NET](https://img.shields.io/badge/.NET_9-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-tests-5E1F87?style=for-the-badge)

</div>

---

## ✨ Destaques

- 📣 **Evento de domínio**: criar um pedido publica `PedidoCriadoEvent` por trás de `IEventPublisher` (hoje registra em log; trocar por Kafka ou RabbitMQ é só uma nova implementação)
- ✅ **FluentValidation** separando a validação de pedido e de produto
- 🔁 **AutoMapper** entre modelos e DTOs
- 🗄️ **EF Core** com migrações
- 🪵 **Serilog** para log estruturado
- 🧪 **Testes** de serviços e validadores com xUnit, Moq e FluentAssertions

## 🔄 Fluxo de um pedido

```mermaid
flowchart LR
    C[Cliente] -->|POST /api/pedidos| CT[PedidosController]
    CT --> V{Validator}
    V -->|ok| S[PedidoService]
    S --> R[Repository] --> DB[(SQLite)]
    S --> E[📣 PedidoCriadoEvent]
```

## 📂 Estrutura

| Pasta | Papel |
|---|---|
| `API/Controllers` | 🌐 Pedidos e Produtos |
| `API/Services` | Regras de negócio |
| `API/Repositories` | Acesso a dados (EF Core) |
| `API/Validators` | ✅ Regras de entrada |
| `API/Events` | 📣 Eventos de domínio e publicador |
| `API/Dtos` · `API/Mappings` | Contratos e AutoMapper |
| `API.Tests` | 🧪 Testes de serviços e validadores |

## 🚀 Rodar

```bash
dotnet run --project API
dotnet test
```

---

<div align="center"><sub>Feito por <a href="https://github.com/mayconlemosCloud">Maycon Lemos</a></sub></div>
