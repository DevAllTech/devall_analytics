## [0.2.0] - 2026-12-10

### Mudancas

- **Versao alinhada entre os SDKs**: Flutter, TypeScript (npm `devall-analytics`) e .NET (NuGet `DevAllAnalytics`) passam a ter o mesmo numero de versao, com as mesmas features e o mesmo payload. Sem mudanca de codigo neste pacote em relacao a 0.1.2.

---

## [0.1.2] - 2026-12-08

### Mudancas

- **URL padrao nova**: `https://api-analytics.devalltech.dev/api/v1` (a API saiu da AWS). O dominio antigo `api-logs.devalltech.com.br` segue funcionando por ponte, mas sera desligado.

---

## [0.1.1] - 2026-03-20

### Correcoes

- **Fix encoding HTTP**: corrigido envio do body via `client.post()` que modificava o `Content-Type` de `application/json` para `application/json; charset=utf-8`, causando erro de validacao em alguns servidores. Agora usa `http.Request` com `utf8.encode()` explicito para controle total dos headers.
- **Rota batch dedicada**: eventos em lote agora sao enviados para `POST /events/batch` (antes usava a mesma rota `/events`).
- **Truncamento de message**: campo `message` e truncado automaticamente em 500 caracteres antes do envio, evitando rejeicao pela API.
- Removido `enableCompression: true` do exemplo basico (compressao deve ser opt-in).

---

## [0.1.0] - 2026-03-19

### Novidades

- **Compatibilidade Web**: corrigido uso de `dart:io` que quebrava na Web. Agora usa conditional imports para funcionar em todas as plataformas.
- **Retry com backoff**: falhas de rede (5xx) sao retentadas automaticamente ate 3 vezes com backoff exponencial.
- **Modo batch**: novo sistema de envio agrupado de eventos (`enableBatch`, `batchSize`, `flushInterval`, `flush()`).
- **URL configuravel**: parametro `baseUrl` no `init()` para ambientes self-hosted ou staging.
- **HTTP client injetavel**: parametro `httpClient` no `init()` para facilitar testes com mock.
- **Barrel file**: import unico via `package:devall_analytics/devall_analytics.dart` exporta tudo.
- **Modo offline**: eventos que falham no envio sao salvos localmente (SharedPreferences) e reenviados automaticamente quando a internet volta.
  - `enableOffline` (default: true) - ativa/desativa a fila offline
  - `offlineRetryInterval` (default: 2min) - intervalo de retry automatico
  - `maxOfflineEvents` (default: 500) - limite maximo de eventos offline
  - `retryOfflineEvents()` - metodo publico para trigger manual (ex: ao detectar mudanca de conectividade)
  - `offlinePendingCount` - consulta quantos eventos estao na fila
  - `clearOfflineEvents()` - limpa a fila offline

### Correcoes

- Validacao de token vazio (antes so validava `null`, agora tambem rejeita strings vazias).
- Campo `isPhysicalDevice` agora retorna valor correto por plataforma (antes usava `!kIsWeb` que era impreciso).
- Campo `ip` omitido do payload quando nulo (antes enviava `"ip": null`).

### Refatoracoes

- `getDefaultDeviceInfo()` agora e privado (detalhe de implementacao).
- Adicionado `reset()` para facilitar testes.
- Codigo movido para `lib/src/` seguindo convencoes do Dart.
- Testes reescritos com mock HTTP e cobertura real de payload, retry, batch e validacao.

---

## [0.0.4] - 2025-06-03

### Novidades

- Adicionado suporte interno a `deviceId` (UUID gerado localmente), permitindo rastrear a origem dos eventos por instalacao.
- Preparacao para futuras melhorias com suporte a identificacao por usuario (e-mail e nome).

### Refatoracoes

- Codigo mais limpo com tratamento padrao para campos opcionais como `timestamp` e `deviceInfo`.
- Agora, se `timestamp` nao for informado, sera atribuido automaticamente o horario atual.
- Se `deviceInfo` for omitido, e enviado como objeto padrao.
