# Checklist-Devolutiva-M1-Final
diff --git a/AUDIT_M1_COMMITS_6bad944_13d3063.md b/AUDIT_M1_COMMITS_6bad944_13d3063.md
new file mode 100644
index 0000000000000000000000000000000000000000..a367c471b8d795ddb0d9a53496cdb48c1e08dbbb
--- /dev/null
+++ b/AUDIT_M1_COMMITS_6bad944_13d3063.md
@@ -0,0 +1,114 @@
+# Auditoria M1 — commits 6bad944 e 13d3063
+
+## Escopo
+- Esta auditoria considera **somente** os commits `6bad944` e `13d3063`.
+- Arquivos realmente tocados por esses commits:
+  - `lib/data/database/database.dart`
+  - `lib/main.dart`
+  - `lib/presentation/providers/app_state.dart`
+  - `lib/presentation/screens/confirm_talhao_screen.dart`
+
+## Veredito
+**NÃO PASSA (parcial)**
+
+## Resultado da validação da declaração do dev mobile
+A declaração descreve corretamente parte do write-through, porém contém afirmações que **não batem** com o escopo/diff real desses dois commits.
+
+### Confirmado no código (dentro do escopo)
+1. Criação de sessão: UI chama `startSession()` e aguarda sucesso.
+2. `startSession()` persiste primeiro via `sessionNotifier.create(...)`.
+3. `addPonto()` persiste via `pointNotifier.create(...)` e recarrega sessão do DB.
+4. `updatePonto()` persiste observações com `observationNotifier.create(...)` (ou marca `semOcorrencia` no DB) e recarrega sessão.
+5. Recuperação pós-restart existe em `main.dart`, buscando draft no DB e fazendo `syncFromDatabase(...)`.
+6. Query de recuperação (`getOpenDraftSessionForUser`) existe em `database.dart`.
+
+### Não confirmado / contradito pela auditoria
+1. A declaração diz que `sessao_campo_screen.dart` foi alterado para `await addPonto` e usar ULID retornado.
+   - **Não ocorreu nesses commits**: o arquivo não está no conjunto de arquivos tocados.
+   - No estado atual do código, `_adicionarPontoManual` ainda é `void`, usa ID local por timestamp e chama `addPonto(...)` sem `await`.
+2. A declaração diz que `detalhe_ponto_screen.dart` foi alterado para `await updatePonto`.
+   - **Não ocorreu nesses commits**: o arquivo não está no conjunto de arquivos tocados.
+   - No estado atual, `_handleConcluir` ainda é `void` e chama `updatePonto(...)` sem `await`.
+3. A declaração diz que `addPonto()` retorna `Future<String?>` com ULID.
+   - **Não confere com o código**: assinatura atual é `Future<bool>`.
+
+## Evidências objetivas
+1. `confirm_talhao_screen.dart::_handleIniciarSessao()` aguarda `startSession(sessaoTemp)` e só navega se `success`.
+2. `app_state.dart::startSession()` chama `sessionNotifierProvider.notifier.create(...)` e depois `syncFromDatabase(...)`.
+3. `app_state.dart::addPonto()` chama `pointNotifierProvider.notifier.create(...)` e depois `_reloadSessionFromDatabase()`.
+4. `app_state.dart::updatePonto()` chama `observationNotifierProvider.notifier.create(...)` (ou `markPointSemOcorrencia`) e recarrega sessão.
+5. `main.dart::_checkForOpenSessions()` busca draft com `getOpenDraftSessionForUser(...)`, carrega pontos e sincroniza RAM.
+6. `database.dart::getOpenDraftSessionForUser()` implementa query de sessão draft mais recente não deletada.
+7. `sessao_campo_screen.dart::_adicionarPontoManual()` ainda cria ID local por timestamp e não usa `await` em `addPonto`.
+8. `detalhe_ponto_screen.dart::_handleConcluir()` chama `updatePonto(...)` sem `await`.
+
+## Gaps/alertas para M1
+- `SessaoAtivaNotifier.updateSession()` permanece RAM-only (`state = sessao`).
+- Fluxo principal ainda possui risco de corrida:
+  - adicionar ponto: navegação usa ID local antes de confirmação persistida;
+  - concluir ponto: navega sem aguardar gravação.
+- No escopo auditado, não há evidência explícita de `PointNotifier.update/delete` e `ObservationNotifier.update/delete` acionados pela UI.
+
+## Source of truth
+- A arquitetura **tenta** usar DB como source-of-truth (write-through + reload + recovery).
+- Porém, com os gaps acima, o requisito M1 estrito ainda fica **parcial** neste recorte.
+
+## Repro manual (anti-perda) com risco residual
+1. Criar sessão (confirmação de talhão) e adicionar ponto.
+2. Concluir ponto com observação.
+3. Matar app imediatamente após ações de salvar/navegar.
+4. Reabrir app.
+
+Comportamento esperado pelo desenho: sessão draft deve ser recuperada do DB.
+Risco observado: como há caminhos sem `await` na UI, existe janela de corrida em que navegação ocorre antes de concluir escrita.
+
+
+## Aditivo — Issue #2 (Migração v6→v7 sem lógica incremental ativa)
+
+### Veredito do Issue #2
+**NÃO RESOLVIDO (continua risco futuro)**
+
+### O que a declaração acerta
+- Existe documentação de histórico de migração e diretrizes de migração incremental.
+- Existem templates comentados para migrações futuras (v6→v7 e v7→v8).
+- Continua a proteção para versões pré-v6 (`from < 6` lança exceção).
+
+### O que a declaração não comprova na prática
+- Não existe bloco **ativo** de migração incremental executável para `from >= 6`.
+- Hoje, `schemaVersion` permanece em `6`, e `onUpgrade` só rejeita `<6`; para upgrades de produção futuros (ex.: 6→7) o comportamento atual é no-op até alguém implementar/descomentar blocos reais.
+- Portanto, o código atual entrega **framework/documentação**, mas não uma migração incremental efetiva já pronta para versão superior.
+
+### Evidências específicas
+1. `schemaVersion` ainda é `6`.
+2. `onUpgrade` possui apenas regra ativa para `from < 6` (throw).
+3. Blocos v6→v7 e v7→v8 estão comentados (template).
+4. Há bloco de MIGRATION HISTORY com recomendações, mas é documental.
+
+### Conclusão prática para o GAP #2
+- O risco descrito por Luís (upgrade futuro sem lógica ativa) **permanece** se a versão for incrementada sem adicionar blocos reais no `onUpgrade`.
+- Classificação: **HIGH** procede como alerta de engenharia de release.
+
+
+## Aditivo — Issue #3 (Validação de mídia por substring)
+
+### Veredito do Issue #3
+**PARCIALMENTE RESOLVIDO**
+
+### O que foi efetivamente corrigido
+- A validação deixou de ser somente substring e passou a executar validação física com `File.exists()`.
+- Também passou a validar `File.length()` para detectar arquivos corrompidos (0 bytes).
+- O debug export agora agrega resultados estruturados (`invalid_photos`, `invalid_audios`, totais e flag `has_invalid_media`).
+- Foi introduzido `MediaValidationResult` com tipagem de erro (`invalid_format`, `file_not_found`, `corrupted_file`, `access_error`).
+
+### Limitação residual (não totalmente alinhada ao problema descrito)
+- Ainda existe um gate inicial por substring (`filePath.contains('/photos/'|'/audio/')`) antes do check físico.
+- Portanto, permanece possível classificar como `invalid_format` um arquivo que **existe fisicamente** em diretório não padrão (cenário de falso negativo mencionado pelo cliente).
+
+### Evidências específicas
+1. `MediaValidationResult` existe e serializa os campos de diagnóstico.
+2. `_validateMediaFile()` executa precheck por diretório esperado e depois `File.exists()`/`File.length()`.
+3. `generateDebugExportPackage()` usa `_validateMediaFile()` em cada mídia e publica `media_validation` no manifest.
+
+### Conclusão prática para o GAP #3
+- Houve avanço real e relevante (validação física e melhor observabilidade).
+- Mas, sob o critério estrito do problema original (evitar falsos negativos por path não padrão), a solução fica **parcial** por manter o filtro de formato como bloqueio inicial.
