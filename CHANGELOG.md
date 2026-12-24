# Changelog

## Ainda sem versão

- O ClipInbox mantém o arquivo intacto se ele contém apenas uma marca de ordem de bytes (BOM) incompleta.
- Uma linha em branco separa as anotações mesmo quando o texto anterior termina em um retorno de carro isolado (`\r`).

## 0.1.0

- Captura explícita do clipboard por atalho Win32 e bandeja.
- Append UTF-8 com timestamp local, preservação de conteúdo e tratamento de falhas.
- Anotação manual com Ctrl+Enter, rascunho preservado em erros e cancelamento seguro.
- Configuração JSON em AppData, atalho configurável e instância única por sessão.
- Inicialização com Windows opcional, por usuário, no executável distribuído.
- Testes de armazenamento, preferências, ciclo de captura e APIs Windows.
- Build PyInstaller onedir, ZIP, SHA-256 e publicação por tag no GitHub Actions.

Os registros efetivos de CI/build e a validação humana têm alcances diferentes;
consulta `docs/VALIDATION.md` e os relatórios da execução correspondente.
