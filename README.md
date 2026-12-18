<div align="center">

![Capa do projeto](images/images/Capa-Projeto.png)

# 🔐 Auditoria de Segurança com Kali Linux e Medusa

### Estudo de autenticação, exposição de serviços e medidas de mitigação

![DIO](https://img.shields.io/badge/Desafio-DIO-7B2CBF)
![Kali Linux](https://img.shields.io/badge/Ambiente-Kali%20Linux-557C94)
![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-orange)

**Projeto educacional — execução somente em laboratório próprio e autorizado.**

</div>

---

## 📚 Índice

1. [Sobre o projeto](#-1-sobre-o-projeto)
2. [Objetivos](#-2-objetivos-de-aprendizagem)
3. [Ambiente de laboratório](#-3-ambiente-de-laboratório)
4. [Ferramentas](#️-4-ferramentas-utilizadas)
5. [Cenários propostos](#-5-cenários-estudados)
6. [Evidências coletadas](#-6-evidências-e-resultados-reais)
7. [Análise dos achados](#-7-análise-dos-achados)
8. [Mitigações](#️-8-recomendações-de-mitigação)
9. [Conclusão](#-9-conclusão)
10. [Referências](#-10-referências)

---

## 🎯 1. Sobre o projeto

Este repositório documenta o desafio prático da **Digital Innovation One (DIO)** relacionado ao estudo de auditoria de autenticação com Kali Linux e Medusa, em conjunto com ambientes intencionalmente vulneráveis.

O foco é compreender os riscos de autenticação fraca, reconhecer serviços expostos, registrar evidências técnicas e propor medidas de proteção.

> **Escopo ético:** qualquer teste de autenticação deve ocorrer exclusivamente em máquinas próprias, isoladas e autorizadas. Este README documenta conceitos, observações e resultados; não contém listas de senhas nem instruções operacionais para automatizar tentativas de acesso.

## 🧠 2. Objetivos de aprendizagem

- Entender conceitualmente força bruta e Password Spraying.
- Conhecer o papel do Kali Linux e do Medusa em auditorias autorizadas.
- Reconhecer riscos em serviços FTP, Web e SMB.
- Identificar exposição de informações e versões de software.
- Registrar evidências sem expor credenciais, tokens ou dados pessoais.
- Recomendar controles preventivos e monitoramento.

## 🖥️ 3. Ambiente de laboratório

O desafio propõe máquinas virtuais em rede isolada. A arquitetura abaixo é uma referência de laboratório; ajuste-a para refletir exatamente as VMs que você configurou.

```mermaid
flowchart LR
    K["Kali Linux<br/>Estação de auditoria"] <-->|"Rede Host-Only"| M["Máquina vulnerável<br/>Metasploitable"]
    K <-->|"Rede Host-Only"| D["DVWA<br/>Aplicação web de treinamento"]
```

| Componente | Finalidade |
|---|---|
| Kali Linux | Estação de auditoria |
| VirtualBox | Virtualização |
| Rede Host-Only | Comunicação isolada do laboratório |
| Metasploitable | Sistema intencionalmente vulnerável |
| DVWA | Aplicação web para treinamento |
| Medusa | Ferramenta de auditoria de autenticação |

**Nota de fidelidade:** as evidências registradas neste projeto foram coletadas no host `192.168.56.101`, identificado no levantamento como Metasploitable 3. O desafio original cita Metasploitable 2. Não trate as duas versões como o mesmo ambiente.

## 🧰 4. Ferramentas utilizadas

| Ferramenta | Uso no projeto |
|---|---|
| Kali Linux | Ambiente de auditoria |
| Medusa | Estudo de auditoria de autenticação |
| Nmap | Identificação de portas e serviços |
| cURL | Consulta de cabeçalhos e conteúdo HTTP |
| Gobuster | Descoberta de caminhos web em laboratório |
| Nikto | Verificações de configuração HTTP |
| VirtualBox | Execução das máquinas virtuais |

## 🧪 5. Cenários estudados

### 5.1 FTP — autenticação

**Objetivo de aprendizagem:** entender como credenciais fracas e ausência de controles de tentativas podem aumentar o risco de acesso indevido.

Pontos de análise:
- Serviço FTP identificado no inventário do laboratório.
- Necessidade de autenticação individual e senhas exclusivas.
- Registro e monitoramento de falhas de autenticação.
- Preferência por protocolos seguros quando aplicável.

**Status:** cenário proposto; não há resultado de tentativa de autenticação registrado neste relatório.

### 5.2 DVWA — formulário Web

**Objetivo de aprendizagem:** compreender os riscos de formulários de login sem controles adequados contra tentativas repetidas.

Pontos de análise:
- Existência de limitação de tentativas.
- Respostas consistentes sem revelar se usuário ou senha está incorreto.
- Proteção contra automação abusiva.
- Registro de eventos e alertas.

**Status:** cenário proposto; não há resultado de teste do formulário DVWA registrado neste relatório.

### 5.3 SMB — Password Spraying

**Objetivo de aprendizagem:** compreender a diferença conceitual entre força bruta e Password Spraying e os riscos de autenticação em serviços SMB.

Pontos de análise:
- Exposição do serviço SMB à rede.
- Gestão de contas e privilégios.
- Políticas de senha e autenticação multifator, quando disponível.
- Monitoramento de padrões anormais de autenticação.

**Status:** cenário proposto; não há resultado de autenticação SMB registrado neste relatório.

## 🔎 6. Evidências e resultados reais

As evidências a seguir foram coletadas por consultas HTTP e ferramentas de reconhecimento no ambiente `192.168.56.101`. Elas não representam validação de credenciais nem exploração de contas.

### 6.1 Apache

| Campo | Evidência |
|---|---|
| Serviço | HTTP |
| Servidor anunciado | Apache/2.4.7 (Ubuntu) |
| Resposta observada | HTTP 200 OK em recursos consultados |

Exemplo de cabeçalho observado:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.7 (Ubuntu)
Content-Type: text/html
```

A versão anunciada no cabeçalho é um indício para investigação. O banner, sozinho, não comprova que uma vulnerabilidade específica esteja presente.

### 6.2 PHP

Foi observado o cabeçalho:

```text
X-Powered-By: PHP/5.4.5
```

Isso indica que a aplicação informou utilizar PHP 5.4.5. Trata-se de uma versão antiga; a confirmação do pacote e de eventuais correções retroportadas exigiria informações adicionais do sistema.

### 6.3 phpMyAdmin

A versão foi confirmada por duas referências públicas:

```text
<title>phpMyAdmin 3.5.8 - Documentation</title>
```

E no arquivo README:

```text
phpMyAdmin - Readme
===================

Version 3.5.8
```

**Resultado confirmado:** phpMyAdmin 3.5.8.

Também foi observado que os arquivos `Documentation.html` e `README` responderam com HTTP 200 sem autenticação na consulta realizada. Isso caracteriza exposição pública de documentação e informações de versão.

### 6.4 Listagem de diretórios

A raiz do servidor apresentou listagem de diretórios. Entre os caminhos identificados estavam:

- `/chat/`
- `/drupal/`
- `/phpmyadmin/`
- `/uploads/`

O caminho `/uploads/` apresentou uma página `Index of /uploads`, mas a consulta realizada mostrou apenas `Parent Directory`. Portanto, **não foi observado arquivo exposto nesse diretório durante o teste**.

### 6.5 Resumo das evidências

| Achado | Resultado observado | Situação |
|---|---|---|
| Apache | Banner 2.4.7 (Ubuntu) | Confirmado |
| PHP | Cabeçalho PHP/5.4.5 | Confirmado |
| phpMyAdmin | Versão 3.5.8 no README e documentação | Confirmado |
| Documentação | README e Documentation.html acessíveis | Confirmado |
| Directory Listing | Listagem habilitada em caminhos consultados | Confirmado |
| Arquivos em `/uploads/` | Nenhum arquivo listado na consulta | Não observado |
| FTP / DVWA / SMB | Sem resultado de autenticação documentado | Pendente |

## 📊 7. Análise dos achados

### Exposição de informações e versões

A divulgação de versões de servidor, linguagem e aplicação facilita o reconhecimento tecnológico do ambiente. A documentação pública também fornece detalhes que normalmente não precisam estar disponíveis em produção.

### Listagem de diretórios

Quando habilitada, a listagem permite visualizar nomes e estrutura de arquivos de um diretório. O impacto depende do conteúdo existente e das permissões configuradas. Neste levantamento, não foi observado arquivo listado em `/uploads/`.

### Software antigo

As versões observadas são antigas e devem ser tratadas como prioridade de revisão. A confirmação de vulnerabilidades específicas depende da versão efetiva do pacote, distribuição, atualizações retroportadas e configuração do serviço.

## 🛡️ 8. Recomendações de mitigação

| Área | Recomendação |
|---|---|
| Apache | Desabilitar listagem de diretórios onde não for necessária |
| phpMyAdmin | Restringir acesso administrativo a redes autorizadas |
| Documentação | Remover README, changelogs e documentação da área pública |
| PHP e aplicações | Atualizar para versões suportadas |
| FTP | Preferir alternativas com criptografia e restringir acesso |
| Web | Implementar limitação de tentativas, monitoramento e proteção contra automação |
| SMB | Restringir exposição por firewall e aplicar políticas de autenticação |
| Contas | Usar senhas exclusivas, privilégios mínimos e MFA quando disponível |
| Monitoramento | Centralizar logs e alertar sobre padrões anormais |

## 🏁 9. Conclusão

O levantamento permitiu identificar serviços e tecnologias expostos no ambiente de laboratório, confirmar a versão do phpMyAdmin e observar configurações que merecem revisão, como documentação pública e listagem de diretórios.

O trabalho também reforça a importância de distinguir evidência observada de hipótese: uma versão antiga indica necessidade de investigação, mas não comprova automaticamente a exploração de uma vulnerabilidade. Da mesma forma, a exposição de uma interface de login não comprova acesso ao sistema.

Os cenários FTP, DVWA e SMB permanecem como etapas de estudo a documentar quando houver evidências próprias e autorizadas.

## 📖 10. Referências

- [Kali Linux — site oficial](https://www.kali.org/)
- [Medusa — documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA — projeto](http://www.dvwa.co.uk/)
- [Nmap — documentação oficial](https://nmap.org/book/)
- [GitHub — documentação](https://docs.github.com/)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

<div align="center">

**Projeto educacional desenvolvido para o desafio DIO.**

*Aprender, documentar e aplicar boas práticas é parte essencial da segurança da informação.*

</div>
