<div align="center">

# Olá, eu sou o Matheus Putrique! 👋

**Engenharia de Software & ADS | Back-End Java • Cibersegurança & Redes • Vibe Coding (AI-Driven Dev)**  
*Construindo sistemas orientados a objetos com Java, explorando infraestrutura/segurança de redes e acelerando soluções full-stack com IA*

[![GitHub](https://img.shields.io/badge/GitHub-Matheus--Putrique-181717?style=for-the-badge&logo=github)](https://github.com/Matheus-Putrique)
[![Gmail](https://img.shields.io/badge/Email-matheusputrique%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:matheusputrique@gmail.com)

</div>

---

### 👨‍💻 Sobre Mim

Sou estudante de **Engenharia de Software** e de **Análise e Desenvolvimento de Sistemas (ADS)**, movido por entender como os sistemas funcionam de ponta a ponta — desde a lógica de negócio no back-end até a camada de rede e segurança da informação.

Minha atuação e meus estudos estão divididos em **3 pilares principais**:
1. ☕ **Engenharia de Software & Back-End em Java (POO):** Desenvolvimento de sistemas modulares, seguros e escaláveis aplicando **Encapsulamento, Herança, Polimorfismo, Abstração, Interfaces, Composição, Enums Ricos e Arquitetura em Camadas/MVC**.
2. 🛡️ **Cibersegurança & Redes de Computadores:** Estudo aprofundado de protocolos de rede, arquitetura TCP/IP, endereçamento e sub-redes IPv4/CIDR, segmentação de tráfego, controle de acesso (RBAC), validação defensiva de entradas e fundamentos de segurança ofensiva e defensiva.
3. ⚡ **Vibe Coding & Desenvolvimento Assistido por IA:** Domínio de fluxos modernos de engenharia assistida por agentes de IA (Prompt Engineering, prototipação rápida, orquestração de arquiteturas web e entrega ágil de produtos completos do zero ao deploy).

---

### 🎯Meus 3 Pilares Técnicos

#### ☕ 1. Java & Programação Orientada a Objetos (POO)
Acredito que uma base sólida em Orientação a Objetos é o que diferencia um script simples de um software corporativo seguro:
- **Polimorfismo & Contratos com Interfaces:** Uso de interfaces (Strategy/Polimorfismo) para desacoplar regras de negócio complexas.
- **Modelagem de Domínio Rica & Composição:** Associações reais entre entidades (1:N e N:N), garantindo integridade de estado sem dados soltos.
- **Enums Ricos & Máquinas de Estado:** Controle estrito de fluxo, permissões e estados (`ClasseIP`, `StatusSocio`, `StatusOS`, `Cargo`, `RegiaoEstadio`) com regras encapsuladas.
- **Código Defensivo:** Validação rigorosa de entradas, imutabilidade onde aplicável e tratamento estruturado de exceções (`IllegalArgumentException`, `IllegalStateException`).

#### 🛡️ 2. Cibersegurança & Infraestrutura de Redes
Segurança começa no entendimento profundo da rede e na construção de código resistente a falhas:
- **Endereçamento IPv4, CIDR e Segmentação de Sub-redes:** Cálculo de máscaras, salto (*Magic Number*), isolamento de blocos de rede, broadcast e diagnóstico de comunicação entre hosts (Switch vs. Gateway/Roteador).
- **Controle de Acesso e Autenticação:** Implementação de permissões baseadas em cargos/papéis (RBAC) e validação de janelas de acesso nos sistemas Java.
- **Programação Defensiva:** Sanitização e validação estrita de parâmetros (como verificação de continuidade de bits em máscaras de sub-rede e limites de capacidade).

#### ⚡ 3. Vibe Coding & AI-First Engineering
Uso estratégico de Inteligência Artificial Generativa e Agentes de Código como multiplicadores de produtividade:
- Transformação rápida de ideias e requisitos complexos em aplicações web completas, responsivas e bem arquitetadas;
- Direcionamento técnico (arquitetura, revisão de código, testes de borda e refatoração) combinando fundamentos sólidos de Engenharia de Software com velocidade de execução via IA.

---

### 🚀 Principais Sistemas & Projetos em Destaque

#### 🌐 [Calculadora e Planejador de Sub-redes IPv4 (`Calculadora-SubRedes`)](https://github.com/Matheus-Putrique/Calculadora-SubRedes)
Ferramenta completa em **Java (POO)** que une programação orientada a objetos com **Redes de Computadores e Cibersegurança** (inspirada no curso de Redes do Curso em Vídeo).
- **Engenharia de Redes em Código:** Identificação automática de Classes IPv4 (`A, B, C, D, E` e `Loopback`), distinção entre IPs Públicos e Privados (**RFC 1918**), conversão bidirecional Decimal ↔ CIDR e validação estrita de continuidade de bits `1` na máscara.
- **Planejamento & Diagnóstico de Segmentação:** Calcula o **Salto (Magic Number)** em qualquer octeto (2º, 3º ou 4º), mapeia todas as sub-redes do bloco (Rede, 1º Host, Último Host e Broadcast), possui um **Modo Planejamento** para alocar e nomear sub-redes por setor corporativo e um **Simulador de Conectividade** que diagnostica se dois IPs conseguem se comunicar diretamente ou se estão isolados em sub-redes distintas.

#### 🏟️ [Sistema de Gestão de Sócio-Torcedor & Controle de Acesso (`Sistema-SocioTorcedor`)](https://github.com/Matheus-Putrique/Sistema-SocioTorcedor)
Sistema em Java (Maven) que simula o gerenciamento de um programa de sócio-torcedor e controle de segurança/acesso a estádio.
- **Destaques de POO:** Implementação da interface `ModalidadeSocio` com polimorfismo entre múltiplos planos (`PlanoMuralha`, `PlanoTradicao`, `PlanoImperial`, `PlanoPresidencial`).
- **Segurança & Regras de Acesso:** Serviço de check-in (`ServicoCheckin`) com validação de status do sócio, autorização por setor do estádio (`RegiaoEstadio`), controle de capacidade máxima, prevenção contra check-in duplicado e validação de janelas temporais com `LocalDateTime`.

#### 🍔 [Sistema PDV, Estoque & Controle por Cargo (`pos-inventory-system-java`)](https://github.com/Matheus-Putrique/pos-inventory-system-java)
Aplicação de Ponto de Venda (PDV), autoatendimento e gestão de estoque orientada a objetos em Java.
- **Controle de Acesso Baseado em Papéis (RBAC):** Autenticação de colaboradores (`Funcionario`) com roteamento dinâmico de menus e permissões baseado em `Cargo` (`CHEFE`, `GERENTE`, `ATENDENTE`, `COZINHEIRO`), isolando o painel administrativo (CRUD e estoque) do operacional.
- **Integridade de Dados:** Composição entre `Pedido`, `ItemPedido` e `Produto` com baixa validada de estoque em tempo real.

#### 📖 [Clarice Assis — Biblioteca Virtual (`Clarice-Assis`)](https://github.com/Matheus-Putrique/Clarice-Assis)
Projeto desenvolvido com metodologia **Vibe Coding**, criando uma experiência completa e moderna de biblioteca virtual com foco em usabilidade, catálogo interativo e entrega ágil assistida por IA.

#### 🛠️ [Gestor de Ordens de Serviço (`Gestor_De_Servi-o`)](https://github.com/Matheus-Putrique/Gestor_De_Servi-o)
Sistema em Java para controle de fluxo de ordens de serviço (OS) com máquina de estados via Enum (`StatusOS`: `PENDENTE`, `EM_ANDAMENTO`, `CONCLUIDO`, `CANCELADA`), bloqueio de adulteração em ordens finalizadas e auditoria temporal (`LocalDate` / `LocalDateTime`).

---

### 🛠️ Tecnologias, Foco & Ferramentas

<div align="center">

| Categoria | Tecnologias & Especialidades |
| :--- | :--- |
| **Back-End & POO (Foco Principal)** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Maven](https://img.shields.io/badge/Apache%20Maven-C71A36?style=for-the-badge&logo=Apache%20Maven&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white) |
| **Cibersegurança & Redes** | ![Redes](https://img.shields.io/badge/Redes_TCP/IP-IPv4_%7C_CIDR_%7C_Sub--redes-0078D4?style=for-the-badge) ![Cybersecurity](https://img.shields.io/badge/Cybersecurity-AppSec_%7C_Network_Security-DC2626?style=for-the-badge&logo=linux&logoColor=white) |
| **Vibe Coding & Web Stack** | ![AI Driven](https://img.shields.io/badge/Vibe_Coding-AI--Assisted_Engineering-8B5CF6?style=for-the-badge&logo=sparkles&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white) |
| **Banco de Dados & Ferramentas** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000.svg?style=for-the-badge&logo=intellij-idea&logoColor=white) |

</div>

---

### 📊 Estatísticas do GitHub

<div align="center">
  <img height="160em" src="https://github-readme-stats.vercel.app/api?username=Matheus-Putrique&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true"/>
  <img height="160em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Matheus-Putrique&layout=compact&langs_count=6&theme=tokyonight&hide=python,kotlin&hide_border=true"/>
</div>
