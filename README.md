# reenvio.imagens.fature

## Objetivo

Corrige o estado de lotes de envio de imagens/notificações que travaram, resetando as flags de envio no banco MSSQL para que o lote volte a ser processado.

## Como funciona

O playbook (`lote.yml`) roda no host/grupo informado em `ambiente` (via WinRM) e, conforme `process`, inclui a role correspondente:

- `bpo.imagens`: consulta e reseta `FLENVIADO`/`TENTATIVASENVIO`/`DTENVIO` em `Historico_NotificacaoJson` para o(s) lote(s) informado(s).
- `fature.imagens`: mesma coisa em `tb_ctrl_img_historico_notificacaojson`, filtrando por `TB_CTRL_IMG_EMPACOTAMENTO_IMAGEM`.
- `fature.processamento`: reseta `st_estagio`/`ID_MAQUINA`/`ID_THREAD` em `CONTROLE_FILA_QUEUE` (banco `DATIVA`), mesmo padrão dos projetos `lote.corp`/`lote.prod`.

Cada role consulta o estado antes e depois do update, para confirmar o resultado.

## Requisitos

- Ansible com suporte a `pywinrm` (conexão WinRM) e acesso ao SQL Server do ambiente.

## Uso

```bash
ansible-playbook lote.yml \
  -e ambiente=homolog \
  -e process=fature.processamento \
  -e sql_db_name=NOME_BANCO \
  -e lote="(12345,12346)"
```

## Variáveis

- `ambiente`: grupo/host de inventory alvo.
- `process`: qual processo corrigir (`bpo.imagens`, `fature.imagens` ou `fature.processamento`).
- `lote`: lista de IDs de lote a corrigir (formato SQL `IN (...)`).
- `sql_db_name`: nome do banco onde estão as tabelas.
- `user`/`pass` (`group_vars/all`, vaultado): credencial de acesso ao SQL Server.

## Segurança

Nenhuma credencial em texto puro. A credencial `user`/`pass` já estava vaultada (`ansible-vault`) e foi mantida como está. Nenhum hostname interno encontrado.
