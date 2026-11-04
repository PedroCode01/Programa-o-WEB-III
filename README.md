# Projeto Flask — Desenvolvimento Web III

Aplicação de estudos em Flask com rotas, templates Jinja2, formulários e arquivos estáticos.

## Estrutura

```
alpha.py          # aplicação Flask e rotas
importando.py     # exemplo de importação do módulo alpha
requirements.txt  # dependências
static/           # CSS, JavaScript e imagens
t_templates/      # templates usados pela aplicação (template_folder)
Templates/        # templates legados de exercícios anteriores
```

## Como executar

```bash
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
python alpha.py
```

A aplicação sobe em `http://127.0.0.1:7000`.

## Rotas

| Rota | Descrição |
| --- | --- |
| `/` e `/ola` | Página inicial (`t_index.html`) |
| `/index` | Página inicial com nome de exemplo |
| `/usuario` | Página de usuário com dados fixos |
| `/usuario/<nome>/<profissao>/<disciplina>` | Página de usuário com dados na URL |
| `/contato` | Página de contato |
| `/login` | Formulário de login |
| `/autenticar` | Recebe o formulário de login (GET/POST) |
| `/rota2` | Exercício de rota |

## Observações

- Os templates em `Templates/` não são usados pela aplicação atual (o `template_folder` é `t_templates`).
- `importando.py` importa `saudacao`, mas `alpha.py` define `saudacaoes`; ajuste um dos dois se for usar esse exemplo.
- `alpha.py` chama `meu_site.run()` também fora do bloco `__main__`, o que inicia o servidor ao importar o módulo.
