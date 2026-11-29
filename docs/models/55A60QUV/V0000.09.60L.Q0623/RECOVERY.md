# Recovery — 55A6NV after factory reset

**Purpose:** Restaurar a Lane 1 (Alvidaa Home externo) após um reset de fábrica da TV.

> **Applies to `55A6NV` (platform model `55A60QUV`) on `MTK9603`, VIDAA `U09.60`,
> firmware `V0000.09.60L.Q0623`.** Este guia pressupõe que o pairing (certificado
> MQTT + credenciais) foi feito anteriormente. Se o pairing está expirado, execute
> o procedimento de emparelhamento primeiro.

**✅ Watcher (atualizado 2026-11-29):** O botão Home retorna ao Alvidaa depois
de um ciclo de energia real — inclusive na **primeira** pressão após o boot, sem
abrir o app antes. A falha anterior não era o identity gate: o arquivo
`/APPS/websdk/Appinfo.json` tinha desaparecido, então o tile não existia e a
applist (montada no boot) não tinha `vidaa-home`. O instalador agora cria o
registro quando ele está ausente. Ver
[02-registry-recovery.md](./findings/02-registry-recovery.md),
[03-post-reboot-verification.md](./findings/03-post-reboot-verification.md) e
[04-second-power-cycle.md](./findings/04-second-power-cycle.md).

## Estado pós-reset

Depois de um reset de fábrica, a TV volta ao estado original:
- ❌ Alvidaa Home instalado (tile `vidaa-home`) removido
- ❌ Configuração de watcher desativada
- ✅ Pairing MQTT ainda pode estar ativo (tokens podem ter validade de 30 dias)
- ✅ Servidor externo ainda pode estar rodando

## Verificar estado do pairing

### Opção 1: Tentar conectar ao TV (mais rápido)

No seu notebook (onde o servidor roda):

```bash
cd /home/profgabriel/alvidaa
python3 -I server/vidaa_server.py 192.168.15.30 8765
```

Observe a saída:
- **Se aparecer "connected to TV at 192.168.15.30:36669 (token auth)"** → Pairing ainda válido
- **Se aparecer "MQTT rejected (rc=134...)"** → Token expirado, precisa re-pairar
- **Se aparecer "TV not reachable"** → TV offline ou IP mudou

### Opção 2: Verificar tokens

```bash
cat server/keys/tokens.json | python3 -m json.tool
```

Se o arquivo estiver vazio ou não existir, o pairing necessita ser refeito.

## Procedimento A: Pairing ainda válido

Se o pairing estiver ativo, basta reinstalar a launcher:

### Passo 1: Verificar configuração do servidor

```bash
cat server/config.json | python3 -m json.tool
```

O `serverUrl` deve estar apontando para o IP correto do notebook no LAN.

### Passo 2: Instalar o Alvidaa Home

1. Certifique-se de que o servidor está rodando:
   ```bash
   cd /home/profgabriel/alvidaa
   python3 -I server/vidaa_server.py 192.168.15.30 8765
   ```

2. Na TV, abra o navegador e acesse:
   ```
   http://192.168.15.99:8765/install-alvidaa-home.html
   ```
   (192.168.15.99 = IP do notebook servidOR)

3. Clique em "Add Home" (não em "Remove")

4. A TV mostrará: `status: 200`. Se o registro já existe, a resposta é
   `{"alreadyInstalled":true}` e nada é reescrito — pode clicar sem medo.

5. Reinicie a TV (Settings → System → Restart ou tire da tomada) para
   refrescar a lista de apps. A applist é montada no boot: standby não basta.

### Passo 3: Verificar instalação

Após reiniciar, abra:
- Na tela principal, deve aparecer o tile **"Home"**
- Selecione e abra → Deve abrir a página com o relógio e apps

Se o tile não aparecer, confira se o registro sobreviveu ao boot:

```
http://192.168.15.99:8765/diag-appinfo-read.html?run=1
```

A resposta deve mostrar `/APPS/websdk/Appinfo.json` com `ids: ["vidaa-home"]`.
Se vier `ENOENT`, rode a instalação de novo (o instalador cria o arquivo).

### Passo 4: Configurar Home watcher

No Alvidaa Home:
1. Clique no ícone de engrenagem (⚙️)
2. Ajuste `homeDelay` se necessário (padrão: 0)
3. Certifique-se de que `watcher.enabled: true`

O watcher deve registrar no log:

```
state: app name='home' appId='vidaa-home'
watcher: VIDAA home detected -> {'ok': True, 'launched': 'Home', 'url': 'http://<server>:8765/'}
```

A primeira linha é o **input** do watcher (uma por transição de `statetype`); a
segunda é a decisão. Se só a primeira aparecer, o bounce foi bloqueado (cooldown,
`paused`, ou app fora da applist).

`launched: 'Home (custom)'` é o fallback por URL (usado antes do primeiro boot
em que a applist enxerga o tile) e também funciona.

> **Ao religar a TV:** o watcher só age com a sessão MQTT viva. O cliente agora
> reconecta em 1–5 s (`reconnect_delay_set`), então o botão Home responde logo
> depois da UI subir. Antes dessa correção o backoff padrão do paho chegava a
> 120 s — nesse intervalo o botão Home não fazia nada até o app ser aberto à mão.

### Passo 5: Verificar servidor em andamento

No notebook, verifique que o servidor continua rodando. Se precisar de 24/7:
```bash
# Ver logs
journalctl --user -u alvidaa -f  # se instalado como serviço

# Ou usar start-visible.sh
./server/start-visible.sh
```

## Como encontrar o MAC Wi-Fi da TV

**Antes do pairing:** Acesse em Configurações → Rede → Status da rede → MAC Wi-Fi

O MAC tem o formato: `E8:51:77:E4:D4:12` (ou sem dois pontos: `E85177E4D412`). O `pair.py` aceita ambos.

> **Importante:** O MAC deve estar em **maiúsculas** e **formato XX:XX:XX:XX:XX:XX** (com dois pontos) para alguns firmwares. O `pair.py` tenta automaticamente ambos os formatos.

## Procedimento B: Pairing expirado

Se o pairing expirou (rc=134 ou 135), precisa refazer o emparelhamento:

### Passo 1: Remover tokens antigos

```bash
rm -f server/keys/tokens.json
```

### Passo 2: Obter o MAC Wi-Fi da TV

Na TV, vá em:
**Configurações → Rede → Status da rede → MAC Wi-Fi**

Copie o MAC (exemplo: `E8:51:77:E4:D4:12`)

### Passo 3: Executar o pair.py

```bash
cd /home/profgabriel/alvidaa/server
TV_MAC=E8:51:77:E4:D4:12 python3 -I pair.py 192.168.15.30
```

Onde:
- `TV_MAC` é o MAC Wi-Fi da TV
- `192.168.15.30` é o IP da TV na rede LAN

Na TV, aparecerá um PIN de 4 dígitos. Digite no terminal quando solicitado.

### Passo 4: Verificar pairing

O `tokens.json` deve ser criado com conteúdo. Teste:

```bash
python3 -I server/vidaa_server.py 192.168.15.30 8765
```

Deve mostrar: "connected to TV ... (token auth)"

### Passo 5: Instalar Alvidaa Home (ver Procedimento A)

Siga os passos do Procedimento A, Parte 2.

## Teardown (desinstalação)

Para remover o Alvidaa Home:

1. Na TV, abra o navegador e acesse:
   ```
   http://192.168.15.99:8765/remove-alvidaa-home.html
   ```

2. Clique em "Remove"

3. Apague o tile Alvidaa Home da TV (Configurações → Apps → Alvidaa Home → Desinstalar)

4. Pare o servidor no notebook (Ctrl+C)

## Problemas comuns

| Problema | Causa | Solução |
|---|---|---|
| "MQTT rejected rc=134" | Token expirado | Refazer pairing |
| "MQTT rejected rc=135" | Certificado inválido | Usar certificado correto |
| "install: ok" mas tile não aparece | App list não recarregado | Reiniciar a TV (ciclo de energia real) |
| WebSocket não conecta | Firewall/antivírus bloqueando | Permitir porta 8765 |
| Home não retorna para Alvidaa | Watcher desligado ou tile fora da applist | Ver Passo 4; conferir `watcher.enabled` |
| Home não faz nada depois do ciclo de energia, até abrir o Alvidaa uma vez | Sessão MQTT do servidor ainda reconectando (backoff antigo de até 120 s) | Usar o servidor com `reconnect_delay_set(1, 5)`; conferir no log se veio `state: app …` e depois `watcher: … launched: 'Home'` |
| Instalação retorna `ENOENT` | Registro ausente e instalador antigo | Atualizar o instalador (cria o arquivo) |

## Arquivos relevantes

| Local | Propósito |
|---|---|
| `server/config.json` | Configuração do servidor (serverUrl, watcher) |
| `server/keys/tokens.json` | Credenciais do pairing (não versionar) |
| `server/keys/vidaa_cert.pem` | Certificado cliente |
| `server/keys/vidaa_key.pem` | Chave privada cliente |
| `launcher/install-alvidaa-home.html` | Página de instalação |
| `launcher/remove-alvidaa-home.html` | Página de remoção |

## Próximos passos

Depois que a Lane 1 estiver funcionando:
- Testar navegação entre apps
- Confirmar o watcher: pressionar Home no controle deve voltar ao Alvidaa
  (confirmado em 2026-11-26 e 2026-11-29, inclusive na primeira pressão após o boot)
- Considerar migrar para 24/7 (rodar como serviço systemd)
- Investigar o que apagou o registro em 2026-11-25 (sobreviveu a dois boots)
- Atualizar `docs/models/55A60QUV/V0000.09.60L.Q0623/findings/00-project-progress.md`