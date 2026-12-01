<h1 align="center">Luis Filipe Rezende</h1>

<p align="center">
  Desenvolvedor back-end <b>C# / .NET</b> · Rio de Janeiro, RJ<br>
  Tecnólogo em Análise e Desenvolvimento de Sistemas (UNISUAM)
</p>

<p align="center">
  <a href="https://luisfiliperezende.vercel.app/"><img src="https://img.shields.io/badge/Portfólio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfólio"/></a>
  <a href="https://www.linkedin.com/in/luis-filipe-rezende/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:luis.filipe16301@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"/></a>
</p>

---

### Sobre mim

Por dois anos fui o único desenvolvedor da VidrosRio, mantendo em produção o ERP da empresa em C#, com mentoria de um desenvolvedor sênior. Hoje sigo atendendo esse ERP como freelancer e desenvolvo o Fatura Social, um app de cobranças entre amigos com Pix.

- 🔎 Procurando minha primeira vaga como **desenvolvedor .NET júnior**, CLT, remota ou no Rio de Janeiro
- 🇬🇧 Inglês avançado (C1, EF SET)

<br>

### Projeto em destaque: [Fatura Social](https://github.com/LuisFilipe163/FaturaSocial)

Dívidas entre amigos, contas divididas e cobranças por Pix. Quem deve aceita a cobrança e informa o pagamento, e quem recebe confirma.

<p align="center">
  <img src="assets/fatura-social-1.png" width="230" alt="Tela inicial do Fatura Social"/>
  <img src="assets/fatura-social-2.png" width="230" alt="Novo lançamento no Fatura Social"/>
  <img src="assets/fatura-social-3.png" width="230" alt="Histórico por categoria no Fatura Social"/>
</p>

| Parte | Como funciona |
|---|---|
| **API** | ASP.NET Core (.NET 10) com 73 endpoints e EF Core sobre SQLite, num servidor Ubuntu atrás do Apache |
| **Apps** | Android em .NET MAUI com Blazor e Windows em WPF, dividindo a mesma biblioteca Core |
| **Sem internet** | As mudanças entram numa fila no SQLite, e a sincronização junta edições de aparelhos diferentes campo a campo |
| **Login** | JWT ligado a uma sessão no banco, revogável por aparelho, com refresh token em rotação e senha em BCrypt |
| **Tempo real** | Avisos pelo SignalR, e push pelo Firebase no Android quando o app está fechado |
| **Pix** | BR Code (EMV, com CRC16) montado no próprio aparelho |
| **Testes** | 658 testes com xUnit em 3 projetos |

Fase alfa (v0.1.0), desenvolvido com apoio do Claude (IA). O código-fonte é privado: o link acima leva ao repositório público de apresentação, e os detalhes estão no [portfólio](https://luisfiliperezende.vercel.app/).

<br>

### Experiência

**Desenvolvedor freelancer** · VidrosRio · 2026 - atual<br>
Chamados sob demanda no mesmo ERP: correções urgentes e implantação de novas versões.

**Estagiário de Desenvolvimento de Software** · VidrosRio · ago/2024 - jul/2026<br>
ERP em C# .NET Framework 4.8, Windows Forms (DevExpress) e MySQL. Único desenvolvedor da empresa, com mentoria de um sênior.

- Adequação da NF-e à **Reforma Tributária** (IBS/CBS, NT 2025.002), com validação dos XMLs em homologação
- API REST em ASP.NET Core, feita com o sênior, que centralizou a emissão de NF-e usando a ACBrLib
- Manutenção do ERP em produção: correção de falhas em código legado e otimização de consultas MySQL
- Acesso de todas as máquinas aos sistemas da matriz (RJ) e da filial (ES), antes restrito a um computador dedicado

<br>

### Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,mysql,sqlite,ubuntu,git,github,gitlab,visualstudio,firebase" alt="C#, .NET, MySQL, SQLite, Ubuntu, Git, GitHub, GitLab, Visual Studio e Firebase"/>
</p>

<p align="center">ASP.NET Core · EF Core · Blazor · .NET MAUI · WPF · Windows Forms · SignalR · xUnit</p>
