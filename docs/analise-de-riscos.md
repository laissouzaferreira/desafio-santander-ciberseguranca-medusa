# 🛡️ Análise de Riscos de Segurança

## 1. Objetivo

Identificar riscos associados aos mecanismos de autenticação e apresentar medidas de prevenção e mitigação aplicáveis a ambientes corporativos.

## 2. Tipos de ataques estudados

| Tipo de ataque | Característica |
|---|---|
| Brute Force | Tentativas repetidas de autenticação |
| Password Spraying | Utilização de uma senha comum contra diferentes contas |
| Credential Stuffing | Reutilização de credenciais previamente comprometidas |

## 3. Matriz qualitativa de riscos

| Risco identificado ou estudado | Impacto potencial | Criticidade estimada |
|---|---|---|
| Utilização de senhas fracas | Acesso não autorizado | Alta |
| Ausência de MFA | Comprometimento de contas | Alta |
| Serviços desatualizados | Exposição a vulnerabilidades | Alta |
| Ausência de monitoramento | Dificuldade de detectar incidentes | Alta |
| Permissões excessivas | Acesso indevido a informações | Alta |
| Configuração inadequada de rede | Exposição de recursos | Alta |

A classificação apresentada é educacional e não representa uma avaliação formal de um ambiente corporativo.

## 4. Medidas de mitigação

- Implementar autenticação multifator, quando suportada.
- Utilizar senhas fortes e exclusivas.
- Monitorar tentativas de autenticação malsucedidas.
- Limitar tentativas consecutivas de login.
- Manter sistemas e serviços atualizados.
- Aplicar o princípio do menor privilégio.
- Implementar segmentação de redes.
- Proteger e gerenciar credenciais privilegiadas.

## 5. Relação com PAM — Privileged Access Management

O gerenciamento de acessos privilegiados contribui para a redução dos riscos associados ao comprometimento de credenciais administrativas.

Soluções como CyberArk auxiliam na proteção dessas credenciais por meio de funcionalidades como:

- Armazenamento seguro de credenciais.
- Rotação automatizada de senhas.
- Controle de acessos privilegiados.
- Monitoramento e auditoria de sessões.

## 6. Conclusão

O estudo demonstrou a importância de combinar controles de autenticação, monitoramento, gerenciamento de credenciais e configurações adequadas de segurança.

A identificação de riscos deve ser acompanhada de uma análise criteriosa antes da implementação de medidas corretivas.
