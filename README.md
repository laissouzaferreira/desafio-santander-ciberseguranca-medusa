# 🔐 Segurança de Autenticação | Kali Linux e Medusa

## 📌 Sobre o projeto

Projeto desenvolvido como parte do Bootcamp Santander — Cibersegurança do Zero à Prática, disponibilizado pela plataforma DIO.

Este projeto tem como objetivo compreender os riscos associados à autenticação, estudar diferentes tipos de ataques de força bruta e identificar medidas de prevenção aplicáveis a ambientes corporativos.

## 🎯 Objetivos

- Configurar um ambiente virtual de aprendizado.
- Compreender os conceitos de varredura e enumeração.
- Estudar os riscos associados à utilização de senhas fracas.
- Compreender ataques de força bruta, Password Spraying e Credential Stuffing.
- Identificar medidas de prevenção e mitigação.
- Desenvolver competências em documentação técnica.

## 🛠️ Ferramentas utilizadas e estudadas

| Ferramenta | Finalidade |
|---|---|
| Oracle VirtualBox | Virtualização do ambiente |
| Kali Linux | Análise de segurança |
| Metasploitable 2 | Ambiente educacional vulnerável |
| Nmap | Identificação de serviços |
| Enum4linux | Enumeração de informações |
| Medusa | Estudo de auditoria de autenticação |
| DVWA | Estudo de segurança de aplicações web |
| GitHub | Documentação do projeto |

## 🖥️ Configuração do laboratório

O ambiente foi configurado com duas máquinas virtuais, utilizando uma rede Host-Only para comunicação local.

O Kali Linux também recebeu um adaptador NAT para acesso à internet, mantendo o Metasploitable restrito à rede do laboratório.

## 🔎 Problemas encontrados e soluções

Durante as atividades práticas, foram identificadas dificuldades relacionadas a:

- Configuração dos adaptadores de rede.
- Identificação dos endereços IP.
- Ausência de rota padrão para a internet.
- Resolução de nomes DNS.
- Interfaces de rede desconectadas.
- Sintaxe de comandos Linux.

Após a investigação das configurações, foi possível restabelecer a conectividade do ambiente.

O teste de comunicação entre as máquinas apresentou quatro pacotes enviados, quatro recebidos e nenhuma perda de pacotes.

## 📊 Cenários estudados

### 1. FTP — Força bruta

Estudo dos riscos associados a tentativas repetidas de autenticação e utilização de credenciais fracas.

### 2. DVWA — Autenticação Web

Estudo das vulnerabilidades relacionadas a formulários de autenticação sem mecanismos adequados de proteção.

### 3. SMB — Password Spraying

Estudo dos conceitos de enumeração de usuários e grupos, autenticação e riscos relacionados à utilização de senhas comuns em ambientes corporativos.

## 🛡️ Medidas de prevenção e mitigação

| Risco | Medida de proteção |
|---|---|
| Senhas fracas | Políticas de senhas fortes e exclusivas |
| Tentativas repetidas de login | Limitação de tentativas |
| Credenciais comprometidas | Autenticação multifator |
| Acessos indevidos | Princípio do menor privilégio |
| Atividades suspeitas | Monitoramento de logs |
| Serviços desatualizados | Gestão de atualizações |
| Exposição de serviços | Segmentação de redes |
| Credenciais privilegiadas | Gerenciamento seguro de acessos — PAM |

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, aprofundei meus conhecimentos em Linux, redes de computadores, identificação de serviços, enumeração e segurança de autenticação.

Uma das principais dificuldades encontradas foi a configuração de rede das máquinas virtuais. A resolução desses problemas permitiu desenvolver meu raciocínio investigativo e compreender melhor a importância da conectividade, do endereçamento IP e das rotas de rede.

O projeto também reforçou a importância do gerenciamento seguro de credenciais e da proteção de acessos privilegiados em ambientes corporativos.


## 📷 Evidências do laboratório

### 1. Configuração do VirtualBox

Configuração do adaptador Host-Only, permitindo a comunicação entre as máquinas virtuais do laboratório.

![Configuração do VirtualBox](images/01%20%E2%80%94%20Configura%C3%A7%C3%A3o%20do%20VirtualBox.png)

### 2. Configuração de rede

Análise das interfaces e rotas de rede do Kali Linux para diagnosticar problemas de conectividade.

![Configuração de rede](images/02%20%E2%80%94%20Configura%C3%A7%C3%A3o%20de%20rede.png)

### 3. Testes de conectividade

Verificação da comunicação de rede e do funcionamento da resolução de nomes DNS.

![Teste de conectividade](images/03%20%E2%80%94%20Teste%20de%20conectividade.png)

### 4. Identificação de serviços com Nmap

Identificação de portas abertas e serviços disponíveis no ambiente de laboratório. A atividade permitiu compreender a importância do inventário de serviços e da redução da superfície de ataque.

![Identificação de serviços](images/04%20%E2%80%94%20Identifica%C3%A7%C3%A3o%20de%20servi%C3%A7os.png)

### 5. Enumeração com Enum4linux

Estudo da enumeração de informações em ambientes SMB, permitindo compreender os riscos associados à exposição de informações sobre usuários e grupos.

![Enumeração](images/05%20%E2%80%94%20Enumera%C3%A7%C3%A3o.png)



## ⚖️ Considerações éticas

Este projeto possui finalidade educacional e defensiva. Os exercícios locais foram desenvolvidos em um ambiente de laboratório destinado ao aprendizado.

A documentação prioriza a compreensão dos riscos e das medidas de proteção, sem divulgar credenciais ou procedimentos de comprometimento de sistemas.

- # 📂 Documentação complementar

Para aprofundar os conhecimentos desenvolvidos durante o projeto, foram elaborados documentos complementares:

- [Análise de riscos e medidas de mitigação](docs/analise-de-riscos.md)
- [Evidências do laboratório](images/README.md)

A documentação apresenta os principais riscos associados à autenticação, medidas preventivas e a importância do gerenciamento de acessos privilegiados (PAM).

## 📋 Resultados obtidos

| Atividade | Resultado |
|---|---|
| Configuração das máquinas virtuais | Concluída |
| Configuração da rede Host-Only | Concluída |
| Configuração do adaptador NAT | Concluída |
| Diagnóstico de problemas de DNS | Concluído |
| Comunicação entre as máquinas | Validada com 0% de perda de pacotes |
| Identificação de serviços com Nmap | Concluída |
| Enumeração com Enum4linux | Concluída |
| Estudo de ataques de força bruta | Conteúdo estudado |
| Estudo de Password Spraying | Conteúdo estudado |
| Análise de riscos e mitigação | Documentada |

Os resultados demonstram a importância da investigação técnica, da configuração adequada do ambiente e da proteção dos mecanismos de autenticação.

Os cenários de autenticação foram abordados como estudo educacional, sem declarar resultados de comprometimento de credenciais que não tenham sido comprovados.


## 🏁 Conclusão

O desenvolvimento deste projeto permitiu consolidar conhecimentos fundamentais de cibersegurança, especialmente nas áreas de redes, Linux, enumeração, segurança de autenticação e gerenciamento de riscos.

Durante as atividades, enfrentei dificuldades relacionadas à configuração do ambiente virtual, conectividade e utilização de comandos Linux. A investigação desses problemas contribuiu para o desenvolvimento do meu raciocínio técnico e da minha capacidade de resolução de problemas.

Compreendi também a importância da proteção de credenciais, do monitoramento de acessos, da autenticação multifator e do gerenciamento de acessos privilegiados (PAM).

Este projeto representa uma etapa importante no desenvolvimento das minhas competências em Segurança da Informação.

## 🔗 Referências

- [Kali Linux](https://www.kali.org/)
- [Nmap — Documentação Oficial](https://nmap.org/book/)
- [DVWA](https://www.dvwa.co.uk/)
- [GitHub — Documentação](https://docs.github.com/)
- [DIO](https://www.dio.me/)





---

Projeto desenvolvido durante o Bootcamp Santander — Cibersegurança do Zero à Prática.
