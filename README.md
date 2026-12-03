<div align="center">

# VIVEIRO | TAND

**Monitoramento de tanques de piscicultura com Internet das Coisas**

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?style=flat-square&logo=php&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-IoT-19473F?style=flat-square&logo=espressif&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-simulação-19473F?style=flat-square)

Projeto acadêmico de Sistemas de Informação — UNIVILLE, 2026.

[Visão geral](#visão-geral) · [Arquitetura](#arquitetura) · [Instalação](#instalação) · [Simulação](#simulação-no-wokwi) · [API](#api) · [Testes](#testes-e-limitações)

</div>

## Visão geral

O VIVEIRO é um sistema web para acompanhamento de tanques de piscicultura. Um ESP32 simulado lê a temperatura da água por meio de um sensor DS18B20 e transmite os dados ao Laravel via Wi-Fi e HTTP. A aplicação armazena as leituras e apresenta indicadores para auxiliar o acompanhamento dos tanques.

O protótipo foi validado com **Wokwi**, sem montagem de hardware físico.

![Painel de monitoramento](docs/images/painel.png)

### Funcionalidades

- Cadastro e autenticação de usuários.
- Cadastro de múltiplos tanques e associação automática de um sensor a cada tanque.
- Monitoramento de temperatura e indicadores normal, atenção, crítico e sem leitura.
- Atualização automática do painel e dos detalhes do tanque, por polling a cada cinco segundos.
- Temperatura mínima, média e máxima do dia, por sensor.
- Registro manual de arraçoamento, mortalidade e pH cadastrado.
- Relatórios com leituras recentes e registros de manejo; tela de alertas.
- Horários de temperatura e alimentação apresentados no fuso brasileiro, com armazenamento em UTC para novos registros.

| Detalhes do tanque | Alertas |
| --- | --- |
| ![Detalhes](docs/images/detalhes-tanque.png) | ![Alertas](docs/images/alertas.png) |

<details>
<summary>Visualizar tela de relatórios</summary>

![Relatórios](docs/images/relatorios.png)

</details>

## Arquitetura

```mermaid
flowchart LR
    A[DS18B20] -->|OneWire / GPIO 4| B[ESP32 no Wokwi]
    B -->|Wi-Fi / HTTP POST| C[API Laravel]
    C -->|Validação e transação| D[(SQLite)]
    D --> E[Controllers Laravel]
    E -->|HTML e JSON| F[Dashboard e detalhes]
    F -->|Polling a cada 5 s| E
```

O firmware consulta o sensor e envia a temperatura em ciclos com pausa de 10 segundos. A API registra cada leitura no histórico e atualiza a temperatura atual do sensor em uma transação. As interfaces de monitoramento consultam os dados periodicamente, sem recarregar a página inteira. Arraçoamento e mortalidade são registrados manualmente.

### Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Firmware | C++ / Arduino, OneWire, DallasTemperature, WiFi, HTTPClient |
| Simulação | ESP32, DS18B20, Wokwi, PlatformIO |
| Backend | PHP, Laravel 13, Eloquent, Fortify |
| Frontend | Blade, JavaScript, Tailwind CSS, Vite, Livewire |
| Persistência | SQLite (ambiente validado); configuração MySQL também prevista no projeto |
| Testes | Pest / PHPUnit |

### Estrutura do repositório

```text
tand/
├── esp32-tand/
│   ├── src/main.cpp          # Firmware do ESP32
│   ├── diagram.json         # Circuito virtual
│   ├── platformio.ini       # Placa e dependências
│   └── wokwi.toml           # Configuração da simulação
├── sistema-controle-tand/
│   ├── app/                 # Models e controllers
│   ├── database/migrations/ # Estrutura do banco
│   ├── resources/           # Views e estilos
│   ├── routes/              # Rotas web e API
│   ├── tests/               # Testes automatizados
│   └── .env.example         # Configuração de exemplo
├── docs/images/             # Imagens da documentação
└── README.md
```

## Instalação

### 1. Pré-requisitos

Instale as ferramentas abaixo e certifique-se de que estão disponíveis no terminal:

- [Git](https://git-scm.com/downloads)
- [PHP](https://www.php.net/downloads.php) **8.4.1 ou superior na série 8.4** (desenvolvimento validado com PHP 8.4.27; a suíte de testes exige PHP 8.4)
- [Composer 2](https://getcomposer.org/download/)
- [Node.js](https://nodejs.org/) **22.18 ou superior na série 22** e npm (validado com Node 22.23.4)
- [Visual Studio Code](https://code.visualstudio.com/), com as extensões [PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) e [Wokwi Simulator](https://marketplace.visualstudio.com/items?itemName=Wokwi.wokwi-vscode).

O PHP precisa ter as extensões usuais do Laravel, incluindo `pdo_sqlite`, `sqlite3`, `mbstring`, `openssl`, `dom`, `xml`, `xmlwriter`, `fileinfo` e `curl`. Ative-as no `php.ini` se necessário. No Linux, instale os pacotes equivalentes da distribuição para PHP 8.4. No Windows, use uma distribuição PHP 8.4 e o Composer configurado para esse executável. Confira `php --ini` e `php -m` se houver dúvidas.

```bash
git --version
php -v
composer --version
node -v
npm -v
```

### 2. Clonar o repositório

Em Linux (Bash) ou Windows (PowerShell):

```bash
git clone https://github.com/karolinaferreiraa/tand.git
cd tand/sistema-controle-tand
composer install
```

Se o repositório já estiver clonado, utilize a pasta existente. Não sobrescreva um `.env` ou banco de dados que já contenha dados.

### 3. Configurar o ambiente e o banco

A configuração original de exemplo utiliza MySQL. Para reproduzir a demonstração sem instalar um servidor de banco, recomendamos SQLite.

**Linux — Bash** (primeira instalação):

```bash
cp .env.example .env
touch database/database.sqlite
```

**Windows — PowerShell** (primeira instalação):

```powershell
Copy-Item .env.example .env
if (-not (Test-Path database/database.sqlite)) {
    New-Item -ItemType File database/database.sqlite
}
```

Abra `.env` e ajuste:

```dotenv
APP_NAME=VIVEIRO
APP_URL=http://127.0.0.1:8000
APP_LOCALE=pt_BR
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=pt_BR
DB_CONNECTION=sqlite
```

Comente ou remova as linhas `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME` e `DB_PASSWORD` copiadas da configuração MySQL. Sem `DB_DATABASE`, o Laravel utilizará `database/database.sqlite`. Não altere o fuso global UTC do Laravel.

Em ambos os sistemas, execute:

```bash
php artisan key:generate
php artisan optimize:clear
php artisan migrate
npm ci
```

Se estiver atualizando uma instalação existente, mantenha seu `.env`, sua `APP_KEY` e seu banco, e aplique somente as migrations pendentes. Nunca utilize `migrate:fresh` em um banco que deseja preservar.

### 4. Iniciar o sistema web

Abra dois terminais na pasta `sistema-controle-tand`.

**Terminal 1 — Laravel**

```bash
php artisan serve --host=127.0.0.1 --port=8000
```

**Terminal 2 — Vite**

```bash
npm run dev
```

Mantenha ambos em execução e abra **http://127.0.0.1:8000**.

> Alternativamente, `npm run build` gera os arquivos estáticos para execução sem o servidor de desenvolvimento do Vite.

### 5. Preparar um tanque para a demonstração

1. Crie uma conta na interface de cadastro e faça login.
2. Cadastre um tanque pelo botão **Cadastrar novo tanque**. Um sensor será criado automaticamente.
3. Utilize os seguintes dados fictícios, ou outros coerentes com a validação do formulário:

| Campo | Valor de demonstração |
| --- | --- |
| Identificação | Tanque 1 |
| Espécie | Tilápia |
| Dimensões | 10 m × 5 m × 1,5 m |
| Volume estimado | 75 m³ |
| Alevinos iniciais | 500 |
| Data de povoamento | Data local atual |
| Faixa ideal | 24 a 30 °C |
| Limites de alerta | 24 a 30 °C |
| Limites críticos | 22 a 34 °C |
| pH cadastrado | 7,0 |

Os valores acima são apenas dados de teste, não recomendações de manejo.

Confira o ID real do sensor cadastrado:

```bash
php artisan tinker
```

```php
\App\Models\Sensor::get(['id_sensores', 'id_tanque'])->toArray();
```

Digite `exit` para sair (se aparecer `(END)`, pressione `q` primeiro).

O firmware usa `id_sensores: 1` por padrão. Se o sensor escolhido tiver outro ID, altere o valor no JSON montado em `esp32-tand/src/main.cpp` e compile novamente. Não confunda ID do tanque com ID do sensor.

## Simulação no Wokwi

### Circuito

![Esquema elétrico](docs/images/circuito.svg)

| Componente | Ligação |
| --- | --- |
| DS18B20 VCC | ESP32 3V3 |
| DS18B20 GND | ESP32 GND |
| DS18B20 DQ | ESP32 GPIO 4 |
| Resistor 4,7 kΩ | Entre GPIO 4 e 3V3 (pull-up) |

O circuito virtual completo está em [`esp32-tand/diagram.json`](esp32-tand/diagram.json). A placa simulada é ESP32 DevKit C V4; o firmware utiliza o ambiente PlatformIO `esp32dev`.

### Compilar e executar

1. Com Laravel e Vite em execução, abra a pasta `esp32-tand` como projeto no VS Code.
2. Aguarde a inicialização do PlatformIO. Use **PlatformIO: Build** pela paleta de comandos ou o terminal do PlatformIO com:

   ```bash
   pio run
   ```

   Se o comando não estiver no PATH, use o terminal integrado do PlatformIO. Em uma instalação padrão no Linux, também é possível executar `~/.platformio/penv/bin/pio run`.

3. Confira se a compilação terminou com `SUCCESS`. Os arquivos `.pio/build/esp32dev/firmware.bin` e `firmware.elf` são utilizados pelo `wokwi.toml`.
4. Abra a paleta com `Ctrl + Shift + P`, selecione **Wokwi: Start Simulator** e siga as instruções de ativação da extensão, se solicitadas.
5. A comunicação local utiliza o Private IoT Gateway integrado ao Wokwi para VS Code. Verifique se ele está disponível e funcionando na sua instalação. O firmware usa a rede `Wokwi-GUEST` (sem senha) e o endereço `http://host.wokwi.internal:8000` para alcançar o Laravel local.
6. Mantenha a aba do simulador visível durante o teste. Clique no DS18B20 para variar a temperatura e acompanhe o monitor serial e o painel no navegador.

Saída esperada no monitor serial (exemplo):

```text
Wi-Fi conectado!
Código HTTP: 200
{"mensagem":"API do TAND funcionando!","status":"ok"}
Temperatura: 27.50
Código HTTP: 201
{"mensagem":"Temperatura registrada com sucesso!","id_leitura":1}
```

O identificador da leitura varia de acordo com o banco. Para observar uma alteração na interface, aguarde o próximo envio do sensor e a próxima consulta do navegador (tipicamente, até cerca de 20 segundos).

### Roteiro de teste rápido

Com a faixa de exemplo acima, simule 27 °C (normal), 32 °C (atenção), 40 °C (crítico) e volte a 27 °C. Verifique o painel, os detalhes do tanque e os alertas. Ao consultar a tela de relatórios, confira as leituras recentes. Alertas e relatórios podem exigir reabrir a página ou recarregá-la.

## API

| Método | Rota | Função |
| --- | --- | --- |
| GET | `/api/teste` | Verificar disponibilidade da API |
| POST | `/api/leituras` | Registrar uma leitura de temperatura |
| GET | `/dashboard/dados` | Consultar dados dos tanques do usuário autenticado |
| GET | `/tanques/{id}` | Visualizar tanque; retorna JSON quando solicitado com `Accept: application/json` |

Exemplo de corpo do POST:

```json
{
  "id_sensores": 1,
  "temperatura": 27.5
}
```

A API exige um sensor existente e temperatura numérica entre -55 e 125 °C. Uma leitura válida retorna HTTP 201 e seu identificador.

### Testar sem o Wokwi

**Linux — Bash**

```bash
curl -X POST http://127.0.0.1:8000/api/leituras \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"id_sensores":1,"temperatura":27.5}'
```

**Windows — PowerShell**

```powershell
$body = @{ id_sensores = 1; temperatura = 27.5 } | ConvertTo-Json
Invoke-RestMethod -Uri 'http://127.0.0.1:8000/api/leituras' `
    -Method Post -ContentType 'application/json' -Body $body
```

Utilize um ID existente. Para verificar o monitoramento independente, crie outro tanque, descubra o ID do sensor associado e envie uma leitura para ele.

## Testes e limitações

### Validação

A demonstração foi validada manualmente em Linux Mint, com SQLite: login, cadastro de tanques, arraçoamento, mortalidade, relatórios, comunicação Wokwi–Laravel, atualização automática e mudança dos indicadores. Uma segunda leitura via HTTP foi usada para validar o encaminhamento para outro sensor.

```bash
php artisan test --filter=TanqueScreensTest
# Suíte completa:
php artisan test
```

### Limitações conhecidas

- Protótipo acadêmico local; hardware físico ainda não validado.
- Somente a temperatura é medida automaticamente; o pH é cadastrado manualmente e não vem do DS18B20.
- Um ESP32 simulado envia leituras para um sensor por vez; a API aceita múltiplos IDs de sensores.
- A classificação utiliza faixa ideal e limites críticos. Os campos adicionais de alerta são armazenados, mas não participam da regra atual.
- A API de ingestão não autentica dispositivos: não exponha o servidor à internet. Para produção seriam necessários autenticação de dispositivos, HTTPS e revisão de segurança.
- Registros de arraçoamento anteriores à correção de fuso podem conter horários inconsistentes.

### Solução de problemas

| Problema | Verificação |
| --- | --- |
| `ViteManifestNotFoundException` | Execute `npm ci` e mantenha `npm run dev` ativo, ou gere o build. |
| Erro de banco ou driver | Confira `DB_CONNECTION=sqlite`, o arquivo `database/database.sqlite` e a extensão `pdo_sqlite`; execute `php artisan migrate`. |
| Firmware não encontrado | Compile o projeto `esp32-tand` com PlatformIO antes de iniciar o Wokwi. |
| HTTP negativo ou falha de conexão | Confirme Laravel na porta 8000 e o gateway local do Wokwi. |
| HTTP 422 | Confira o JSON, o ID existente do sensor e a temperatura. |
| Tanque sem leitura | Verifique se o firmware envia o ID correto e recebe HTTP 201. |
| Texto relativo em inglês | Confira `APP_LOCALE=pt_BR` e execute `php artisan optimize:clear`. |

## Referências

- [Laravel](https://laravel.com/docs)
- [PlatformIO — compilação de projetos](https://docs.platformio.org/en/stable/userguide/cmd_run.html)
- [Wokwi para VS Code — PlatformIO](https://docs.wokwi.com/vscode/platformio)
- [Wokwi — configuração do projeto e gateway](https://docs.wokwi.com/vscode/project-config)
- [Wokwi — rede Wi-Fi do ESP32](https://docs.wokwi.com/guides/esp32-wifi)

---

<div align="center">
<strong>VIVEIRO · TAND</strong><br>
Projeto acadêmico de Internet das Coisas — UNIVILLE · 2026
</div>
