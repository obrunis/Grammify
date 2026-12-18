# Grammify 2.0 · Prévia

Abra Grammify.html no navegador para testar sem instalação. O exemplo é editável.
Selecione um tom, compare a sugestão e use Aplicar ou Copiar. Desfazer recupera a
versão anterior à última aplicação ou à inserção do exemplo.

O modo local usa uma lista curta de substituições em português brasileiro.
Ele não entende contexto e pode alterar nomes ou termos técnicos. Revise antes
de aplicar. Textos longos podem ser destacados em bloco para limitar o uso de memória.

## Desktop com Gemini

Na raiz do projeto, com Python 3.12 e um ambiente virtual ativo, execute

    python -m pip install -r preview/requirements.txt
    python preview/desktop.py

Defina GEMINI_API_KEY no arquivo .env da raiz. Não versione esse arquivo.
Use GEMINI_MODEL para escolher outro modelo disponível na sua conta.
O padrão acompanha a versão original do Grammify.

Selecione Gemini no menu e clique em Revisar texto ou pressione Ctrl/⌘ + Enter.
Somente nesse modo a revisão envia o texto ao Google. A prévia não salva histórico.
O editor original continua disponível em main.py.
