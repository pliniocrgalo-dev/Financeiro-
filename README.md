# Meu Financeiro

Aplicativo de controle financeiro pessoal em português, com valores em reais.

## Recursos
- Painel mensal de receitas, despesas e saldo.
- Lançamentos com edição e exclusão.
- Categorias: Casa, Trabalho, Diversão, Transporte, Saúde, Alimentação e Outros.
- Relatórios por grupo.
- Exportação/importação de backup JSON e exportação CSV.
- Interface responsiva para celular e computador.
- Armazenamento local no dispositivo e suporte básico offline.

## Gerar APK
O workflow **Build Meu Financeiro APK** em GitHub Actions compila um APK de depuração quando há push na branch `main` ou quando acionado manualmente em Actions.

O artefato gerado se chama `Meu-Financeiro-APK`.

## Limitações atuais
Os dados ficam no armazenamento local do navegador/aplicativo. Login, banco de dados remoto e sincronização entre dispositivos ainda não foram implementados. Este APK é de depuração e não está assinado para publicação na Play Store.