<picture>
  <source media="(max-width: 600px)" srcset="docs/capa-m.svg">
  <img src="docs/capa.svg" width="100%" alt="Clipboard Manager: tudo o que você copia, guardado e fácil de achar">
</picture>

Um programa para Windows que fica em segundo plano e guarda o que você copia. Cada item ganha uma **categoria** e fica num histórico que dá para pesquisar.

`Python` · `CustomTkinter` · `SQLite` · `Pillow` · `pynput` · `pystray`

<p align="center">
  <img src="docs/historico.png" width="640" alt="Janela com o histórico: link, texto, e-mail, código, número, imagem e arquivo, cada um com sua etiqueta">
</p>

<sub>As telas usam dados de demonstração.</sub>

## O problema

Quem copia muita coisa ao longo do dia precisa voltar à origem para copiar de novo. E os textos que se repetem, como uma resposta padrão ou um comando, acabam perdidos em algum bloco de notas.

## Como funciona

```mermaid
flowchart TD
    A["Você copia algo"] --> B["O programa olha o clipboard a cada 0,5 s"]
    B -->|"igual ao anterior"| X["Ignora"]
    B -->|"é novo"| C["Define a categoria"]
    C --> D["Salva no SQLite"]
    D --> E["Aparece no histórico"]
    E -->|"clique"| F["Copia de novo"]
```

- **Categorias:** `link`, `email`, `number`, `code`, `text`, `imagem` e `arquivo`.
- **Busca** por texto e filtro por categoria.
- **Atalho global** `Ctrl+Shift+V` abre e fecha a janela.
- **Ícone na bandeja:** fechar a janela não encerra o programa.

### Snippets

São textos fixos, que você cria, edita e apaga. Limpar o histórico não mexe neles.

<p align="center">
  <img src="docs/snippets.png" width="640" alt="Aba Snippets com três textos salvos e botões de editar e apagar">
</p>

## Decisões técnicas

| Decisão | Por quê |
|---|---|
| Categoria definida por regras de texto (regex), numa função sem efeitos | É fácil de testar e não depende de internet |
| Captura numa thread separada, que avisa a janela por uma fila | A interface não trava enquanto o programa vigia o clipboard |
| Histórico em SQLite, com limite de 500 itens | O banco não cresce sem parar |
| Um erro na captura é registrado e o ciclo continua | Um formato estranho não derruba o programa |
| Testes com mocks para clipboard, teclado e registro do Windows | Rodar os testes não mexe no computador |

## Como rodar

Precisa de Windows 10 ou 11, Python 3.11 ou mais novo e do [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/ArthurFigg/Clipboard_Manager.git
cd Clipboard_Manager
uv sync
uv run main.py
```

O programa começa **escondido**. Abra com `Ctrl+Shift+V` ou pelo ícone na bandeja.

<details>
<summary>Arquivos criados e configuração</summary>

| Caminho | Conteúdo |
|---|---|
| `%LOCALAPPDATA%\ClipboardManager\data.db` | Histórico e snippets |
| `%LOCALAPPDATA%\ClipboardManager\config.json` | Configurações |

```json
{
  "hotkey": "<ctrl>+<shift>+v",
  "limite_historico": 500,
  "autostart": false
}
```

`hotkey` troca o atalho. `limite_historico` ainda não tem efeito (veja os limites). `autostart` guarda a opção "Iniciar com Windows" do menu da bandeja.

</details>

<details>
<summary>Pastas do projeto</summary>

| Pasta | O que tem |
|---|---|
| `core/` | Captura, categorias, atalho, bandeja e início com o Windows |
| `db/` | Banco, histórico e snippets |
| `ui/` | Janela e abas |
| `export/` | Exportação em `txt`, `json` e `md` |
| `tests/` | Testes com pytest |

</details>

## Testes

```bash
uv run pytest
```

135 testes cobrem as categorias, o banco, a captura, a exportação, o atalho, o início com o Windows e a configuração.

## Limites

- **Tudo o que você copia é salvo, inclusive senhas**, num banco sem criptografia.
- Copiar de novo uma **imagem** do histórico falha em Python 64 bits.
- **Iniciar com Windows** registra só o executável do Python, sem o programa. Por isso o app não abre sozinho.
- O limite do `config.json` é ignorado. Vale sempre 500.
- A exportação existe no código, mas ainda não tem botão na tela.
- Arquivos voltam para o clipboard como texto, com o caminho deles.
- Os testes não cobrem a janela.

## Licença

MIT

---

<sub><a href="https://github.com/ArthurFigg">ver o perfil</a></sub>
