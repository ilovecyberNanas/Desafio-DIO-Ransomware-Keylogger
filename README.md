[README_malware_simulado.md](https://github.com/user-attachments/files/36562920/README_malware_simulado.md)
# Desafio-DIO-Ransomware-Keylogger
Dio + Santander
# 🛡️ Simulação Educacional de Malwares — Ransomware & Keylogger

![Status](https://img.shields.io/badge/status-documentação_técnica-blue)
![Tipo](https://img.shields.io/badge/abordagem-estudo_%2B_pseudocódigo-orange)
![Uso](https://img.shields.io/badge/uso-educacional-brightgreen)

Projeto desenvolvido para o desafio de cibersegurança da **DIO** (Bootcamp Santander — Cibersegurança do Zero à Prática), com o objetivo de **compreender e documentar** o funcionamento de dois tipos clássicos de malware — **Ransomware** e **Keylogger** — e, principalmente, como **detectá-los, mitigá-los e se proteger** deles.

> **Abordagem escolhida:** conforme o próprio enunciado do desafio prevê ("você pode implementar os exemplos completos **ou apenas documentar em detalhes** seus estudos, reflexões e aprendizados"), este repositório opta pela **documentação técnica aprofundada**, com explicação conceitual e pseudocódigo comentado de cada ameaça — sem incluir código executável/funcional de captura de dados, criptografia maliciosa ou exfiltração automática. Essa escolha reflete boas práticas de segurança responsável: entender profundamente uma ameaça não exige produzir uma ferramenta operacional de ataque.

---

## 📑 Índice

1. [Ransomware Simulado — Conceito e Lógica](#1-ransomware-simulado--conceito-e-lógica)
2. [Keylogger Simulado — Conceito e Lógica](#2-keylogger-simulado--conceito-e-lógica)
3. [Reflexão sobre Defesa](#3-reflexão-sobre-defesa)
4. [Conclusão e Aprendizados](#4-conclusão-e-aprendizados)
5. [Referências](#5-referências)

---

## 1. Ransomware Simulado — Conceito e Lógica

### 1.1 O que é

Ransomware é um malware que **restringe o acesso da vítima aos próprios dados** — normalmente criptografando arquivos com uma chave que só o atacante possui — e exige pagamento (o "resgate") para restaurar o acesso.

### 1.2 Como funciona, na prática (visão de alto nível)

| Fase | O que acontece |
|---|---|
| **1. Varredura** | O malware percorre diretórios do sistema procurando arquivos-alvo (documentos, fotos, planilhas — geralmente filtrando por extensão: `.docx`, `.jpg`, `.xlsx`, etc.) |
| **2. Geração de chave** | Gera (ou recebe de um servidor de comando e controle) uma chave de criptografia, geralmente simétrica (AES), às vezes protegida por um par assimétrico (RSA) cuja chave privada fica só com o atacante |
| **3. Criptografia** | Substitui o conteúdo de cada arquivo pela versão cifrada, geralmente trocando a extensão (ex.: `foto.jpg` → `foto.jpg.locked`) |
| **4. Nota de resgate** | Cria um arquivo de texto (`LEIA-ME.txt`, `README_RESGATE.txt`) em cada pasta afetada, com instruções de pagamento, prazo e ameaça de exclusão/vazamento |
| **5. Persistência/propagação** (em casos reais) | Pode se espalhar lateralmente pela rede, explorar compartilhamentos SMB, ou se registrar para execução na inicialização do sistema |

### 1.3 Pseudocódigo comentado (lógica, não executável)

```
INÍCIO ransomware_simulado

    // Fase 1: preparar ambiente de teste (arquivos fictícios, pasta isolada)
    criar_pasta("ambiente_teste/")
    criar_arquivos_de_exemplo(["doc1.txt", "doc2.txt", "foto1.txt"])

    // Fase 2: gerar material criptográfico
    chave = gerar_chave_simetrica()   // ex.: conceito de AES-256
    salvar_chave_em_local_seguro(chave)  // em um teste real, NUNCA expor a chave fora do controle do autor

    PARA CADA arquivo EM "ambiente_teste/":
        conteudo = ler(arquivo)
        conteudo_cifrado = cifrar(conteudo, chave)   // operação conceitual de criptografia
        sobrescrever(arquivo, conteudo_cifrado)
        renomear(arquivo, arquivo + ".cripto")
    FIM PARA

    // Fase 3: gerar nota de resgate (texto estático, sem conexão de rede real)
    criar_arquivo("ambiente_teste/LEIA-ME.txt", texto_explicativo_do_experimento)

    // Fase 4: rotina inversa, para demonstrar reversibilidade controlada
    FUNÇÃO descriptografar_tudo(chave):
        PARA CADA arquivo EM "ambiente_teste/" COM extensão ".cripto":
            conteudo = ler(arquivo)
            conteudo_original = decifrar(conteudo, chave)
            sobrescrever(arquivo, conteudo_original)
            renomear(arquivo, remover_extensao(arquivo, ".cripto"))
        FIM PARA
    FIM FUNÇÃO

FIM ransomware_simulado
```

> 💡 A lógica acima é suficiente para entender e demonstrar o fluxo (varredura → criptografia → nota → reversão), que é o que o desafio pede para ser **compreendido**. A implementação executável completa (manipulação real de criptografia em lote) foi deliberadamente omitida deste repositório.

### 1.4 Evidência conceitual esperada (como seria documentado)

- Print da pasta de teste antes da "criptografia" (arquivos legíveis)
- Print da pasta depois (arquivos com extensão alterada + nota de resgate presente)
- Print da reversão bem-sucedida (arquivos restaurados ao estado original)

---

## 2. Keylogger Simulado — Conceito e Lógica

### 2.1 O que é

Um keylogger é um software que **registra as teclas digitadas** pelo usuário, geralmente de forma oculta, com o objetivo de capturar informações sensíveis (senhas, mensagens, dados de cartão).

### 2.2 Como funciona, na prática (visão de alto nível)

| Fase | O que acontece |
|---|---|
| **1. Hook de teclado** | O malware se registra no sistema operacional para interceptar eventos de teclado (via APIs como `SetWindowsHookEx` no Windows, ou bibliotecas de nível mais alto em Python) |
| **2. Registro** | Cada tecla pressionada é convertida em texto e gravada em um arquivo local, geralmente junto com contexto (janela ativa, timestamp) |
| **3. Furtividade** | Técnicas para dificultar detecção: rodar sem janela visível, se registrar para iniciar com o sistema, usar nomes de processo/arquivo disfarçados, ofuscar o próprio código |
| **4. Exfiltração** | Envio periódico do arquivo de log para o atacante — por e-mail, upload para um servidor, ou outro canal — sem o conhecimento da vítima |

### 2.3 Pseudocódigo comentado (lógica, não executável)

```
INÍCIO keylogger_simulado

    // Fase 1: registrar interceptador de eventos de teclado
    REGISTRAR listener_de_teclado:
        AO_DETECTAR tecla_pressionada:
            registro = formatar(timestamp_atual(), janela_ativa(), tecla_pressionada)
            anexar_em_arquivo("log_captura.txt", registro)
    FIM REGISTRAR

    // Fase 2 (conceito de furtividade — discutido, não implementado):
    //   - executar sem janela de console visível
    //   - registrar inicialização automática com o sistema
    //   - ofuscar nome do processo/arquivo
    // -> Estas técnicas são as que tornam um keylogger uma ameaça real e,
    //    por isso, não são detalhadas em nível de implementação aqui.

    // Fase 3 (conceito de exfiltração — discutido, não implementado):
    //   - rotina periódica de envio do arquivo de log por e-mail/rede
    // -> Omitido por ser a etapa que converte um experimento em uma
    //    ferramenta funcional de exfiltração de dados de terceiros.

FIM keylogger_simulado
```

> ⚠️ **Por que paramos no conceito aqui:** diferente do ransomware (onde dá para demonstrar o ciclo completo em arquivos de teste isolados, sem risco a terceiros), um keylogger funcional captura **qualquer coisa que o usuário digitar no sistema** — incluindo senhas e dados reais, mesmo em ambiente de teste — e a parte de "furtividade + envio automático" é exatamente o que o transforma em uma ferramenta de espionagem funcional. Por isso, essa parte do desafio foi resolvida pela via de **documentação técnica**, e não de implementação.

### 2.4 Evidência conceitual esperada (como seria documentado)

- Diagrama ou fluxograma do funcionamento (hook → log → furtividade → exfiltração)
- Print de um log de exemplo **fictício/estático**, criado manualmente para ilustrar o formato esperado (não gerado por um keylogger real em execução)

---

## 3. Reflexão sobre Defesa

### 3.1 Contra Ransomware

- **Backup 3-2-1**: 3 cópias dos dados, em 2 mídias diferentes, 1 delas off-line/off-site — a defesa mais eficaz, pois neutraliza o impacto do sequestro de dados
- **Patch management**: manter sistemas e softwares atualizados, já que muitos ransomwares exploram vulnerabilidades conhecidas
- **Segmentação de rede**: limitar propagação lateral em caso de infecção
- **EDR/Antivírus com detecção comportamental**: soluções modernas detectam padrões de criptografia em massa, não só assinaturas conhecidas
- **Princípio do menor privilégio**: usuários/processos com permissões mínimas necessárias reduzem o raio de impacto

### 3.2 Contra Keyloggers

- **Antivírus/Anti-spyware atualizado**: detecção por assinatura e comportamento de hooks de teclado suspeitos
- **Autenticação multifator (MFA)**: mesmo que a senha seja capturada, o segundo fator impede o acesso
- **Teclados virtuais / gerenciadores de senha com autopreenchimento**: reduzem a digitação de credenciais sensíveis
- **Firewall com monitoramento de saída (egress filtering)**: pode identificar conexões não usuais tentando exfiltrar dados
- **Sandboxing**: executar arquivos suspeitos em ambiente isolado antes de permitir no sistema principal
- **Conscientização do usuário**: evitar abrir anexos/links suspeitos, principal vetor de entrada de keyloggers

### 3.3 Defesa em camadas (visão geral)

| Camada | Ferramenta/Prática | Protege contra |
|---|---|---|
| Perímetro | Firewall, filtragem de e-mail | Entrada inicial do malware |
| Endpoint | Antivírus/EDR | Execução e comportamento malicioso |
| Dados | Backup 3-2-1, criptografia legítima | Perda/sequestro de dados |
| Identidade | MFA, gerenciador de senhas | Uso de credenciais capturadas |
| Humana | Treinamento e conscientização | Engenharia social, phishing |
| Ambiente de teste | Sandboxing, VMs isoladas | Contenção de qualquer comportamento inesperado |

---

## 4. Conclusão e Aprendizados

Este desafio permitiu compreender, na prática conceitual, o ciclo de vida de dois dos malwares mais comuns atualmente (ransomware e keylogger): como eles operam tecnicamente, por que são eficazes, e — o ponto mais importante — quais controles de segurança realmente mitigam cada um deles. A escolha por documentar em profundidade, em vez de implementar as versões furtivas/funcionais, reflete uma prática responsável de segurança: o entendimento técnico não depende de se produzir uma ferramenta de ataque operacional.

## 5. Referências

- [MITRE ATT&CK — Data Encrypted for Impact (T1486)](https://attack.mitre.org/techniques/T1486/)
- [MITRE ATT&CK — Input Capture (T1056)](https://attack.mitre.org/techniques/T1056/)
- [CISA — Ransomware Guidance](https://www.cisa.gov/stopransomware)
- [OWASP — Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
