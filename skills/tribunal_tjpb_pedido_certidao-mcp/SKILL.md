---
name: tribunal_tjpb_pedido_certidao-mcp
description: Skill da REST API do Tribunal TJPB: Solicitar Certidão na MCP.AI: 1 endpoint em /api/tribunal_tjpb_pedido_certidao. Tribunal TJPB: Solicitar Certidão, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Tribunal TJPB: Solicitar Certidão — REST API skill

Você tem acesso à **Tribunal TJPB: Solicitar Certidão** REST API na MCP.AI.

> Tribunal TJPB: Solicitar Certidão, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/tribunal_tjpb_pedido_certidao
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/tribunal_tjpb_pedido_certidao/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"tipo_certidao":"...","cep":"...","numero_endereco":"...","email":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/tribunal_tjpb_pedido_certidao/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `tribunal_tjpb_pedido_certidao_consultar`

Tribunal TJPB: Solicitar Certidão, consulta em fonte oficial. _(POST /api/tribunal_tjpb_pedido_certidao/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tipo_certidao` | string | Sim | Parâmetro de consulta "tipo_certidao". |
| `nome` | string | Não | Parâmetro de consulta "nome". |
| `nome_mae` | string | Não | Parâmetro de consulta "nome_mae". |
| `nome_pai` | string | Não | Parâmetro de consulta "nome_pai". |
| `sexo` | string | Não | Parâmetro de consulta "sexo". |
| `birthdate` | string | Não | Parâmetro de consulta "birthdate". |
| `cep` | string | Sim | Parâmetro de consulta "cep". |
| `numero_endereco` | string | Sim | Parâmetro de consulta "numero_endereco". |
| `complemento` | string | Não | Parâmetro de consulta "complemento". |
| `logradouro` | string | Não | Parâmetro de consulta "logradouro". |
| `email` | string | Sim | Parâmetro de consulta "email". |
| `estado_civil` | string | Não | Parâmetro de consulta "estado_civil". |
| `razao_social` | string | Não | Parâmetro de consulta "razao_social". |
| `nome_fantasia` | string | Não | Parâmetro de consulta "nome_fantasia". |
| `cnpj` | string | Não | Parâmetro de consulta "cnpj". |
| `cpf_requisitante` | string | Não | Parâmetro de consulta "cpf_requisitante". |
| `rg` | string | Não | Parâmetro de consulta "rg". |
| `cpf` | string | Não | Parâmetro de consulta "cpf". |
| `orgao_emissor_rg` | string | Não | Parâmetro de consulta "orgao_emissor_rg". |
| `uf_emissor_rg` | string | Não | Parâmetro de consulta "uf_emissor_rg". |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_tribunal_tjpb_pedido_certidao` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
