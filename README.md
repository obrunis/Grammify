# Grammify 2.0

Revise textos em português e compare cada sugestão com o original antes de aplicá-la.

**[Baixar o editor local para abrir no navegador](https://github.com/obrunis/Grammify/raw/refs/heads/main/preview/Grammify.html)**

Salve o arquivo `Grammify.html` e abra-o no navegador. Se o link exibir o código, use **Salvar como** ou o botão de download [na página do arquivo](preview/Grammify.html). O editor funciona offline, sem instalação, conta ou chave de API.

## Experimente em um minuto

1. Abra o exemplo e escolha **Profissional**. Compare “Me manda” com “Poderia me enviar”.
2. Alterne entre **Original**, **Profissional** e **Direto**. Para revisar seu próprio texto, use **Revisar texto** ou Ctrl/⌘ + Enter.
3. Confira as remoções em vermelho riscado e as adições em verde. Desmarque **Mostrar alterações** para ler a sugestão limpa.
4. **Copiar** leva apenas a sugestão para a área de transferência. **Aplicar** substitui o original. **Desfazer** recupera a versão anterior à última aplicação ou inserção do exemplo.

O modo local usa regras simples de substituição em português brasileiro. Não interpreta contexto e pode alterar nomes ou termos técnicos. O limite é de 6.000 caracteres e não há histórico persistente. Salve o que quiser manter antes de fechar a aba.

## Versões desktop

- **[Grammify 2.0 com Gemini](preview/README.md)** é experimental. O modo Gemini envia o texto ao Google quando você solicita uma revisão. A integração ainda precisa de validação com uma chave real.
- **[Editor clássico](main.py)** mantém as funções anteriores de correção e resumo. Para executá-lo, use Python 3.12 em um ambiente virtual separado, instale as dependências abaixo e configure `GEMINI_API_KEY` em um arquivo `.env` na raiz do repositório. Nunca publique sua chave.

```sh
python -m pip install -r requirements.txt python-dotenv
python main.py
```

## Licença

[MIT](LICENSE)
