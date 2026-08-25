# Agente de Ocorrências (AgenteMalSubito)

App para registro e geração de relatórios de ocorrências em terminais de ônibus (mal súbito, acidente com usuário e acidente com coletivo), com redação assistida por IA.

## Funcionalidades

- Fluxo em formato de chat para coletar os dados da ocorrência (mal súbito, acidente com usuário, acidente com coletivo)
- Geração automática do relatório formal via IA (Groq API)
- Fallback offline: gera o relatório por template local quando não há internet ou chave de API configurada
- Correção do relatório por instrução em linguagem natural
- Anexo de até 2 fotos por ocorrência
- Exportação em PDF e compartilhamento via WhatsApp
- Histórico local das últimas 100 ocorrências
- Funciona como app Android (Capacitor) ou direto no navegador (versão web)

## Stack

- Vanilla JS em um único arquivo HTML (`www/index.html`), sem bundlers
- [Capacitor 6](https://capacitorjs.com/) para empacotar como app Android
- [jsPDF](https://github.com/parallax/jsPDF) para geração de PDF
- [Groq API](https://console.groq.com/) (modelo `openai/gpt-oss-120b`) para redação dos relatórios
- `localStorage` para configurações e histórico

## Como rodar

### Versão web

Basta abrir `www/index.html` em um navegador, ou hospedar a pasta `www/` em qualquer serviço de arquivos estáticos (GitHub Pages, Netlify, etc). O app detecta automaticamente que não está em um ambiente nativo e usa download de PDF / abertura de link do navegador em vez dos plugins do Capacitor.

### Versão Android

```bash
npm install
npx cap sync android
```

Depois, abra a pasta `android/` no Android Studio para rodar ou gerar o APK.

## Configuração

Na tela de Configurações do app, informe:

- **Chave da API Groq** (obtida em [console.groq.com](https://console.groq.com) → API Keys) — necessária para a geração do relatório por IA
- Terminal e nome do atendente padrão (preenchidos automaticamente nos relatórios)

Sem chave configurada ou sem internet, o app gera o relatório por um template local (sem IA).

## Licença

Uso interno / pessoal.
