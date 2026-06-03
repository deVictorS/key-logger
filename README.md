# Key Logger 🔐

Um programa Python que registra as teclas pressionadas e envia os logs via email. **PROJETO EXCLUSIVAMENTE EDUCACIONAL.**

## ⚠️ AVISO LEGAL CRÍTICO

**Este projeto é APENAS para fins educacionais e de pesquisa de segurança defensiva.**

O uso não autorizado deste software para:
- Capturar informações de terceiros
- Roubar senhas ou dados pessoais
- Invadir sistemas
- Violar privacidade de pessoas

**É CRIME e pode resultar em:**
- ⚠️ Prisão e encarcercação
- 💰 Multas significativas
- 📋 Antecedentes criminais
- ⚖️ Processos civis e criminais

**Use apenas em seu próprio dispositivo para fins educacionais!**

## 📋 Descrição

Key Logger é um programa Python que captura as teclas pressionadas no teclado e as registra em memória. Quando um limite é atingido, o programa envia o log automaticamente via email usando SMTP.

## 🎯 Funcionalidade

- ✅ Captura em tempo real de teclas pressionadas
- ✅ Registro de caracteres especiais
- ✅ Detecção de teclas de espaço e enter
- ✅ Tratamento de backspace
- ✅ Envio automático de logs via email
- ✅ Limite configurável de caracteres antes do envio
- ✅ Integração com Gmail SMTP

## 🛠️ Requisitos

- **Python 3.x**
- **pynput** - Biblioteca para captura de teclado
- **smtplib** - Biblioteca padrão para email (incluída no Python)

### Instalação de dependências

```bash
pip install pynput
```

## ⚙️ Configuração

### Editar Credenciais do Gmail

No arquivo `main.py`, configure:

```python
email = "seu_email@gmail.com"           # Seu email Gmail
password = "sua_senha_app"              # Senha de app (não a senha regular)
email_char_limit = 1000                 # Caracteres antes de enviar
```

### Obter Senha de App Gmail

1. Acesse: https://myaccount.google.com/apppasswords
2. Selecione "Mail" e "Windows Computer" (ou seu dispositivo)
3. Copy a senha gerada
4. Cole a senha no código

## 🚀 Como usar (Ambiente Educacional Controlado)

```bash
python main.py
```

O programa começará a capturar teclas imediatamente e rodará indefinidamente até pressionar `ESC`.

## 📝 Estrutura do Código

### `main.py`

**Imports:**
- `smtplib` - Envio de emails
- `subprocess` - Execução de processos do sistema
- `threading` - Multithreading
- `pynput.keyboard` - Captura de teclado
- `email.mime.text` - Formatação de email

**Variáveis Globais:**
```python
fullog = ''                    # Log completo acumulado
words = ''                     # Palavras sendo digitadas
email_char_limit = 1000        # Limite de caracteres para envio
email = ""                     # Email para envio/recebimento
password = ""                  # Senha do Gmail
```

**Funções:**

| Função | Descrição |
|--------|-----------|
| `on_press(key)` | Callback executado cada vez que uma tecla é pressionada |
| `send_log()` | Envia o log acumulado via email SMTP |

**Fluxo de Captura:**

```
Tecla Pressionada
    ↓
on_press() callback
    ↓
Verificar tipo de tecla
    ↓
├─ Espaço/Enter → Adiciona espaço, acumula em fullog
├─ Shift → Ignora
├─ Backspace → Remove último caractere
├─ ESC → Para o programa
├─ Char normal → Adiciona à palavras
└─ Especial → Adiciona <nome_da_tecla>
    ↓
Verificar se atingiu limite
    ↓
Se sim → send_log() → Envia email → Limpa log
```

## 📊 Formato do Log Enviado

```
olaseunomedeusuáriominhasenh asenhadomeubancodigenhadobanconumero12345
```

Log acumulado em memória e enviado quando atinge 1000 caracteres.

## 🔑 Teclas Especiais Capturadas

| Tecla | Representação |
|-------|---------------|
| Espaço | ` ` (espaço) |
| Enter | ` ` (espaço) |
| Backspace | (remove último char) |
| Shift | (ignorado) |
| ESC | Para o programa |
| Tab | `<tab>` |
| Delete | `<delete>` |
| Caps Lock | `<caps_lock>` |
| Alt | `<alt>` |
| Ctrl | `<ctrl>` |

## 💡 Como Funciona

1. **Inicialização** - Conecta ao servidor SMTP do Gmail
2. **Listener Ativo** - Listener do pynput fica em background capturando teclado
3. **Acumulação** - Teclas são acumuladas em `fullog`
4. **Envio Automático** - Quando atinge 1000 caracteres, envia via email
5. **Continuidade** - Continua capturando indefinidamente

## ⚠️ Riscos e Implicações

### Técnicas de Defesa

- ✅ Usar senhas únicas e fortes
- ✅ Ativar autenticação de dois fatores (2FA)
- ✅ Usar gerenciadores de senha
- ✅ Manter antivírus/anti-malware atualizado
- ✅ Ser cuidadoso com downloads e instalações
- ✅ Verificar permissões de programas
- ✅ Manter sistema atualizado
- ✅ Usar VPN em redes públicas

### Indicadores de Infecção

- Computador mais lento
- Programas iniciando sem permissão
- Travamentos frequentes
- Emails sendo enviados automaticamente
- Câmera/microfone ativando sozinhos
- Consumo anormal de dados

## 🎓 Conceitos de Segurança Demonstrados

**Conceitos Maliciosos:**
- Captura de teclado sem consentimento
- Roubo de informações pessoais
- Envio não autorizado de dados
- Backdoor/persistência

**Conceitos Defensivos Relacionados:**
- Detecção de malware
- Monitoramento de rede
- Análise comportamental
- Isolamento de processos

## 📚 Ferramentas Legítimas Similares

Para fins legítimos de monitoramento:
- Windows Event Viewer
- Linux Auditd
- Wireshark (análise de rede)
- Process Monitor (análise de processos)
- Ferramentas de administração de TI

## 🔒 Proteção Contra Key Loggers

```python
# Usar autenticação biométrica
# Usar WebAuthn/FIDO2
# Usar Hardware Security Keys
# Teclados virtuais em browsers
# Verificação de integridade de sistema
```

## 📄 Estrutura do Email Enviado

```
To: seu_email@gmail.com
From: seu_email@gmail.com
Subject: Log de Teclas
Content-Type: text/plain; charset="utf-8"

[Conteúdo do log - até 1000 caracteres]
```

## 🛑 Como Parar o Programa

- Pressione a tecla `ESC`
- Ou encerre o processo (Ctrl+C no terminal)

## 🚨 Sinais de Alerta

Se você suspeita que seu computador está infectado com um key logger:

1. **Isolar o Computador** - Desconectar da internet
2. **Fazer Backup** - De dados importantes em dispositivo externo
3. **Inicializar em Safe Mode** - Para executar antivírus
4. **Varrer o Sistema** - Com múltiplos programas antivírus
5. **Resetar Senhas** - De outro dispositivo limpo
6. **Procurar Ajuda Profissional** - Se persistir

## 📋 Checklist de Segurança

- [ ] Nunca use este código em máquinas alheias
- [ ] Use apenas em seu próprio dispositivo para aprendizado
- [ ] Estude com fins educacionais e defensivos
- [ ] Entenda as implicações legais
- [ ] Aprenda sobre defesa contra key loggers
- [ ] Proteja seus próprios dispositivos
- [ ] Respeite a privacidade dos outros

## 📄 Licença

Este projeto não possui licença especificada.

## 👨‍💻 Autor

[deVictorS](https://github.com/deVictorS)

---

## ⚖️ AVISO FINAL

Este código é fornecido **APENAS** para fins educacionais em um ambiente controlado e pessoal. 

**USAR EM MÁQUINAS DE TERCEIROS SEM CONSENTIMENTO É CRIME.**

A segurança ofensiva deve ser estudada responsavelmente, de forma ética e legal. Use seu conhecimento para proteger, não para prejudicar.

**Sua responsabilidade: Não use este código para fins maliciosos.**
