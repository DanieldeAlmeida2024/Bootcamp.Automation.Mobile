# Versionamento — Bootcamp.Automation.Mobile

## MOBILE-QA 1.2.2 · 21/12/2026

- YAML-01 falha quando um fluxo contém mais de dois documentos YAML. Assim, um bloco de comandos após um segundo separador não passa silenciosamente pela validação estrutural.

## MOBILE-QA 1.2.1 · 11/12/2026

- A suíte estrutural rejeita `runScript` sem arquivo e `runFlow` sem arquivo ou lista de comandos. Também rejeita um `runFlow` que define as duas opções.
- A validação percorre subfluxos inline e verifica os caminhos estáticos em `samples/`. Os caminhos interpolados são resolvidos pelo Maestro em tempo de execução.
- A matriz e o README descrevem o escopo da validação. A execução dos fluxos exige Android ou iOS.
- Checkout 7.0.1 e setup-python 6.3.0 usam Node.js 24. A suíte estrutural roda com Python 3.12 e PyYAML 6.0.2 no GitHub Actions.

## MOBILE-QA 1.2.0 · 14/11/2026

- Troca a consulta pública ao JSONPlaceholder por fixture local determinística de usuário inexistente.
- O subfluxo de login exercita entrada no formulário, **sem enviar credenciais falsas ao serviço Wikipedia**.
- Testes estruturais verificam que o fluxo usa fixture offline, sem `http.get` e sem submeter formulário.
- Documentação específica de teste e README atualizados.

**Evidência exigida:** CI Python/PyYAML. Nenhuma execução Maestro em Android/iOS é declarada concluída; os testes de dispositivo permanecem pendentes.

## Histórico

As versões anteriores usam a fixture remota didática. Este commit não modifica APKs, ZIPs, outras telas ou a configuração de dispositivos.

## Reconciliação da documentação (14/11/2026)

Preservadas especificação, matriz histórica e duas visualizações UML da branch antiga, sem substituir os requisitos, plano de testes e scripts da main atual. O status vigente de execução depende do GitHub Actions; históricos de 11/11 não são homologação.
