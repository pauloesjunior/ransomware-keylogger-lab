# 🛡️ Simulação de Malwares em Python — Ransomware e Keylogger

Projeto prático do bootcamp **Santander — Cibersegurança (DIO)**. O objetivo é
implementar, em ambiente controlado e com fins exclusivamente educacionais,
versões simplificadas de duas das ameaças digitais mais comuns —
**ransomware** e **keylogger** — para compreender na prática como funcionam,
como exploram brechas técnicas e humanas, e principalmente **como se
proteger** delas.

> ⚠️ **Aviso legal e ético.** Todo o código deste repositório foi desenvolvido
> e executado em ambiente próprio e controlado, com dados fictícios, para fins
> estritamente educacionais no contexto do bootcamp de Cibersegurança da DIO.
> Desenvolver, distribuir ou executar esse tipo de código contra sistemas ou
> dados de terceiros sem autorização é crime (no Brasil, Lei 12.737/2012 e
> art. 154-A do Código Penal, além da Lei Geral de Proteção de Dados). Este
> material não deve ser usado para fins maliciosos sob nenhuma circunstância.

---

## 📑 Índice

1. [Visão geral](#-visão-geral)
2. [Estrutura do repositório](#-estrutura-do-repositório)
3. [Projeto 1 — Ransomware simulado](#-projeto-1--ransomware-simulado)
4. [Projeto 2 — Keylogger simulado](#-projeto-2--keylogger-simulado)
5. [Reflexão: defesa e prevenção](#-reflexão-defesa-e-prevenção)
6. [Aprendizados](#-aprendizados)
7. [Referências](#-referências)

---

## 🔎 Visão geral

| Projeto | Técnica demonstrada | Biblioteca principal |
|---|---|---|
| **Ransomware simulado** | Criptografia simétrica de arquivos + nota de resgate | [`cryptography`](https://cryptography.io/) (Fernet) |
| **Keylogger simulado** | Captura de teclado + exfiltração por e-mail | [`pynput`](https://pypi.org/project/pynput/) + [`smtplib`](https://docs.python.org/3/library/smtplib.html) |

Ambos os scripts foram testados localmente, em pasta isolada, com arquivos e
credenciais **fictícios** — sem qualquer dado real envolvido.

> 💡 Durante os testes, o antivírus do Windows (Defender) identificou e
> removeu automaticamente o script de ransomware por comportamento suspeito
> (varredura e criptografia em massa de arquivos). Isso está documentado na
> seção de [defesa](#-reflexão-defesa-e-prevenção) como evidência prática de
> detecção comportamental funcionando.

---

## 📁 Estrutura do repositório

```
malware-python-lab/
├── README.md
├── docs/
│   └── mitigacoes.md            # medidas de defesa e prevenção detalhadas
├── images/                      # capturas de tela (evidências)
├── ransomware/
│   ├── criptografando.py        # gera a chave e criptografa os arquivos de teste
│   ├── descriptografando.py     # restaura os arquivos usando a chave
│   ├── chave.key                # chave simétrica (Fernet) — gerada fictícia
│   ├── LEIA ISSO.txt             # nota de "resgate" gerada após a criptografia
│   └── test_files/              # arquivos de teste usados na simulação
│       ├── dados_confidenciais.txt
│       └── senhas.txt
└── keylogger/
    ├── keylogger.pyw            # versão furtiva (roda sem janela de console)
    ├── keylogger_email.py       # captura de teclas + envio automático por e-mail
    └── log.txt                  # log gerado durante os testes
```

---

## 🔐 Projeto 1 — Ransomware simulado

### Objetivo
Demonstrar, na prática, o mecanismo central de um ataque de ransomware:
criptografar arquivos da vítima e exigir pagamento para restaurá-los.

### Como funciona
1. **Geração de chave** — uma chave simétrica é gerada com o algoritmo
   **Fernet** (da biblioteca `cryptography`) e salva em `chave.key`.
2. **Criptografia** (`criptografando.py`) — os arquivos da pasta `test_files/`
   são lidos, criptografados com a chave gerada e sobrescritos no formato
   cifrado.
3. **Nota de resgate** — ao final da criptografia, um arquivo de texto
   (`LEIA ISSO.txt`) é criado simulando a mensagem de extorsão típica desse
   tipo de ataque.
4. **Descriptografia** (`descriptografando.py`) — usando a mesma chave salva
   em `chave.key`, o script reverte o processo e restaura os arquivos
   originais.

### Como executar

```powershell
cd ransomware

# 1. Criptografar os arquivos de teste
python.exe .\criptografando.py

# 2. Ler a nota de resgate gerada
type ".\LEIA ISSO.txt"

# 3. Reverter — descriptografar com a chave
python.exe .\descriptografando.py
```

### Evidências

![Execução do script de criptografia](images/01-ransomware-criptografando.png)

![Nota de resgate gerada](images/02-ransomware-nota-resgate.png)

![Arquivos restaurados após a descriptografia](images/03-ransomware-descriptografando.png)

> 💡 **Observação de segurança real.** Na primeira tentativa de execução, o
> Windows Defender detectou e removeu o arquivo `criptografando.py`
> automaticamente, por comportamento característico de ransomware (varredura
> e criptografia em lote de arquivos). Isso confirma, na prática, que
> ferramentas de proteção baseadas em comportamento (e não só em assinatura)
> são eficazes mesmo contra variantes desconhecidas.

---

## ⌨️ Projeto 2 — Keylogger simulado

### Objetivo
Demonstrar como um keylogger captura a atividade do teclado da vítima e como
esses dados podem ser exfiltrados sem interação do usuário.

### Como funciona
1. **Captura de teclas** — usando a biblioteca `pynput`, o script registra
   cada tecla pressionada e grava em um arquivo de log (`log.txt`).
2. **Versão furtiva** (`keylogger.pyw`) — a extensão `.pyw` faz o script
   rodar em segundo plano, sem abrir uma janela de console visível — a mesma
   técnica básica usada para disfarçar a execução em malwares reais.
3. **Exfiltração automática** (`keylogger_email.py`) — o log capturado é
   enviado automaticamente por e-mail via `smtplib`, simulando o canal que um
   atacante usaria para receber os dados roubados sem acesso físico à máquina
   da vítima.

### Como executar

```powershell
cd keylogger

# Versão furtiva (roda em segundo plano, sem console)
python.exe .\keylogger.pyw

# Versão com envio automático por e-mail
python.exe .\keylogger_email.py
```

### Evidências

![Keylogger capturando teclas digitadas](images/04-keylogger-captura.png)

![Conteúdo do log.txt gerado](images/05-keylogger-log.png)

![E-mail recebido com o log capturado](images/06-keylogger-email.png)

> ⚠️ Os dados de e-mail e credenciais usados neste projeto são **fictícios**,
> usados apenas para fins de demonstração em ambiente controlado.

---

## 🛡️ Reflexão: defesa e prevenção

Resumo das principais medidas (detalhamento completo em
[`docs/mitigacoes.md`](docs/mitigacoes.md)):

| Ameaça | Como se protege |
|---|---|
| **Ransomware** | Backups regulares e offline (regra 3-2-1); antivírus/EDR com detecção comportamental; não executar anexos/arquivos de origem desconhecida; manter sistema e aplicativos atualizados |
| **Keylogger** | Antivírus com monitoramento de processos; autenticação multifator (MFA) — invalida a senha capturada; teclado virtual em sites sensíveis; firewall de saída bloqueando conexões não autorizadas; cuidado com downloads de fontes não confiáveis |
| **Ambas** | Conscientização do usuário (principal vetor de entrada é engenharia social); princípio do menor privilégio; sandboxing para testar arquivos suspeitos antes de executar no sistema real |

---

## 🎓 Aprendizados

- **Criptografia é uma faca de dois gumes.** A mesma técnica (Fernet/AES) que
  protege dados legítimos é a base de qualquer ransomware — a diferença está
  em quem controla a chave.
- **Detecção comportamental funciona.** Na prática, o antivírus barrou o
  ransomware simulado sem conhecer a assinatura específica do arquivo, só
  pelo padrão de comportamento (I/O em massa + criptografia).
- **Captura de teclado não precisa de exploit sofisticado.** Bibliotecas
  legítimas como `pynput` (usadas em automação e acessibilidade) podem ser
  reaproveitadas para fins maliciosos — reforça a importância de controles em
  nível de sistema operacional (permissões, MFA), não só confiar no software.
- **MFA neutraliza boa parte do risco de keylogger.** Mesmo com a senha
  capturada, um segundo fator impede o acesso — por isso é a defesa mais
  citada neste projeto.

---

## 📚 Referências

- [Python — Documentação Oficial](https://docs.python.org/3/)
- [cryptography (Fernet) — Documentação](https://cryptography.io/)
- [pynput — Biblioteca de captura de teclado](https://pypi.org/project/pynput/)
- [smtplib — Envio de e-mails com Python](https://docs.python.org/3/library/smtplib.html)

---

> Projeto desenvolvido para fins educacionais no bootcamp **Santander Cibersegurança (DIO)**.
