# Ebook Como avançar na Carreira | Claudia Sanches Coach

Landing page de captura de leads. A pessoa informa nome e WhatsApp, o e-book é liberado para download e você recebe um e-mail com nome, WhatsApp e o link para abrir a conversa.

## Arquivo
- `index.html`: a página completa. O e-book em PDF já está dentro dela.

## Passo a passo
1. **GitHub:** crie um repositório novo (por exemplo `ebook-como-avancar-carreira`) e envie o `index.html` (Add file > Upload files).
2. **Vercel:** clique em **Add New > Project**, escolha o repositório novo e clique em **Deploy**. É um projeto separado, então a página da assessoria não é alterada.
3. **Ativação (só uma vez):** abra o link que a Vercel gerou, preencha o formulário com os seus dados e baixe o e-book. Depois abra o e-mail csanchescoach@gmail.com (olhe também o spam). Chegará uma mensagem do FormSubmit com o botão **Activate Form**. Clique nele.
4. A partir daí, cada pessoa que se cadastrar gera um e-mail com o assunto **Novo lead ebook: [nome]**, com o nome, o WhatsApp e o link que abre a conversa. O primeiro cadastro de teste fica retido e chega logo após a ativação.

## Recomendado: esconder o seu e-mail no código
Na mensagem de ativação, o FormSubmit informa um código aleatório. No `index.html`, na linha `FORM_ENDPOINT`, troque `csanchescoach@gmail.com` por esse código (o endereço fica `https://formsubmit.co/ajax/CODIGO`). Assim seu e-mail não aparece para quem olhar o código da página.
