# Plano de testes — automação mobile Wikipedia

Versão 1.1.0 — 14/11/2026

## CI estático, executado em GitHub Actions

```bash
python -m pip install PyYAML==6.0.2
python -m unittest discover -s tests -p 'test_*.py' -v
```

| ID | Validação | Resultado esperado |
| --- | --- | --- |
| YAML-01 | Analisar todos os `.yaml` e `.yml` | Dois documentos por fluxo. O primeiro contém os metadados com `appId` e o segundo contém a lista de comandos. |
| YAML-02 | Validar `runFlow` e `runScript` | Comandos sem destino válido falham. Referências estáticas, inclusive dentro de `commands`, apontam para arquivos existentes em `samples/`. |
| YAML-03 | Verificar `android-flow` e `ios-flow` | `clearState` e `assertVisible` estão definidos |
| YAML-04 | Inspecionar fluxos avançados | Nenhum toque fictício em `Non existent view` |
| FILE-01 | Verificar binários | Mantém `wikipedia.apk/zip`, remove `sample.apk/zip` duplicados |

## Execução E2E manual obrigatória

- Android: `maestro test samples/android-flow.yaml`, depois `maestro test samples/android-advanced-flow.yaml`.
- iOS em macOS com simulador/app apropriado: `maestro test samples/ios-flow.yaml`, depois `maestro test samples/ios-advanced-flow.yaml`.
- Wikipedia Android composta: `maestro test samples/wikipedia-android-advanced/run-test.yml`.

Critérios: app instalado, versão identificada, comandos `tapOn` e `assertVisible` aprovados, erros e evidências capturados. **Esses testes não estão cobertos pelo workflow atual**, e seu resultado não deve ser indicado como aprovado antes de execução em dispositivo.

## MOBILE-QA 1.2.0 — fixture offline e login não submetido

| ID | Cenário | Evidência |
| --- | --- | --- |
| YAML-05 | `fetchTestUser.js` usa usuário local exclusivamente sintético | Teste de script e endereço `example.invalid` |
| YAML-06 | Fluxo `auth/login.yml` referencia fixture e não envia login fictício | Teste estrutural do YAML |
| YAML-07 | Ausência de dependência JSONPlaceholder na fixture de login | Teste sobre o arquivo JS |

**Limitações:** a validação não executa Wikipedia, não autentica usuários e não demonstra interações reais em Android/iOS. Para homologar, instalar o app na versão adequada e rodar `maestro test` nos fluxos correspondentes, coletando screenshots e status.

### MOBILE-QA 1.2.1 — verificação implementada

As regressões `test_fixture_login_offline` e `test_login_e_cadastro_nao_enviam_credenciais` em `tests/test_fluxos_maestro.py` verificam que a fixture não consulta serviço remoto, que ambos os fluxos usam scripts sintéticos locais e que terminam com comandos de voltar sem pressionar botões de submissão. O CI continua estrutural; execução em emulador/dispositivo permanece pendente.
