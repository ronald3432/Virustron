ONIX HOST PREMIUM — DEPLOY NO RENDER

1. Envie os arquivos desta pasta para um repositório GitHub.
2. No Render, escolha New > Blueprint e conecte o repositório.
   Alternativamente, crie um Web Service:
   - Build Command: pip install -r requirements.txt
   - Start Command: python -u main.py
3. Cadastre BOT_TOKEN nas Environment Variables. O código mantém o token atual
   como fallback, conforme solicitado, mas a variável permite trocá-lo depois.
4. Para preservar banco, arquivos enviados e logs entre reinicializações,
   adicione um Persistent Disk montado em /var/data.
5. A rota de saúde é https://SEU-SERVICO.onrender.com/health

IMPORTANTE SOBRE DISPONIBILIDADE:
- O bot usa polling do Telegram e o servidor HTTP no mesmo processo.
- Para ficar ativo de forma confiável, use instância paga e Persistent Disk.
- Serviços gratuitos do Render podem entrar em suspensão e o disco local é
  efêmero; nenhum código consegue impedir a suspensão imposta pela plataforma.
- Não rode duas instâncias simultâneas com o mesmo token usando polling,
  pois isso pode causar conflito de getUpdates.

OBSERVAÇÃO:
O token atual foi mantido no arquivo porque você pediu para substituí-lo depois.
Quando estiver pronto, defina BOT_TOKEN no painel do Render e então remova o
token fixo do código.
